# 2. How the Layers Knit Together

**The four threads that turn twelve tools into one platform, and one service's journey through every layer.**

[Back to the platform guide](README.md)

---

## A pile of tools is not a platform

You can install Keycloak, ArgoCD, Kyverno, Prometheus and Velero in an afternoon and still not have a platform. What makes it a platform is that the tools **share decisions**: the same identity, the same source of truth, the same rules and the same way of being watched. When those are shared, a team learns the platform once. When they aren't, every tool is a new thing to learn and a new place for access to drift.

Four threads run through every layer.

### Thread 1: one identity, everywhere

A person's team is one group in the identity provider. That group is the only thing that grants access, and every tool reads it:

| Tool | What the group gives |
|---|---|
| Kubernetes API | RBAC RoleBindings in the team's namespaces |
| Rancher | Membership of the team's project, and the right to create namespaces in it |
| ArgoCD | Sync and view rights on the team's AppProject |
| Grafana | Viewer or editor on the team's folder, and log queries scoped to its namespaces |
| OpenBao | A policy that can read the team's secret paths and nothing else |

Workloads follow the same rule with workload identity: a service account is the pod's identity, and OpenBao, the cloud and the database trust it instead of a password.

**Why it matters:** onboarding and offboarding are one change. An audit question ("who could deploy to prod last March?") has one answer, in one place.

### Thread 2: Git is the source of truth for everything

Platform add-ons, policies, alert rules, dashboards, tenants, quotas, the OpenBao configuration and the teams' own apps all live in Git, and a GitOps controller makes the clusters match.

**Why it matters:** every change is reviewed and reversible. A new cluster is a copy of an existing one. Disaster recovery for configuration is "reapply the repo", which leaves backups to deal only with data. And the platform's history is its audit log.

### Thread 3: policy gates every change

Admission policy is the one place every change passes through, whoever makes it and whichever tool they use. That's where the platform's promises are enforced: images must be signed, pods must run as non-root, namespaces must belong to a tenant, every route must have TLS.

**Why it matters:** rules that live only in documentation or code review get skipped under pressure. Rules at admission can't be, and they give the team an immediate, specific error instead of an audit finding six months later.

### Thread 4: everything is observable, including the platform

Every component, the platform's own included, exposes metrics, ships logs and has alerts. Teams see their services; the platform team sees the platform; both use the same Grafana.

**Why it matters:** the platform team can prove the platform works (SLOs) and spot problems before teams do. Teams don't need to build their own monitoring.

## The layers depend on each other in a fixed order

Building or rebuilding a platform has an order, because each layer needs the one before it:

```mermaid
flowchart LR
  infra["Infrastructure<br/>Terraform"] --> cluster["Cluster<br/>managed K8s, CNI"]
  cluster --> gitops["GitOps controller<br/>ArgoCD"]
  gitops --> base["Base services<br/>cert-manager, ingress, policy"]
  base --> idp["Identity<br/>Keycloak"]
  base --> secrets["Secrets<br/>OpenBao, ESO"]
  idp --> tools["Tools behind SSO<br/>ArgoCD, Grafana, Rancher"]
  secrets --> data["Data services<br/>CloudNativePG, object storage"]
  data --> backup["Backup<br/>Velero"]
  tools --> tenants["Tenants and apps"]
  backup --> tenants
```

The GitOps controller comes almost first, so that it can install everything after it. That's the "bootstrap" in [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): Terraform or a script makes the cluster and installs ArgoCD, and from then on ArgoCD installs the rest in sync waves.

There are a few chicken-and-egg problems every platform has to solve on purpose:

| Problem | Usual answer |
|---|---|
| The secret manager needs secrets to start (unseal keys, its own TLS) | Auto-unseal with a cloud KMS or a transit key, and a small, documented break-glass procedure. |
| SSO for the GitOps tool depends on Keycloak, which the GitOps tool installs | A local admin account that is disabled after SSO is up and kept only for break-glass. |
| Backups need the object store, which is itself in the cluster | Back up to storage outside the failure domain you're protecting against: another cluster, region or provider. |
| Admission policy can block the platform's own components | Exclude platform namespaces carefully, and test the full install in CI so a policy that blocks the platform fails the build. |

## One service's journey through every layer

To see how the layers meet, follow a new service, `reports-api`, owned by the data team, from nothing to production.

**1. The team gets access (identity).** A new engineer is added to the `Data` group in the company's directory. Keycloak picks it up. They can now log in to Rancher, ArgoCD and Grafana, and see only the data team's projects. Nobody in the platform team was involved.

**2. The team creates a namespace (cluster management and tenancy).** In Rancher, they create `data-reports` inside the data team's project. It inherits the project's quota, default limits, network policy and Pod Security level. An admission policy checks the name belongs to the team ([namespace-first](../architecture/namespace-first-self-service.md)).

**3. The team starts from a template (developer interface).** They copy the service template: a Dockerfile, a CI workflow, a Helm chart with health probes, resource requests, a `ServiceMonitor`, a default-deny `NetworkPolicy` and an `ExternalSecret`, and a README.

**4. CI builds, scans and signs (delivery and security).** On a pull request, CI tests the code, builds the image, scans it with Trivy, and fails on critical issues. On merge to main, it pushes the image and signs it with cosign, keyless, using the workflow's OIDC identity.

**5. The team asks for a database (storage and secrets).** They add a CloudNativePG `Cluster` resource to their chart. OpenBao is configured to issue one-hour credentials for that database to the service's account. ESO delivers them as a Secret the app reads.

**6. ArgoCD deploys to dev (delivery).** The team's ArgoCD Application, in their AppProject, syncs the chart into `data-reports`. The AppProject only allows their repo and their namespaces, and no cluster-scoped resources.

**7. Admission checks everything (security and policy).** Kyverno verifies the image signature came from the team's repository on main, checks the pods run as non-root with limits set, and rejects anything else with a message that says what to fix.

**8. Traffic arrives (networking).** The chart's route gets a hostname from external-dns and a certificate from cert-manager. The network policy only allows traffic from the ingress controller and to the database.

**9. It is watched (observability).** Prometheus scrapes it through the `ServiceMonitor`. Alloy ships its logs to Loki with the namespace label. The team's Grafana folder shows the template dashboard, and default alerts (error rate, latency, restarts) route to the team's channel.

**10. It is protected (backup).** The database is backed up by CloudNativePG to object storage, the namespace by Velero, and the restore drill proves both can be restored.

**11. It is promoted (delivery).** Moving to staging and prod is a pull request that changes the image tag or chart version in the environment's values file. Review is the approval gate. Rollback is a revert.

**12. It is paid for (cost).** The namespace's labels tie its cost to the data team in OpenCost.

Notice what the team never did: open a ticket, ask for cluster-admin, handle a password, write monitoring from scratch, or learn how any of the twelve layers work inside. That is the point of the platform.

## The contracts between the platform and the team

The journey above works because the platform and the team agree on a small set of contracts. Write these down; they are the platform's API.

| The team provides | The platform guarantees |
|---|---|
| A container image built by the shared CI | It will be scanned, signed and admitted if it meets the policy |
| A chart with probes, requests and limits | It will be scheduled, scaled and restarted safely |
| A `ServiceMonitor` and labelled logs | Dashboards, alerts and log search scoped to the team |
| An `ExternalSecret` naming a secret | The secret is delivered, rotated and audited |
| A database resource | Backups, restores and upgrades for the database |
| A route with a hostname | DNS, TLS and ingress |
| A namespace in their project | Quota, limits, network policy and Pod Security defaults |

---

Next: [3. Who uses the platform, and how to make them independent](03-users-and-enablement.md)
