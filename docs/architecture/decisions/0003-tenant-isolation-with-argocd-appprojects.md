# ADR-0003: Split each tenant into two ArgoCD AppProjects by owner

| | |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-12-06 |
| **Area** | GitOps / Multi-tenancy |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `bootstrap/projects.yaml`, `base/tenants/demo/`, `docs/tenants.md` |

## Context

The platform exists to run other teams' software. The first tenant is `demo`, a small Go API with a Postgres database, a canary release, an SLO and a dashboard. Before onboarding it I had to decide how much a team can change through GitOps, and where the line between the platform team and the tenant team sits.

A tenant needs two kinds of things:

- **Things that limit the team:** its namespace, resource quota, limit range, and the secrets it is allowed to use (for example, S3 credentials for database backups).
- **Things the team runs:** Services, ConfigMaps, the Rollout, the Postgres cluster and its backups, monitors, alert rules and routes.

If the team can edit the first group, the limits mean nothing. A team that can raise its own quota doesn't have a quota.

The secrets matter most. The cluster's secret store can read every secret behind it. A team that could write its own `ExternalSecret` could pull any secret in the store into its namespace, including other teams' and the platform's.

## Problem

How do we let a team deploy and release its own app through ArgoCD, without letting it change its own limits, access other teams' secrets, or touch anything cluster-wide?

## Options considered

### Option A: One AppProject per team that covers everything

- How it works: a `demo` project syncs both the namespace setup and the app.
- Pros: simple, one project per team.
- Cons: the project has to allow quotas and ExternalSecrets, so the team's own manifests can change them too. Review of every PR is the only guard.

### Option B: Rely on Kubernetes RBAC alone

- How it works: give the team a Role in its namespace and let ArgoCD sync with broad rights.
- Pros: standard Kubernetes model.
- Cons: ArgoCD syncs with its own service account, not the team's. RBAC on the team's users doesn't stop what ArgoCD applies on their behalf. The control has to be in ArgoCD.

### Option C: Two AppProjects, split by owner

- How it works:
  - `tenant-onboarding`, owned by the platform team. It syncs `base/tenants/<team>/` and may create only Namespaces, ResourceQuotas, LimitRanges and ExternalSecrets.
  - `tenants`, used by the teams. It syncs the team's manifests, may deploy only to the team's namespace, creates nothing cluster-scoped, and allows only an explicit list of workload kinds.
- Pros: ArgoCD itself refuses a sync that breaks the rules. A team PR that adds a ResourceQuota or an ExternalSecret fails, whatever the reviewer misses.
- Cons: two projects to keep up to date. Onboarding a new team means editing both projects' destinations.

### Option D: A separate ArgoCD instance per team

- Pros: the strongest isolation.
- Cons: far more to run and upgrade, for a platform that has one team today. Too heavy at this stage.

## Decision

Option C. Each tenant is split by owner into two AppProjects. The platform team owns onboarding (`tenant-onboarding`). The tenant team owns its workloads (`tenants`). The `platform` project, which deploys the platform's own components, is explicitly blocked from creating quotas and limit ranges, so only onboarding can set them.

## Why

The guard has to sit where the change is applied. ArgoCD applies everything with its own rights, so AppProject rules are the place that actually stops a bad sync. Reviews still happen, but they become the second line instead of the only one.

Splitting by owner matches how the work is done. The platform team decides a team's limits and which secrets it gets. The team decides how its app runs. Each side gets one project with exactly the rights for its job.

I used an allow-list of kinds for `tenants` instead of a block-list. With a block-list, every new CRD installed on the cluster would be available to teams by default. With an allow-list, a team that needs a new kind asks for it, and the platform team adds it in review.

Teams still get self-service where it matters. The Keycloak `developers` group has an ArgoCD role on the `tenants` project that lets it sync its apps and abort, retry or promote its canary rollouts. It has read-only access to everything else.

## Consequences

- **Easier:** onboarding is a copy of `base/tenants/demo/` plus two lines in `platform/values.yaml`. A team can release on its own, including rolling back a bad canary, without waiting for the platform team.
- **Harder:** the kinds allow-list has to grow as teams need more (for example, a NetworkPolicy or a HorizontalPodAutoscaler). Each one is a small PR to the platform repo.
- **To maintain:** both projects' destination lists. A new team's namespace has to be added to each.
- **Risks left open:** the quota and kinds list limit *what* a team creates, not how it behaves at runtime. Network isolation between tenants (default-deny NetworkPolicies) and Kyverno policies in Enforce mode are the next layers.
- **Revisit when:** there are enough teams that per-team destinations become a chore (move to ApplicationSets that generate a project per team), or a tenant needs its own Git repo (add it to that team's `sourceRepos` only).

## Outcome

The demo tenant runs this way. In CI and on my laptop, the team's app synced through `tenants`, its Postgres backups used the ExternalSecret handed over by onboarding, and the canary analysis failed a deliberately broken pod as expected. A test that tries a forbidden kind through `tenants` and expects ArgoCD to refuse it would be a good addition.
