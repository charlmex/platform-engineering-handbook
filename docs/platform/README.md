# The Kubernetes Platform, Layer by Layer

**A guide to what an internal Kubernetes platform is made of, how the parts fit together, who it is for, and how to build and run one that teams can use on their own.**

The rest of this handbook goes deep on single decisions: why ArgoCD App-of-Apps, why OpenBao, why Capsule tenants. This section steps back and looks at the whole platform. It is the map those decisions sit on.

---

## Why think in layers

A Kubernetes cluster is not a platform. A cluster runs containers. A platform is everything a team needs to get a service from an idea to production and keep it there without filing a ticket: identity, delivery, networking, secrets, storage, monitoring, backups, guardrails, and a way in that makes sense to people who are not Kubernetes experts.

Splitting that into layers does three useful things:

* **It makes gaps visible.** A platform with great CI and no tested restore has a hole you can point at.
* **It makes tool choices swappable.** Each layer has a job and a contract with the layers around it. If the contract stays the same, Loki can replace Elasticsearch, or OpenBao can replace Vault, without the teams on top noticing.
* **It separates the technology from the people.** The layers are the easy half. The hard half is the people who use them, and the second half of this guide is about them.

## Chapters

| Chapter | What it covers |
|---|---|
| [1. The layers](01-the-layers.md) | Each layer of the platform: what it is for, what good looks like, the main tools and their alternatives, when to pick each, and what I chose |
| [2. How the layers knit together](02-how-the-layers-fit-together.md) | The four threads that turn a pile of tools into one platform, and one service's journey from a new repo to production across every layer |
| [3. Who uses the platform, and how to make them independent](03-users-and-enablement.md) | The people the platform serves, what each of them needs, the interfaces they use, and golden paths, docs, onboarding, support and metrics |
| [4. Kinds of platforms, and which fits which team](04-platform-types.md) | Shared clusters with tenants, cluster-per-team, managed cloud, PaaS-style, portal-led, regulated, edge and data/ML platforms, and how to choose |
| [5. Building and running the platform as a product](05-building-and-running.md) | The thinnest viable platform and the order to build it in, team shape, upgrades, SLOs, cost, and changing things without breaking teams |

## The whole picture in one diagram

```mermaid
flowchart TB
  subgraph people["People"]
    dev["App teams"]
    data["Data and ML teams"]
    sec["Security and compliance"]
    ops["Platform team and SRE"]
  end

  subgraph iface["Developer interface"]
    git["Git repos and templates"]
    portal["Portal, CLI and UIs"]
    docs["Docs and golden paths"]
  end

  subgraph cross["Cross-cutting layers"]
    idp["Identity and access"]
    pol["Security and policy"]
    obs["Observability"]
    cost["Cost and capacity"]
  end

  subgraph core["Core layers"]
    cd["Delivery: CI and GitOps"]
    net["Networking and ingress"]
    secr["Secrets"]
    stor["Storage and data services"]
    bak["Backup and DR"]
    mgmt["Cluster management and tenancy"]
  end

  infra["Infrastructure: cloud, on-prem or edge"]

  people --> iface --> core
  cross -.-> core
  core --> infra
```

## Where each layer is built in my repos

| Layer | Reference implementation |
|---|---|
| Infrastructure as code | [terraform-aws-platform-lab](https://github.com/charlmex/terraform-aws-platform-lab) |
| Cluster management and tenancy | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (Rancher, environments as clusters), [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab) (Capsule, vcluster) |
| Delivery | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (App-of-Apps, one ApplicationSet), [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) (team self-service), [helm-charts](https://github.com/charlmex/helm-charts) (packaging) |
| Identity and access | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) and [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) (Keycloak, one realm) |
| Security and policy | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (Kyverno, cosign, Trivy Operator) |
| Secrets | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (External Secrets Operator and OpenBao) |
| Storage and data | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (CloudNativePG, SeaweedFS) |
| Observability | [k8s-observability-platform](https://github.com/charlmex/k8s-observability-platform) (Prometheus, Grafana, Loki, Alloy) |
| Backup and DR | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (Velero and a restore drill in CI) |
| A real workload on top | [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server) (healthcare terminology server) |
