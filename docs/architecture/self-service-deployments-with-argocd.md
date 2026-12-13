# Self-Service Deployments with ArgoCD

**A design guide for giving development teams control of their own releases without giving them the platform.**

Reference implementation: [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform)

---

## The problem every shared cluster runs into

Once more than one team deploys to the same Kubernetes platform, the platform team ends up stuck between two bad options:

1. **Do every deployment for the teams.** The platform team becomes a ticket queue. Releases wait on people who don't know the app, and nobody is happy.
2. **Give everyone admin.** Releases are fast, until someone deletes another team's app, changes a cluster-wide resource, or points a deployment at a repo nobody reviewed.

Self-service is the third option. Teams deploy, sync, roll back and debug their own apps, and the platform makes it impossible for them to step outside their own area. The goal isn't to trust people less. It's to make the safe path the only path, so nobody has to remember the rules.

## The building blocks

Three tools, each doing one job:

| Layer | Tool | Answers the question |
|---|---|---|
| Identity | Keycloak (optionally federated to LDAP / Active Directory) | Who is this person, and which team are they in? |
| Authorization | ArgoCD RBAC and AppProject roles | What may they do in ArgoCD? |
| Boundaries | ArgoCD AppProjects | What may their apps deploy, from where, and to where? |

```
User ──login──▶ Keycloak ──OIDC token with "groups" claim──▶ ArgoCD
                                                              │
                                     group ──▶ AppProject role ──▶ allowed actions
                                                              │
                                     AppProject ──▶ allowed repo, namespace, kinds
```

The key link is the `groups` claim. Keycloak puts the user's group path (for example `/Users/Data`) into the token, and ArgoCD maps that group to a role. Permissions follow group membership, so access is managed in one place, the identity provider, and not in ArgoCD.

## Design principles

### 1. Deny by default

```yaml
# argocd-rbac-cm
policy.default: ""
scopes: "[groups]"
```

A user who logs in without a recognised group sees nothing. The common default, `role:readonly`, sounds harmless but shows every team every application, including its manifests and config. Start from zero and grant on purpose.

### 2. One team, one AppProject, one boundary

Each team gets its own AppProject, and the project is the boundary:

- **Source:** only the team's own Git repo. A PR can't point an app at an unreviewed repo.
- **Destination:** only the team's own namespace.
- **Cluster-scoped resources:** none (`clusterResourceWhitelist: []`). No ClusterRoles, CRDs or Namespaces.

The AppProject rules are what matter, because ArgoCD applies manifests with its *own* service account. Kubernetes RBAC on the developer's account doesn't limit what ArgoCD does on their behalf. If the guard isn't in ArgoCD, there's no guard.

### 3. Allow-list the kinds a team can create

```yaml
namespaceResourceWhitelist:
  - {group: apps, kind: Deployment}
  - {group: "", kind: Service}
  - {group: networking.k8s.io, kind: Ingress}
  # ...
```

Give teams what they need to run workloads (Deployments, StatefulSets, Services, ConfigMaps, Jobs, HPAs, Ingress) and leave out the guardrails: Roles, RoleBindings, ResourceQuotas, LimitRanges and NetworkPolicies. A team that can write its own RoleBinding or raise its own quota doesn't really have a boundary.

Use an allow-list, not a block-list. With a block-list, every new CRD installed on the cluster is open to teams by default. With an allow-list, a new kind is a request the platform team reviews.

### 4. Give teams the actions they actually need

Self-service fails if teams still have to call the platform team at 2 AM. The developer role in each project covers day-to-day operations:

| Action | Why teams need it |
|---|---|
| Create, update, delete, sync applications | Own their releases |
| Roll back | Recover from a bad release without waiting |
| Resource actions (for example, restart a Deployment) | Fix the common problems themselves |
| Delete a Pod | Clear a stuck pod |
| Read logs | Debug without `kubectl` access |

```
p, proj:data:developer, applications, sync, data/*, allow
p, proj:data:developer, applications, rollback, data/*, allow
p, proj:data:developer, applications, delete/*/Pod/*/*, data/*, allow
p, proj:data:developer, logs, get, data/*, allow
```

Note the Pod rule: teams can delete Pods, but not other resources through the UI. That's enough to unstick a workload without being able to remove things by hand that Git should own.

### 5. The platform team keeps the onboarding

Namespaces, quotas, limit ranges, network policies and the shared secrets a team may use are created by the platform team, not by the team's own repo. Onboarding a team is a small, reviewed change:

1. Create the Keycloak group (or map an existing LDAP group).
2. Create the namespace with its quota and limits.
3. Create the team's AppProject with its repo, namespace and role.

From then on, the team works on its own.

### 6. Git is the audit log

Every change to a team's apps is a commit in the team's repo, and every change to its boundaries is a commit in the platform repo. "Who changed what, and who approved it?" is answered by Git history, not by digging through ArgoCD or cluster logs. Turning on `orphanedResources: warn` also flags anything in the namespace that didn't come from Git.

## What this design doesn't cover

ArgoCD's boundaries control **what gets deployed**. They don't control **how it behaves once it runs**. For a complete picture, add:

- **Network isolation:** default-deny NetworkPolicies per namespace, so teams can't reach each other's services by default.
- **Policy as code:** Kyverno or Gatekeeper to require resource limits, non-root containers and signed images, whatever the manifest says.
- **Secret boundaries:** if teams may create `ExternalSecret`s, they may be able to read any secret in the store. Keep those with the platform team, or scope a SecretStore per namespace.

## How it grows

Self-service doesn't need a full developer portal on day one. A path that delivers something useful at each step:

```
ArgoCD self-service  ──▶  automated namespace onboarding  ──▶  app templates (golden paths)  ──▶  developer portal (Backstage)
```

Each step builds on the boundaries above. A portal that creates apps still needs AppProjects to enforce what those apps can do.

The second step, namespaces, is written up in [Namespace-first self-service with Rancher and ArgoCD](namespace-first-self-service.md): teams create their own namespaces in a Rancher project the platform owns, and ArgoCD is never allowed to.

## Checklist for your own platform

- [ ] `policy.default` is empty, not `role:readonly`
- [ ] Every team has its own AppProject
- [ ] Each project allows only the team's repo and namespace
- [ ] `clusterResourceWhitelist` is empty for team projects
- [ ] Namespaced kinds are an allow-list, without RBAC, quotas or network policies
- [ ] Team roles map Keycloak or LDAP groups, not individual users
- [ ] Teams can sync, roll back, restart and read logs without help
- [ ] The `default` AppProject is locked down, so an app that forgets its project can't deploy anything
- [ ] NetworkPolicies and admission policies cover what ArgoCD can't

## Related

- [ADR-0002: One Keycloak realm with a client per tool](decisions/0002-keycloak-realm-design.md)
- [ADR-0003: Split each tenant into two ArgoCD AppProjects by owner](decisions/0003-tenant-isolation-with-argocd-appprojects.md)
- [Namespace-first self-service with Rancher and ArgoCD](namespace-first-self-service.md)
- [ArgoCD RBAC documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [ArgoCD Projects documentation](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- [ArgoCD Keycloak integration](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/keycloak/)
