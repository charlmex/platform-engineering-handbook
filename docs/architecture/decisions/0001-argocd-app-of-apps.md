<!-- Draft: replace the Context section with the real details from the platform this was used on (team size, cluster count, what existed before). -->

# ADR-0001: Manage cluster add-ons with ArgoCD App-of-Apps

| | |
|---|---|
| **Status** | Accepted |
| **Date** | YYYY-MM-DD |
| **Area** | GitOps |
| **Related code** | [kubernetes-platform-bootstrap](https://github.com/charlmex) |

## Context

The platform runs a set of shared add-ons on every cluster: ingress controller, cert-manager, external-secrets, Prometheus, Grafana, Loki, Kyverno. Each one is a Helm chart with its own values.

Before this decision, add-ons were installed by running `helm install` from a laptop or a CI job. That worked for one cluster, but it caused problems as we grew:

- Nobody could say with confidence which version of each chart was running where.
- Bootstrapping a new cluster meant following a long manual checklist.
- Manual changes made during incidents stayed in the cluster and were lost on the next reinstall.

## Problem

How should we install and keep track of platform add-ons across several clusters, so that every cluster's state is visible and reproducible from Git?

## Options considered

### Option A: Keep Helm installs in CI pipelines

- How it would work: a pipeline per add-on runs `helm upgrade --install` on merge.
- Pros: the team already knows it, no new tool to run.
- Cons: push-based, so the pipeline needs cluster-admin credentials. No drift detection: if someone changes the cluster by hand, nothing notices.

### Option B: One ArgoCD Application per add-on, created by hand

- How it would work: install ArgoCD, then create each Application in the UI or with `kubectl apply`.
- Pros: drift detection and self-heal, pull-based.
- Cons: the Applications themselves aren't in Git, so a new cluster still needs manual setup. This moves the problem one level up without solving it.

### Option C: App-of-Apps

- How it would work: a single root Application points to a folder in Git that contains the Application manifests for every add-on. ArgoCD creates and manages the child Applications.
- Pros: the whole cluster is described in Git. A new cluster needs ArgoCD plus one root Application. Adding an add-on is a pull request.
- Cons: one more layer to understand. A mistake in the root app can affect every add-on.

### Option D: ApplicationSet

- How it would work: an ApplicationSet generates Applications from a template, using a cluster or Git generator.
- Pros: very little duplication across many clusters.
- Cons: templating makes per-cluster exceptions harder to read. More than we needed at our scale.

## Decision

Use App-of-Apps (Option C), with one root Application per cluster.

## Why

The main goal was that a cluster can be rebuilt from Git with no manual steps, and that anyone can open the repo and see exactly what runs where. Option A gives no drift detection. Option B still leaves the Application definitions outside Git. Both C and D meet the goal.

I chose App-of-Apps over ApplicationSet because with a small number of clusters, plain Application manifests are easier to read and review than templates. A reviewer can see the exact chart version and values in the diff. When we reach the point where copying a folder per cluster becomes painful, moving to an ApplicationSet is a contained change, because the child Applications don't change shape.

## Consequences

- **Easier:** bootstrapping a cluster, upgrading a chart (a one-line PR), auditing what is deployed, recovering from manual changes.
- **Harder:** the root Application becomes critical. A bad change there can remove every add-on, so it has `prune` disabled and changes to it need review.
- **To maintain:** ArgoCD itself, and its upgrades. Sync waves are needed so CRDs and dependencies (cert-manager before anything that requests certificates) install in the right order.
- **Revisit when:** the number of clusters grows enough that per-cluster folders start drifting apart. At that point, evaluate ApplicationSet.

## Outcome

_To be filled in after running this for a while._

Update: the "revisit" point came when staging and prod were added. App-of-Apps stayed, and an ApplicationSet now creates one per cluster. See [ADR-0007](0007-environments-as-clusters-with-one-applicationset.md).
