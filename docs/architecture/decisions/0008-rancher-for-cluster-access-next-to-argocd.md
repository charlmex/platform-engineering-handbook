# ADR-0008: Rancher for cluster access and namespaces, next to ArgoCD

| | |
|---|---|
| **Status** | Accepted. Builds on [ADR-0002](0002-keycloak-realm-design.md) (one realm, groups decide roles), [ADR-0003](0003-tenant-isolation-with-argocd-appprojects.md) (AppProjects) and [ADR-0007](0007-environments-as-clusters-with-one-applicationset.md) (hub and clusters) |
| **Date** | 2026-12-13 |
| **Area** | Architecture / Security / Developer experience |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `values/rancher.yaml`, `base/rancher/`, the `rancher` and `rancher-config` components in `platform/values.yaml`, the `rancher` CI job. [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform): the namespace self-service flow |

## Context

The platform deploys everything through ArgoCD. Tenants get an AppProject that lets them deploy workload kinds into their own namespace, and nothing else ([ADR-0003](0003-tenant-isolation-with-argocd-appprojects.md)). That rule has a gap: the namespace itself. A tenant AppProject may not create Namespaces, quotas or RBAC, so today a platform admin creates every namespace by hand (in Git, `base/tenants/<team>`) before the team's first deploy can sync.

At work we closed that gap with Rancher. Rancher and ArgoCD logged in through the same Keycloak realm. Each team had a Rancher Project that matched its ArgoCD project, and Keycloak groups decided who belonged to which. A developer logged in to Rancher, created the namespace they needed inside their team's Project, and their ArgoCD Application could then sync into it. Nobody waited on an admin, and Rancher's Project still limited which namespaces a team could create and what quota they got.

There was also no single place in these repos to see the clusters, their workloads and their health as a person rather than through `kubectl`. With a hub and two more clusters ([ADR-0007](0007-environments-as-clusters-with-one-applicationset.md)), that starts to matter.

The constraint is the laptop. The dev platform already runs on one kind node and needs about 7 GB of memory. The full-platform CI job takes 10 to 18 minutes.

## Problem

Should the platform run a cluster management layer for people (login, clusters, namespaces), and if so, how do we add it without making ArgoCD less of the single source of truth, the laptop setup heavier for everyone, or CI slower?

## Options considered

### Option A: Do nothing, admins keep creating namespaces in Git

- How it works: a team asks, a platform admin adds `base/tenants/<team>`, ArgoCD syncs it.
- Pros: everything stays in Git. Nothing new to run.
- Cons: every new namespace is a ticket and a PR for the platform team. It doesn't scale past a few teams, and it's the bottleneck the self-service setup was meant to remove.

### Option B: Let tenant AppProjects create their own Namespaces

- How it works: add Namespace to the tenants project's `clusterResourceWhitelist`, with a naming rule.
- Pros: no new tool.
- Cons: ArgoCD can't limit *which* namespaces a project creates beyond its destination list, and can't attach a quota when they're created. A team that can create namespaces through ArgoCD can also delete them by pruning. It weakens the guard rail ADR-0003 is built on.

### Option C: A namespace operator (Capsule, HNC) or a custom controller

- How it works: tenants create a Tenant-scoped namespace object, and the operator enforces quotas and ownership.
- Pros: lighter than Rancher. Fully declarative.
- Cons: still no UI for the people who need one, and no cluster overview. Another CRD set to learn, and it isn't what the team at work used.

### Option D: Rancher on the hub, with Keycloak login and Projects

- How it works: Rancher runs once, on the hub next to ArgoCD. It logs in through the same Keycloak realm, and group bindings decide who is admin. Each team gets a Rancher Project that lines up with its AppProject. Developers create namespaces in their Project in Rancher, and ArgoCD deploys into them. Other clusters are imported into Rancher as downstream clusters.
- Pros: the workflow already proven at work. A UI with cluster and workload views. Project quotas and membership come built in.
- Cons: Rancher is heavy (about 1 to 1.5 GB idle, more on first start). It brings its own controllers and CRDs, and its own GitOps engine (Fleet). Its configuration is mostly made for clicking.

## Decision

Option D, with four rules:

1. **Rancher is an opt-in add-on, not part of the default dev platform.** A cluster labelled `addons.platform.charlmex.io/rancher=true` gets it (`RANCHER=1 scripts/kind-up.sh`). Everyone else's laptop and the full-platform CI job don't change.
2. **ArgoCD stays the only thing that deploys.** Fleet's continuous delivery is switched off. Rancher manages access, Projects and namespaces. It does not deploy workloads.
3. **Rancher's configuration is in Git too.** The Keycloak auth provider, who may log in, and who is admin are synced by ArgoCD from `base/rancher/`, not clicked in the UI.
4. **One realm, one set of groups.** Rancher uses the same `platform` realm and `groups` claim as ArgoCD and Grafana. `platform-admins` are Rancher admins. `developers` can log in and get nothing else globally. What a team can do comes from its Project membership.

## Why

**It removes the bottleneck without weakening the guard rail.** Option B would give ArgoCD a power it has no good way to limit. With Rancher, namespace creation goes through a Project, which already knows which team owns it and what quota applies. Tenant AppProjects stay exactly as strict as ADR-0003 made them. They can only deploy into a namespace that exists, and Rancher is where it's allowed to come into existence.

**Two tools, two jobs, one identity.** The risk with Rancher next to ArgoCD is two control planes fighting over the same objects. Splitting the jobs avoids that. ArgoCD owns what runs. Rancher owns who may see and create namespaces. Fleet's GitOps is off, so there's one deploy path. The shared realm means a person's group membership answers "what can I do" in both tools the same way.

**Opt-in because of the laptop.** Rancher alone costs about as much memory as all the components the lite profile drops. Making it a default would push the minimum laptop from 7 GB to roughly 8.5 GB for something not every change needs. The add-on label also fits the existing model: what runs on a cluster is decided by its labels and Git, not by a separate script.

**Settings for kind, and why.**

- **Version 2.16 from the `latest` channel.** The kind node runs Kubernetes 1.37, and the Rancher chart refuses to install on a newer Kubernetes than it supports. 2.16 is the first release that accepts 1.37, and it hadn't reached the `stable` channel yet. The pin moves to `stable` once it's promoted.
- **No cert-manager and no Rancher Ingress.** TLS ends at Traefik like every other UI. Rancher runs with `tls: external` and an IngressRoute, so it doesn't need cert-manager. That matters because cert-manager is a heavy component the lite profile skips.
- **Turtles (Cluster API) off.** The hub imports clusters it didn't create, so it doesn't need to provision new ones. That saves several hundred MB.
- **One replica** and a 2 Gi memory limit.

**Least privilege for developers.** By default Rancher gives every new user the global role `user`, which can create clusters and cloud credentials. On a shared hub that's too much. Git sets `user-base` as the default instead, so a developer who logs in has no rights until a Project grants them. Login itself is `restricted` to the two platform groups.

**Keep the long CI job long, not longer.** The full-platform e2e job already takes 10 to 18 minutes. Rancher gets its own job that runs in parallel on the lite profile: kind, ArgoCD, Keycloak and Rancher. It checks the login as a browser would. `platform-admin` must come back as a Rancher admin who can see the local cluster. `developer` must see no cluster and hold only `user-base`. The PR's wall-clock time stays the same, and a broken Rancher config still can't merge.

## Consequences

- **Easier:** teams create their own namespaces inside their Project, and ArgoCD deploys there. There's one UI to see the hub and every imported cluster. Rancher's auth and admin bindings are reviewed in PRs like everything else.
- **Harder or riskier:**
  - Rancher runs with cluster-admin, and so do the system charts it installs itself (Fleet, its webhook). Those namespaces (`cattle-system`, `cattle-fleet-*`, the CAPI ones) are exempt from the Kyverno policies, the same way `kube-system` is, because their manifests aren't ours to fix. Namespaces that tenants create in Projects are not exempt.
  - Some of the Git config is partial: an AuthConfig and two built-in GlobalRoles that Rancher creates and owns. ArgoCD sets only our fields (server-side apply) and is told never to prune them.
  - ArgoCD's controller now caches Rancher's CRDs too, so its memory limit had to have room for them.
- **To maintain:** the Rancher chart and the kind node's Kubernetes version have to move together, because the chart enforces a maximum. The pin moves from `latest` to `stable` once 2.16 is promoted. Rancher Projects and AppProjects for each team have to stay in line (the self-service repo owns that).
- **Revisit when:** a team needs namespaces on a cluster other than the hub, which means importing it into Rancher. Also revisit if Rancher's resource cost on the hub stops being worth it next to a lighter namespace operator (Option C).

## Outcome (fill in later)

To fill in once teams have used the self-service flow: did namespace requests to the platform team go to zero? Did the Rancher Project and AppProject for a team ever drift apart?
