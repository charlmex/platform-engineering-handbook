# ADR-0009: One shared cluster per network, with Capsule tenants for dev, test and prod

| | |
|---|---|
| **Status** | Proposed. Revisits the first question of [ADR-0007](0007-environments-as-clusters-with-one-applicationset.md) (environments as clusters) for a different constraint: the same environments in two separate networks |
| **Date** | 2026-12-13 |
| **Area** | Architecture / Kubernetes / Security |
| **Related code** | [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab): Capsule tenants and vclusters on one kind cluster, with CI that checks what each one isolates |

## Context

This ADR works through a scenario that comes up whenever clusters are about to be rebuilt, for example on new hardware. Each environment is its own cluster: dev, test and prod. There are two separate networks, and each one has the same three environments. That is six clusters to upgrade, patch, back up, monitor and keep in line with each other.

The obvious way to cut that is one big cluster per network, two in total. Dev, test and prod become [Capsule](https://projectcapsule.dev) tenants inside it instead of clusters.

Dev clusters usually have a second job that never appears on a diagram. They are where people try things: a new operator, a CRD upgrade, a different ingress controller, a Kubernetes upgrade, a tool under evaluation. If it goes wrong, only dev breaks. The question here is whether a Capsule tenant can still be that place.

[ADR-0007](0007-environments-as-clusters-with-one-applicationset.md) answered "namespace or cluster?" for my own platform and chose clusters, because tools that install CRDs and webhooks can't be upgraded per environment on a shared cluster. That reasoning still holds. What differs here is the cost on the other side: six clusters across two networks, not three in one.

## Problem

Should dev, test and prod share one cluster per network as Capsule tenants? If they do, where do experiments with cluster-wide tools and upgrades happen, so that "trying something in dev" can't break prod?

## How Capsule works, in short

Capsule is an operator with admission webhooks. A `Tenant` is a group of namespaces with owners (users or groups from SSO). Owners can create namespaces in their tenant, and Capsule copies the tenant's rules into each one: resource quotas, limit ranges, network policies, a node selector, allowed storage, ingress and priority classes, and role bindings. A tenant's quota can be shared across all its namespaces.

It's a policy layer on top of namespaces. Everything is still one API server, one set of CRDs, one set of admission webhooks, one CNI and one Kubernetes version.

## What a tenant isolates and what it doesn't

The lab tests every row of this table in CI.

| | Capsule tenant | vcluster inside a tenant | Separate cluster |
|---|---|---|---|
| Who can create namespaces, and how many | ✅ | ✅ | ✅ |
| RBAC per environment | ✅ | ✅ | ✅ |
| Resource quota per environment | ✅ | ✅ (the host tenant's quota still applies) | ✅ |
| Network policy between environments | ✅ | ✅ (the host tenant's policy still applies) | ✅ |
| Dedicated nodes for prod | ✅ (node selector per tenant) | ✅ (inherits the tenant's) | ✅ |
| CRDs and operator versions | ❌ shared by all | ✅ own API server | ✅ |
| Admission webhooks | ❌ a broken one blocks every tenant | ✅ only breaks the vcluster | ✅ |
| API server load and outages | ❌ shared | Partly: own API server, shared nodes | ✅ |
| CNI, CSI, ingress controller, node DaemonSets | ❌ shared | ❌ shared | ✅ |
| Kubernetes and node OS upgrades | ❌ one version for all | Partly: the virtual control plane's version can differ, the nodes can't | ✅ |

## Options considered

### Option A: Keep three clusters per network (six in total)

- How it works: the current setup, rebuilt as it is.
- Pros: the strongest isolation. Upgrades go dev → test → prod. Experiments can't reach prod.
- Cons: six control planes, six sets of add-ons, six upgrades each time. Dev and test clusters sit mostly idle. Keeping two networks' worth of identical environments in line is most of the platform team's time.

### Option B: One cluster per network, environments as Capsule tenants, nothing else

- How it works: Capsule tenants replace the environment clusters, and nothing else changes.
- Pros: two clusters instead of six. Better use of the hardware. One place per network for GitOps, monitoring and backups.
- Cons: everything in the "❌" rows above. A new operator for dev is installed for prod too. A bad webhook from an experiment blocks prod deploys, which the lab reproduces. Every Kubernetes upgrade is a prod upgrade, with nowhere to rehearse it. Dev loses its role as the place to break things.

### Option C: One cluster per network with Capsule tenants, plus vclusters for experiments and a small sandbox cluster

- How it works: Option B for running workloads. Experiments that need their own CRDs, operators or webhooks run in a vcluster inside the dev tenant. Changes to anything vcluster can't isolate (CNI, CSI, ingress controller, node agents, Kubernetes and OS upgrades) are rehearsed first on a small sandbox cluster, built from the same code as the big ones.
- Pros: most of the saving of Option B. Experiments keep a place to break things. Every cluster-wide change has a rehearsal before it reaches the cluster that runs prod.
- Cons: three clusters, not two (the sandbox can be small and only needs to exist in one network). vcluster is another component to learn and upgrade. The rule "cluster-wide changes go through the sandbox first" only works if people follow it.

### Option D: Two clusters per network: prod, and a shared non-prod with dev and test as tenants

- How it works: prod stays alone. Dev and test share a cluster as Capsule tenants.
- Pros: prod keeps full isolation. Non-prod is where operators and upgrades are tried first.
- Cons: four clusters. Dev and test still share CRDs and webhooks, so an experiment can still break test. The saving over Option A is smaller.

## Decision

Proposed: **Option C.**

- One cluster per network, with Capsule tenants `dev`, `test` and `prod`.
- Prod runs on its own node pool. Dev and test can't schedule there. Each tenant has a namespace quota, a resource quota, default limits and a default-deny network policy that only allows traffic from the same tenant.
- Developers own the dev and test tenants and have read-only access to prod. Prod is changed by the deploy pipeline (ArgoCD), not by people.
- Experiments with CRDs, operators or webhooks run in a vcluster in a dev namespace, created on request and deleted when the experiment ends.
- One small sandbox cluster, built from the same infrastructure code as the big ones. Every change to something cluster-wide (CRDs and operators that will run for real, admission webhooks, CNI, CSI, ingress, Kubernetes version, node OS) goes to the sandbox first, then to the big clusters.
- Option D is the fallback if Option C's rules turn out not to hold in practice, for example if the sandbox drifts from the real clusters or gets skipped.

## Why

**Capsule is good at the part it does.** It replaces the per-environment isolation that separate clusters gave for everything namespaced: who can do what, how much they can use, where their pods run and who they can talk to. The lab checks each of these. That covers what dev, test and prod need to *run* side by side.

**What made dev valuable was its control plane, not its namespaces.** The experiments a dev cluster is used for are mostly cluster-scoped: an operator and its CRDs, a webhook, an ingress controller, an upgrade. Capsule doesn't isolate any of those, and nothing that works with namespaces can. Option B removes the place where those were tried. Writing that down is the main reason for this ADR.

**vcluster puts the control plane back, at a namespace's cost.** A vcluster is an API server and a syncer running as pods in a namespace. CRDs, operators and webhooks installed in it exist only in it, and the lab shows a broken webhook in one vcluster leaving the host and another vcluster unaffected. Because its pods are synced into a namespace of the dev tenant, Capsule still applies the dev quota, the nonprod node pool and the network policy to everything the experiment runs. So it's isolated from prod in both directions.

**vcluster doesn't cover the node layer.** The pods still run on the host's nodes, CNI, CSI and kernel. A new CNI version or a Kubernetes upgrade can't be rehearsed in a vcluster. That's why Option C keeps one small sandbox cluster. It's the one place where "testing an upgrade" doesn't mean "testing it on prod". One sandbox is enough if both networks run the same versions, which they should.

**Most of the saving survives.** The expensive part of six clusters is six of everything: control planes, add-on stacks, upgrades, backups, dashboards and certificates. Option C has two full clusters and one small, throwaway sandbox. The sandbox doesn't need the full monitoring and backup stack, because nothing on it matters if it's lost.

**Why not Option D straight away.** D keeps prod safest, but it costs a cluster per network and still leaves dev and test sharing CRDs and webhooks. With vclusters for experiments and a sandbox for cluster-wide changes, C handles the experiment risk without that cost. If the rules in C don't hold, D is the next step.

## Mitigations that come with this decision

These are part of the decision, not extras. Without them a shared cluster is Option B.

- **Prod node pool.** The prod tenant's node selector pins prod pods to prod nodes. Taint those nodes as well, so nothing outside a tenant (a new add-on, a debug pod) lands there by accident.
- **Quotas everywhere.** A resource quota per tenant and default limits per namespace, so a dev load test can't starve prod of scheduling capacity. Give prod a higher PriorityClass, so prod pods preempt dev and test ones if the cluster runs short.
- **Default-deny network policy per tenant.** Only traffic from the same tenant is allowed in. Shared services (ingress, monitoring) get explicit allow rules.
- **API server fairness.** Every tenant shares one API server. Set API Priority and Fairness levels so a runaway controller in dev can't slow down prod deploys.
- **HA for the shared admission path.** Capsule's own webhook sits in front of every namespace request. If it's down, nobody can create namespaces in any environment. Run it with more than one replica and a PodDisruptionBudget, and do the same for every fail-closed webhook (Kyverno, for example).
- **Cluster-scoped changes go through the sandbox first.** Make it a rule in code review for the platform repo: a PR that changes a CRD, webhook, operator, CNI, CSI, ingress controller or Kubernetes version names the sandbox run that tested it.
- **vcluster on request, deleted after.** Experiments are temporary. A vcluster is created in a `dev-exp-*` namespace and deleted when the experiment is over, so they don't become permanent shadow clusters.
- **Monitoring and alerts per tenant.** One Prometheus per cluster now holds every environment. Alerts and dashboards filter by the tenant label, so a dev alert doesn't page anyone at night.

## Consequences

- **Easier:** two clusters to run for real, instead of six. One GitOps and monitoring stack per network. Developers create their own dev and test namespaces within limits, without a ticket. Prod is protected by the node pool, RBAC and network policy, all checked in CI in the lab.
- **Harder or riskier:**
  - The cluster that runs prod is also the cluster where dev runs. Every cluster-wide change reaches prod on the same day it reaches dev, unless the sandbox catches it first.
  - Capsule's webhook and the shared API server are single points of failure for every environment.
  - A Kubernetes upgrade is a prod change every time. It needs a rehearsal on the sandbox and a maintenance window.
  - Tenant owners need to learn that some things (CRDs, webhooks, cluster roles) are no longer theirs to install, even in dev.
- **To maintain:** the Capsule tenants, the sandbox cluster and its parity with the real ones, the vcluster chart version, and the list of things that must go through the sandbox.
- **Revisit when:** an incident starts in dev or test and reaches prod. Also revisit if the sandbox drifts from the big clusters or is skipped for cluster-wide changes, or if regulations require prod to run on its own control plane, which healthcare work can. Any of these points to Option D.

## Outcome (fill in later)

To fill in after the new clusters are running: how many cluster-wide changes went through the sandbox first, how many vclusters were created for experiments, and whether anything in dev or test ever affected prod.
