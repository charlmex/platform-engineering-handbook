# ADR-0013: Adoption model: a platform repo per organisation, an app repo per team

| | |
|---|---|
| **Status** | Proposed. Sets the direction for the prod overlay in [ADR-0012](0012-production-readiness-of-the-bootstrap-platform.md) |
| **Date** | 2026-12-21 |
| **Area** | Architecture / GitOps / Platform as a product |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) ([docs/adopting-this-platform.md](https://github.com/charlmex/k8s-platform-bootstrap/blob/main/docs/adopting-this-platform.md)), [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) |

## Context

[ADR-0012](0012-production-readiness-of-the-bootstrap-platform.md) decided to make the bootstrap platform production-ready with a prod overlay. That raises the next question: once a real organisation runs it, who owns what?

The organisation's platform team will need tools this repo doesn't have, such as a service mesh, a developer portal or a commercial scanner, and adding those is their job, not this repo's. Their application teams need to ship their own software without touching the platform. And upstream, this repo will keep improving, and they should be able to take those improvements without starting over.

Today three things make that unclear:

- **The start-up script looks like the platform.** `scripts/kind-up.sh` creates the cluster, installs ArgoCD, writes OpenBao's unseal key and registers the cluster. To a newcomer it can look as if the platform lives in that script, and as if every change means running it again.
- **The repo URL is hard-coded.** `platform/values.yaml`, `bootstrap/root-app.yaml`, `bootstrap/platform-appset.yaml` and `bootstrap/projects.yaml` all point at `github.com/charlmex/k8s-platform-bootstrap`.
- **The example team's app lives in the platform repo.** `apps/demo-app/deploy/` is synced as a component of the platform, and the `tenants` AppProject may only read the platform repo. That is fine for a demo, but it is the wrong shape for real teams.

## Problem

How does an organisation adopt this platform, extend it, keep taking upstream improvements, and let its application teams deploy their own software, in a way that someone new to it can understand in a few minutes?

## Options considered

### Option A: Everyone uses this repo directly

- How it would work: organisations point their clusters at this repo and teams add their apps to it.
- Pros: nothing to copy.
- Cons: the organisation can't change anything without a change upstream, every team's app lands in one repo with one set of reviewers, and an upstream change rolls out to everyone's production the moment it merges.

### Option B: One repo per organisation for everything

- How it would work: the organisation copies this repo, and its platform team and every app team commit to that copy.
- Pros: one place to look.
- Cons: app teams need write access to the repo that defines the cluster's security policies. Every app change goes through platform reviewers, so the platform team becomes a bottleneck, which is the opposite of self-service.

### Option C: A platform repo per organisation and an app repo per team

- How it would work:
  1. **The platform repo** is the organisation's own copy (a fork, or a repo created from this one as a template) and its platform team owns it. Its first change points the repo URL at itself.
  2. **The script is day 0 only.** `kind-up.sh` (or its `SKIP_CLUSTER=1` / `ENV=` form on an existing cluster) installs ArgoCD and the root app once per cluster. After that, every change is a commit to the platform repo, and ArgoCD rolls it out.
  3. **New tools are toggled components.** A tool is an entry under `components` in `platform/values.yaml` (chart, pinned version, wave, namespace) plus `values/<tool>.yaml`, the same way Rancher and the AI assistant were added as add-ons, switched on per environment or per cluster label.
  4. **Upstream improvements come as tagged releases.** This repo tags versions (`v1.0.0` and on) with release notes. The organisation merges a tag into its copy, runs it on staging by pinning `revision` in `envs/staging.yaml`, then on prod. Keeping its own changes in `envs/<env>.yaml`, `values/<env>/` and new components keeps those merges small.
  5. **App teams own app repos.** A team is onboarded by the platform team: a namespace, a quota, the secrets it may use, a Keycloak group, and an ArgoCD project that may read only that team's repos and deploy only to its namespaces. From then on the team deploys from its own repo, with Kyverno, quotas, SSO groups and secrets from OpenBao as guard rails. [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) is this model: a team creates its namespaces in its Rancher project and deploys into them with its own AppProject.
- Pros: each repo has one owner. App teams never need write access to the platform, and the platform team never reviews app changes. Upstream changes reach production only when the organisation chooses.
- Cons: two kinds of repos to explain, a copy to keep in step with upstream, and upstream has to take release discipline seriously.

### Option D: Do nothing

- The repo stays a demo you run, not a platform you adopt. Every organisation would work out the ownership line on its own, probably as Option A or B.

## Decision

Option C. **The platform team owns the platform repo, app teams own their app repos, and the line between them is a tenant onboarding request.**

Concretely, in k8s-platform-bootstrap:

- A short guide, `docs/adopting-this-platform.md`: who owns what, day 0, adding a tool, onboarding a team, taking upgrades.
- Versioned releases of the platform (tags and release notes), on the roadmap.
- The repo URL set in one place, so a copy changes one value instead of four files, on the roadmap.
- Team AppProjects that read the team's own repo, and the demo app moved to that shape, on the roadmap.

## Why

The ownership line is what makes a platform a product instead of a shared repo. If the platform team owns the cluster's definition and nothing else, it can say yes to every team without reviewing their code. If app teams own their repos and nothing else, they ship without a ticket and can't weaken the platform's policies. Onboarding is the one deliberate handshake between the two, and it is small: a namespace, a quota, a group, an AppProject.

Making the script day 0 only is what makes the model easy to explain. The script does what can't come from git (create a cluster, install the thing that reads git, write the one secret that must never be in git). Everything else is a commit, so "how do I add X?" always has the same answer.

Tagged releases protect the adopter. Without them, the only way to take an upstream fix is to take everything on main, and nobody can say which version a cluster runs.

Option A gives the organisation no control over its own production. Option B puts every team behind the platform team's reviews.

## Consequences

- **What gets easier:** explaining the platform in one sentence, onboarding a team without touching its code, and adding a tool without changing the bootstrap.
- **What gets harder or riskier:** the organisation's copy drifts if it edits shared files instead of its own env files, and merging releases gets painful. Upstream has to write release notes and avoid breaking changes inside a major version.
- **What we now have to maintain:** release tags and notes, the adoption guide, and an onboarding path that stays small.
- **When this decision should be revisited:** if onboarding becomes frequent enough to automate (a portal such as Backstage, or a Capsule tenant per team as in [ADR-0009](0009-one-shared-cluster-per-network-with-capsule-tenants.md)), or if several organisations want to share one upstream with different defaults, which would point towards publishing the platform chart as a versioned Helm chart instead of a repo to copy.

## Outcome (fill in later)

Not built yet. Record how long the first adoption took, how big the first release merge was, and how long onboarding a team takes.
