# Namespace-First Self-Service with Rancher and ArgoCD

**A design guide for letting teams create their own namespaces, without letting their deployments create them, and without a ticket to the platform team.**

Reference implementation: [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) (manifests, admission policy, and a CI test that logs in to Rancher and ArgoCD as each team)

---

## The gap that self-service deployments leave

[Self-service deployments with ArgoCD](self-service-deployments-with-argocd.md) locks each team into an AppProject: one repo, its own namespaces, and no cluster-scoped resources. That last rule is the important one, and it has a consequence that shows up on the first day: **a team's AppProject cannot create the namespace it deploys to.** `Namespace` is cluster-scoped.

So who creates the namespace? There are three usual answers, and two of them are bad.

| Option | What happens |
|---|---|
| **The platform team creates every namespace** | Safe, and a ticket queue. Every new service, preview environment or batch job that wants its own namespace waits on someone who doesn't know the app. Teams start cramming unrelated things into one namespace to avoid asking. |
| **ArgoCD creates it** (`CreateNamespace=true`, or `Namespace` in the AppProject's allow-list) | Fast, and the boundary is gone. A team can create *any* namespace with *any* labels, including `pod-security.kubernetes.io/enforce: privileged` or a name another team's project deploys to. A typo in a destination quietly creates a namespace nobody owns. |
| **The team creates it, in a boundary the platform owns** | This guide. |

This is the pattern we ran at work: Rancher and ArgoCD on one Keycloak realm, a Rancher project per team mirroring its ArgoCD project, and the rule that a namespace is created by its team in Rancher, never by a deploy.

## The pattern

```
                       Keycloak (one realm)
                group /Users/Data  ── the only grant ──┐
                 │                                     │
     rancher client: groups=[Data]        argocd client: groups=[/Users/Data]
                 │                                     │
                 ▼                                     ▼
      Rancher project p-data                  ArgoCD AppProject data
      role: namespace-self-service            destinations: data, data-*
                 │                                     │
   1. team creates namespace data-reports    2. team syncs its app into data-reports
      (gets the project's quota + limits)       (fails until step 1 is done)
                 │                                     │
                 └──────────▶ admission policy ◀───────┘
                     names, projects and creators of namespaces
```

Four pieces, each doing one job:

| Piece | Job |
|---|---|
| **One Keycloak realm, one client per tool** | A person's team is one group membership. Adding them to `/Users/Data` gives them the data project in Rancher and in ArgoCD; removing them takes both away. ([ADR-0002](decisions/0002-keycloak-realm-design.md) has the realm design.) |
| **A Rancher project per team** | Where the team creates namespaces. The project, which the platform team owns, carries the quota, the default container limits, and who may create namespaces in it. |
| **An AppProject per team** | Deploys only into the namespaces that team can create (`<team>`, `<team>-*`), and can't create any. |
| **A namespace admission policy** | Makes the names mean something: a `data-*` namespace can only exist in the data team's Rancher project, and ArgoCD can't create namespaces at all. |

## Why the team, and why not ArgoCD

### A namespace is a decision, a sync isn't

Creating a namespace decides where something lives, how much it may use, and how strict its Pod Security is. That should be a deliberate act by a person who owns the result. A sync is the opposite: it is meant to be repeatable and boring, and it runs whenever Git changes. Tying namespace creation to a sync turns a destination typo into a new, unowned namespace, and makes deleting an Application a question of whether the namespace (and everything else in it) goes too.

Namespace-first keeps the two apart. The namespace exists before the first deploy, created on purpose by its owner, and ArgoCD only ever fills it.

### The platform's guardrails come from the project, not from the team

In a namespace created by the team, who writes the ResourceQuota and the LimitRange? Not the team: those are exactly the kinds an AppProject keeps off its allow-list, because a team that writes its own quota has no quota.

A Rancher project solves this without a ticket. The platform team sets `resourceQuota` (the team's total), `namespaceDefaultResourceQuota` (each namespace's share) and `containerDefaultResourceLimit` on the project in Git, and Rancher puts a ResourceQuota and a LimitRange into every namespace created in it. The team gets as many namespaces as it likes, inside a budget it can't change.

### Admins creating namespaces doesn't scale, and isn't safer

"Only admins create namespaces" sounds like the cautious option. In practice:

- The admin creating the namespace knows less about it than the team asking for it. The request says "please create `data-reports`", and the review is a formality.
- Every namespace becomes a dependency on the platform team's queue, so teams stop asking. Unrelated workloads end up sharing a namespace, which is worse isolation than a namespace per workload.
- The things that actually need control, the quota, the limits, the Pod Security level, the name, can all be enforced by the platform without a person in the loop. Once they are, the admin adds a delay and nothing else.

The platform team's job moves from creating namespaces to owning the rules for them: one Rancher project and one line in the admission policy per team, reviewed once in a pull request.

## The rules that hold it together

Rancher and ArgoCD each enforce their half. The gap between them is closed by a `ValidatingAdmissionPolicy`, which runs in the API server for every request, cluster admins included, so the rules hold whether a namespace comes from the Rancher UI, kubectl or a controller. No extra controller to run: VAP has been GA since Kubernetes 1.30.

| Rule | Why |
|---|---|
| **ArgoCD's service accounts can't create namespaces** | The AppProject already has no `Namespace` in its allow-list. This is the backstop for `CreateNamespace=true`, a project someone loosens later, or a future ArgoCD behaviour change. Defence in depth for the one rule the whole pattern rests on. |
| **A namespace named `data` or `data-*` can only exist in project `p-data`** | So the AppProject destination `data-*` always means "a namespace the data team created". Without it, an admin, or another team, could make `data-oops` and the data team's apps would deploy into it. |
| **A namespace in `p-data` must be named `data` or `data-*`** | So one team can't create a namespace another team's AppProject deploys to. |
| **A namespace in a team project must enforce Pod Security `baseline` or `restricted`** | Teams pick their level (Rancher's `updatepsa` permission), but `privileged` isn't on the menu. |

The team-to-project map lives in the policy itself, and a static check in CI fails if it drifts from the Rancher projects or the AppProjects.

## The Rancher role: create namespaces, read the rest

The role a team gets in its Rancher project is deliberately small:

```yaml
kind: RoleTemplate
metadata:
  name: namespace-self-service
context: project
roleTemplateNames: [read-only]      # see workloads, logs, events
rules:
  - apiGroups: [""]
    resources: [namespaces]
    verbs: [create]                 # Rancher turns this into managing the project's namespaces
  - apiGroups: [management.cattle.io]
    resources: [projects]
    verbs: [updatepsa]              # set the Pod Security labels
```

No workloads. Rancher's UI makes it easy to "just edit the Deployment", and if teams can, the cluster drifts from Git and ArgoCD fights them. With this role, Rancher is where a team creates namespaces and looks at what runs; ArgoCD is where it changes what runs.

Two Rancher settings matter as much as the role:

- **Auth in `restricted` mode**, allowing only the admin group plus anyone who is a member of a project or cluster. A realm user in no team group gets no Rancher account, which matches ArgoCD's empty `policy.default`.
- **`user-base` as the default global role** for new users, not `user`. `user` can create clusters; team members should get nothing outside their project.

## Things that bite

**Rancher matches Keycloak groups by name, ArgoCD by path.** ArgoCD's RBAC was written against full paths (`/Users/Data`). Rancher's Keycloak OIDC provider makes a principal from each entry in the `groups` claim, and if it finds a `full_group_path` claim it splits each path into one group per element, so `/Users/Data` becomes two groups, `Users` and `Data`. The fix is one client per tool with its own group mapper: full path on for `argocd`, off for `rancher`, and Rancher bindings that say `keycloakoidc_group://Data`. The catch is that group names must now be unique across the whole realm, which a nested `/Users/...` tree doesn't guarantee. Check it in CI.

**Rancher project bindings live in a namespace Rancher creates.** A ProjectRoleTemplateBinding for project `p-data` in cluster `local` goes in the project's backing namespace, `local-p-data`, which Rancher's webhook creates when the project is created. Apply projects first, wait for the namespaces, then the bindings. In GitOps, that's two sync waves.

**Projects applied from Git get an owner unless you say otherwise.** Rancher makes the creator of a project its owner. When the creator is whoever ran `kubectl apply` or the GitOps controller, that's a surprise owner. Annotate projects with `field.cattle.io/no-creator-rbac: "true"`.

**The first deploy fails, on purpose.** A team that writes its Application before creating the namespace gets a failed sync because the namespace doesn't exist. Adding `CreateNamespace=true` doesn't help: ArgoCD refuses it with "resource :Namespace is not permitted in project data", and if the AppProject were ever loosened, the admission policy refuses it with a message that says to create the namespace in Rancher. Say so in onboarding docs, so nobody "fixes" it by loosening the AppProject.

**Rancher is a big moving part.** It runs its own webhook, Fleet and a stack of controllers, and on a kind cluster it is most of the memory. In CI the end-to-end test takes about 6 minutes with Rancher against 3 without. In the reference implementation the core flow is tested on every push with the namespace created by kubectl, exactly as Rancher creates it, and a separate workflow repeats the whole thing through a real Rancher: log in through Keycloak's login form, create the namespace, deploy.

## When this pattern doesn't fit

- **No Rancher.** The pattern isn't about Rancher; it's about a platform-owned boundary in which teams create namespaces. Without Rancher, the same shape works with Capsule tenants, Kiosk-style spaces, or hierarchical namespaces (HNC), keeping the admission policy's naming rule. A developer portal (Backstage) that commits a namespace request to Git is another route, at the cost of a review step.
- **Namespaces per environment in one cluster.** If `data-dev` and `data-prod` share a cluster, the prefix rule still works, but environments are better as clusters (see [ADR-0007](decisions/0007-environments-as-clusters-with-one-applicationset.md)).
- **Very few, very stable teams.** With three teams that each need one namespace a year, an admin creating them is fine. The pattern pays off when namespaces are cheap and frequent: per service, per feature branch, per batch pipeline.

## Checklist

- [ ] One Keycloak realm for Rancher and ArgoCD, one client per tool
- [ ] Group names unique across the realm (Rancher matches names, not paths)
- [ ] One Rancher project per AppProject, with a quota, a default namespace quota and default container limits
- [ ] Each team bound to a role that can create namespaces in its own project and read the rest, nothing more
- [ ] Rancher auth in `restricted` mode; `user-base` as the default global role
- [ ] AppProject destinations are exactly the names the team can create (`<team>`, `<team>-*`)
- [ ] No `Namespace` in any team's `clusterResourceWhitelist`
- [ ] An admission policy that stops ArgoCD creating namespaces, ties name prefixes to projects, and refuses `privileged`
- [ ] A CI check that the Rancher projects, the AppProjects and the policy agree
- [ ] Onboarding docs that say "create the namespace in Rancher first"

## Related

- [Self-service deployments with ArgoCD](self-service-deployments-with-argocd.md)
- [ADR-0002: One Keycloak realm with a client per tool](decisions/0002-keycloak-realm-design.md)
- [ADR-0003: Split each tenant into two ArgoCD AppProjects by owner](decisions/0003-tenant-isolation-with-argocd-appprojects.md)
- [ADR-0008: Rancher for cluster access next to ArgoCD](decisions/0008-rancher-for-cluster-access-next-to-argocd.md)
- [Rancher: Configure Keycloak (OIDC)](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/authentication-permissions-and-global-configuration/authentication-config/configure-keycloak-oidc)
- [Rancher: Projects and namespaces](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/manage-clusters/projects-and-namespaces)
- [Kubernetes: Validating Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
