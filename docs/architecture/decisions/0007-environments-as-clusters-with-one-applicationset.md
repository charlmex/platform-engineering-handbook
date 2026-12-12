# ADR-0007: Environments are clusters, deployed from one ApplicationSet

| | |
|---|---|
| **Status** | Accepted. Builds on [ADR-0001](0001-argocd-app-of-apps.md): App-of-Apps stays, an ApplicationSet now creates one per cluster |
| **Date** | 2026-12-05 |
| **Area** | GitOps / Architecture |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `bootstrap/platform-appset.yaml`, `platform/`, `values/<env>/`, [PR 4](https://github.com/charlmex/k8s-platform-bootstrap/pull/4) |

## Context

The platform started as a single dev cluster on kind, with one root App-of-Apps reading `clusters/dev`. Optional components lived in `clusters/optional`. That was fine for one cluster.

The next step was staging and prod. They need the same components, with real differences: a LoadBalancer instead of a NodePort, highly available Kyverno (its webhook is fail-closed), persistent Prometheus with longer retention, HTTPS on a real domain, and backups to another region. I only have one cluster locally, so the other two have to be proven without running them.

[ADR-0001](0001-argocd-app-of-apps.md) chose App-of-Apps over ApplicationSet and said to revisit when per-cluster folders start to drift. Adding two more clusters was that moment.

## Problem

Two questions:

1. Is an environment a namespace on a shared cluster, or its own cluster?
2. How do we deploy the same platform to every environment, with only the real differences written down, and without copying a folder per cluster?

## Options considered

### Environments as namespaces on one cluster

- Pros: cheaper, one thing to run.
- Cons: Kyverno, Traefik and the Prometheus Operator install cluster-wide CRDs and webhooks. There can be only one version of each per cluster, so staging can't test a Kyverno upgrade before prod. A broken admission webhook in "staging" blocks "prod" too.

### Environments as clusters

- Pros: each environment can run its own versions of cluster-wide tools. Failure in one doesn't reach the others.
- Cons: more clusters to pay for and register.

### Option A: A folder per cluster

- How it would work: `clusters/dev`, `clusters/staging`, `clusters/prod`, each with its own Application manifests.
- Pros: each file is plain and readable.
- Cons: three copies of every component. A chart bump is three edits, and the copies drift.

### Option B: Kustomize overlays

- Pros: no templating language.
- Cons: patching Application manifests (chart version, values file list, destination) per environment gets awkward fast, and the component list itself still differs per environment.

### Option C: An ApplicationSet with a cluster generator, rendering a Helm "platform" chart

- How it would work: every cluster registered in ArgoCD with a `platform.charlmex.io/env` label gets a `platform-<env>` App-of-Apps. That app is a small Helm chart (`platform/`) whose `values.yaml` lists every component (chart, pinned version, wave, namespace). `envs/<env>.yaml` overrides only what differs.
- Pros: one definition. Adding a cluster is registering it with a label. Per-environment differences are visible in one small file.
- Cons: one more layer (ApplicationSet → app of apps → components). Helm templating to read.

## Decision

Environments are clusters. One ApplicationSet with a cluster generator creates a `platform-<env>` App-of-Apps per labelled cluster, which renders the `platform/` chart with that environment's overrides and creates `<env>-<component>` Applications.

```
root (applied once by kind-up.sh)
 └─ ApplicationSet "platform" (cluster generator)
     └─ platform-<env>, one per cluster labelled platform.charlmex.io/env
         └─ <env>-traefik, <env>-kyverno, ... one Application per component
```

Clusters are registered with `argocd cluster add`, not committed, because the cluster Secret holds credentials. What runs on each cluster is declared in Git.

## Why

**Cluster-wide tools decided the first question.** If a component installs CRDs or admission webhooks, its blast radius is the whole cluster. Environments that share a cluster can't test upgrades of those components independently, which removes most of the point of having a staging.

**The difference between environments should be the only thing you read.** With Option C, `envs/prod.yaml` says "Kyverno: 3 replicas, Prometheus: 50 Gi and 15 days, revision: <a tagged release>" and nothing else. A reviewer can see exactly how prod differs from dev. With folder copies, the differences are hidden among thousands of identical lines.

**Promotion becomes a one-line change.** Each environment can pin its own Git `revision`. Promoting prod is changing `revision` in `envs/prod.yaml` to a tag that ran on staging. Trying a chart upgrade on staging first is overriding its `version` in `envs/staging.yaml`.

**It keeps what ADR-0001 got right.** The child Applications didn't change shape, as ADR-0001 predicted. Sync waves and the Application health check work inside each `platform-<env>` exactly as before.

**Prove what you can't run.** CI renders and validates dev, staging and prod on every PR (`helm lint`, kubeconform, kube-linter), then deploys dev to kind through the same root → ApplicationSet → platform-dev chain that master uses. Staging and prod are never deployed in CI, but a broken overlay can't merge.

## Consequences

- **Easier:** a new environment is one `argocd cluster add` with a label. Optional components are `enabled: false` entries that an environment flips on. Profiles came almost for free: clusters labelled `profile=lite` skip components marked `heavy`, which saves about 2.5 GB on a laptop.
- **Harder:** three layers of Applications to explain. App names changed (`traefik` → `dev-traefik`), which broke existing local clusters once.
- **To maintain:** Renovate has to read chart versions from `platform/values.yaml` and every env file. `wait-for-apps.sh` has to work out the expected set of apps from what each parent lists, because apps now appear in stages.
- **Revisit when:** environments need to be managed from separate ArgoCD instances (for example, prod isolated from a shared hub), or when the number of clusters makes a Git or matrix generator a better fit than labels.

## Outcome

The full chain runs in CI on every PR and dev has reached Synced + Healthy on every run since. Staging and prod overlays render and validate. The first real test of this decision will be registering an actual staging cluster and checking that only the documented differences show up.
