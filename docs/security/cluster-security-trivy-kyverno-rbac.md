# Layered Cluster Security: RBAC, Kyverno and Trivy

**How three tools cover different gaps, and how to roll them out without breaking the platform.**

Reference implementation: [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (`base/security/kyverno-policies/`, `values/trivy-operator.yaml`, `bootstrap/projects.yaml`)

---

## Why one tool isn't enough

Kubernetes security questions come up at three different moments:

| Moment | Question | Tool |
|---|---|---|
| **Before** a request | Who is allowed to ask for this change? | RBAC (Kubernetes and ArgoCD) |
| **During** a request | Is what they're asking for safe to run? | Kyverno (admission control) |
| **After** it's running | Has something we already run become dangerous? | Trivy Operator (continuous scanning) |

Each tool is blind to the other two moments. RBAC can let a trusted engineer deploy a privileged container. Kyverno can admit an image that was clean last week and has a critical CVE today. Trivy can report a problem but can't stop anything. Together they cover each other's blind spots, and that's what "defense in depth" means in practice.

---

## Layer 1: RBAC decides who can ask

### Two RBAC systems, not one

On a GitOps platform, people rarely talk to the Kubernetes API directly. They push to Git, and **ArgoCD applies the change with its own service account**. So there are two places where access is decided:

- **Kubernetes RBAC** controls direct API access (`kubectl`) and what controllers' service accounts can do.
- **ArgoCD RBAC and AppProjects** control what a user can do through ArgoCD, and what ArgoCD will apply for them.

Locking down Kubernetes RBAC while leaving ArgoCD wide open protects nothing. A developer with no `kubectl` access but admin in ArgoCD can still deploy anything ArgoCD's service account can.

### Principles I follow

**Grant to groups, not to users.** Bind roles to groups from the identity provider (Keycloak or LDAP groups in the OIDC `groups` claim). When someone joins or leaves a team, you change one group membership, not a dozen RoleBindings.

```yaml
# argocd-rbac-cm
scopes: "[groups]"
policy.csv: |
  g, platform-admins, role:admin
```

**Humans don't get cluster-admin day to day.** Platform admins work through ArgoCD and Git. Keep a break-glass account for emergencies, with its use logged.

**Namespaced roles for teams, and leave out the guardrails.** A team role can manage workloads in its namespace, but not Roles, RoleBindings, ResourceQuotas or NetworkPolicies. Otherwise the team can remove its own limits.

**Be careful with `secrets`.** `get` or `list` on Secrets in a namespace reveals every secret in it, including service account tokens. Grant it only where it is really needed.

**Lock down ArgoCD's `default` project.** ArgoCD creates it with no restrictions. Emptying it means an Application that forgets to name a project can't deploy anything, instead of being able to deploy anything anywhere.

```yaml
kind: AppProject
metadata: {name: default}
spec:
  sourceRepos: []
  destinations: []
  clusterResourceWhitelist: []
```

**Allow-list cluster-scoped kinds.** Even the platform's own project lists the cluster-scoped kinds charts may create (CRDs, ClusterRoles, webhooks) one by one. A chart upgrade that suddenly wants a new cluster-scoped kind fails the sync and has to be reviewed.

More on the ArgoCD side: [Self-service deployments with ArgoCD](../architecture/self-service-deployments-with-argocd.md) and [ADR-0003](../architecture/decisions/0003-tenant-isolation-with-argocd-appprojects.md).

---

## Layer 2: Kyverno decides what's allowed in

Kyverno is an admission controller. The API server sends it every matching create and update request, and Kyverno can reject it before anything is stored. Policies are Kubernetes resources, so they live in Git and go through review like everything else.

### The baseline policy set

| Policy | Why it matters |
|---|---|
| Disallow privileged containers | A privileged container is effectively root on the node. |
| Disallow the `:latest` tag | With `:latest`, a rollback doesn't really roll back. Images must name a tag or digest. |
| Require requests and memory limits | Lets the scheduler pack nodes, and stops one leaking pod from taking down the node. |
| Require `runAsNonRoot` | A container escape from UID 0 is root on the node. |
| Require a read-only root filesystem | The running container stays the image that was scanned. Writable paths become explicit volumes. |
| Restrict capabilities | Drop `ALL`, add back at most `NET_BIND_SERVICE`. The default set includes `NET_RAW`, which allows packet spoofing inside the cluster network. |
| Verify image signatures | Only images signed by our CI are admitted, and they're pinned to their digest. |

The last three match the Kubernetes **Pod Security Standards (Restricted)** profile, so they line up with a standard auditors already know.

### Lessons from rolling it out

**Audit first, then enforce.** Every new policy starts in `Audit` mode. Kyverno writes PolicyReports listing every workload that would have been rejected:

```bash
kubectl get policyreports -A
```

That list is the to-do list. Fix the workloads, usually through Helm values, and only then switch the policy to `Deny`. When I did this for `require-requests-limits`, the reports found that ArgoCD needed a kustomize patch and Grafana and Prometheus needed sidecar resource values. Going straight to `Deny` would have broken the platform's own components on the next sync.

Some policies stay in Audit for a long time on purpose. Several upstream images still run as root or write to their filesystem, and enforcing that today would break those charts. Writing down *why* a policy is in Audit, and what has to happen before it moves to Deny, is part of the policy.

**Match controllers, not only Pods.** If a policy only matches Pods, a bad Deployment is accepted, its ReplicaSet then fails to create Pods, and the error ends up in a ReplicaSet event nobody reads. Matching Deployments, StatefulSets, DaemonSets, Jobs and CronJobs too means the rejection shows up **on the ArgoCD sync**, where the person who made the change sees it.

**Exclude system namespaces on purpose.** `kube-system` and Kyverno's own namespace are excluded explicitly, in the policy, where reviewers can see it. Not by accident, and not by a broad wildcard.

**Kyverno is in the request path. Treat it like it.** Its webhook is fail-closed: if Kyverno is down, matching requests are rejected. With one replica, a node drain can block deployments across the whole cluster. Run the admission controller with **three replicas** in production, and alert when it is down.

**Test policies like code.** The `kyverno test` CLI runs each policy against known-good and known-bad fixtures in CI. A policy change that suddenly accepts a privileged pod fails the build, not production.

```bash
kyverno test base/security/kyverno-policies/tests
```

**Use the current API.** The CEL-based `ValidatingPolicy` (`policies.kyverno.io/v1`) replaces `ClusterPolicy`, which is deprecated as of Kyverno 1.19. New policies should start on the new API.

---

## Layer 3: Trivy finds what has become dangerous

An image that was clean when it was deployed can have a critical CVE published against it next week. Admission control can't catch that, because nothing new is being admitted. The Trivy Operator closes this gap by continuously scanning what's **actually running** and storing results as Kubernetes resources:

```bash
kubectl get vulnerabilityreports -A -o wide       # CVEs per workload image
kubectl get configauditreports -A                 # misconfigurations
kubectl get clustercompliancereports              # CIS / NSA benchmark results
```

### Make every finding actionable

A raw vulnerability scan of a typical cluster returns hundreds of CVEs, and most have no fix. A team that gets that list learns to ignore it. Three settings make the output something people act on:

```yaml
trivy:
  ignoreUnfixed: true          # only report CVEs that have a fix available
operator:
  scanJobsConcurrentLimit: 1   # don't swamp a fresh cluster with scan jobs on boot
serviceMonitor:
  enabled: true                # export results to Prometheus
```

With `ignoreUnfixed`, every reported vulnerability is something you can do something about, usually an image or chart bump.

### Alert on what matters, not on everything

Trivy's metrics go to Prometheus, and one alert covers the case worth interrupting someone for:

```yaml
- alert: CriticalVulnerabilityWithFix
  expr: sum by (namespace, image_repository, image_tag) (trivy_image_vulnerabilities{severity="Critical"}) > 0
  for: 1h
  labels:
    severity: warning
  annotations:
    description: >-
      kubectl -n {{ $labels.namespace }} get vulnerabilityreports -o wide lists them.
      The fix is usually a chart or image bump, which Renovate may already have opened.
```

The `for: 1h` gives an automated update time to land before anyone is bothered. The annotation tells the person who gets the alert exactly where to look.

### Close the loop with automated updates

Scanning only helps if fixing is cheap. Renovate opens a PR for every new chart and image version, CI deploys it to a test cluster, and merging it is the fix. Trivy tells you something is vulnerable, and the update pipeline makes fixing it routine.

---

## How the layers work together

Follow one bad change through the platform:

1. A developer tries to deploy a container running as root with `:latest`. **ArgoCD RBAC** checks they may sync this app in this project. They may.
2. The **AppProject** checks the kinds and namespace are allowed. They are.
3. **Kyverno** rejects the Deployment: `:latest` is denied, and the root user is reported. The error shows on the ArgoCD sync.
4. The developer pins a tag and fixes the security context. It's admitted.
5. Three weeks later, a critical CVE is published for a library in that image. **Trivy** reports it, the alert fires after an hour, and the fix is the Renovate PR waiting for review.

No single tool handled all five steps.

---

## Checklist

**RBAC**
- [ ] Roles are bound to identity-provider groups, not users
- [ ] No human uses cluster-admin day to day; break-glass access is logged
- [ ] Team roles exclude RBAC, quotas, limit ranges and network policies
- [ ] ArgoCD's `default` project is locked down
- [ ] ArgoCD `policy.default` gives as little as possible
- [ ] Cluster-scoped kinds are allow-listed per AppProject

**Kyverno**
- [ ] Baseline policies cover privileged, `:latest`, resources, non-root, read-only root FS, capabilities
- [ ] New policies start in Audit, and move to Deny only once PolicyReports are clean
- [ ] Policies match workload controllers, not only Pods
- [ ] System namespace exclusions are explicit
- [ ] Admission controller runs 3 replicas in production, with an alert when it's down
- [ ] `kyverno test` runs in CI

**Trivy**
- [ ] Trivy Operator scans running workloads continuously
- [ ] `ignoreUnfixed` is on, so every finding is actionable
- [ ] Results are exported to Prometheus, with an alert on fixable critical CVEs
- [ ] An automated update pipeline (Renovate or similar) makes the fix a PR

## Further reading

- [Kyverno documentation](https://kyverno.io/docs/)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Trivy Operator documentation](https://aquasecurity.github.io/trivy-operator/latest/)
- [Kubernetes RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [ArgoCD RBAC](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
