# 4. Kinds of Platforms, and Which Fits Which Team

**The common shapes an internal platform takes, who each one suits, how each is built and run, and how to choose.**

[Back to the platform guide](README.md)

---

There is no best platform, only one that fits the organisation in front of you. A five-person startup and a hospital group both need "a platform", and they need very different ones. Choosing the wrong shape costs more than choosing the wrong tool, because the shape decides how many people it takes to run.

Three questions decide most of it:

1. **How many teams and services will use it?** This decides how much self-service and isolation you need.
2. **How much operational capacity is there?** This decides how much you can run yourself, versus buy.
3. **What are the constraints?** Regulation, data residency, on-prem hardware, air gaps and edge sites all narrow the options.

## The shapes

### 1. Managed PaaS, no Kubernetes of your own

Teams deploy to a platform someone else runs: Heroku-style services, Google Cloud Run, AWS App Runner or ECS on Fargate, Azure Container Apps, Fly.io, Render.

* **Fits:** startups and small product teams (one to five teams), simple web services and workers, teams with no one to run infrastructure.
* **Built from:** the cloud provider's service, Terraform, and CI.
* **Run by:** nobody full-time. A developer with infrastructure skills owns it part-time.
* **Strengths:** fastest path to production, tiny operational load.
* **Limits:** less control over networking, runtimes and cost at scale; stateful and unusual workloads are awkward; some lock-in.
* **Honest advice:** if this is enough, don't build a Kubernetes platform. Move when the limits actually hurt.

### 2. A managed cluster with a thin layer on top

One or a few managed clusters (EKS, AKS, GKE) with a small set of add-ons: GitOps, ingress, cert-manager, external-dns, ESO with the cloud secret manager, managed monitoring, and managed databases.

* **Fits:** scale-ups and small organisations (three to fifteen teams) that have outgrown a PaaS, and one or two platform engineers.
* **Built from:** Terraform for the cloud, ArgoCD or Flux for add-ons and apps, Helm templates for services. Lean on managed services for every stateful thing.
* **Run by:** a small platform team, often one to three people.
* **Strengths:** Kubernetes's flexibility without running a control plane, databases or observability backends yourself.
* **Limits:** soft isolation between teams if they share a cluster; cloud bills grow with managed services.
* **This is the default recommendation** for most organisations starting with Kubernetes.

### 3. Shared multi-tenant clusters (namespace-as-a-service)

A few large clusters per network or environment, with teams as tenants: groups of namespaces with quotas, RBAC, network policy and admission rules. Capsule, Rancher projects or HNC manage the tenants.

* **Fits:** organisations with many small teams and similar, trusted workloads; on-prem setups where clusters are expensive; internal tools teams.
* **Built from:** a tenancy tool, GitOps with per-team projects, strict admission policy, and self-service namespace creation. [ADR-0009](../architecture/decisions/0009-one-shared-cluster-per-network-with-capsule-tenants.md) and [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab) build this.
* **Run by:** a platform team that owns the clusters and the tenant model.
* **Strengths:** efficient use of hardware, one place to upgrade and patch, fast onboarding.
* **Limits:** shared control plane, shared CRDs and shared upgrade windows. One tenant's mistake can affect others. Teams that need cluster-admin or their own operators need vcluster or a separate cluster.

### 4. Cluster-per-environment or cluster-per-team (cluster-as-a-service)

Many clusters, created from a template, each owned by one environment, team or product. Cluster API, Rancher, Crossplane or Terraform creates them; GitOps fills them.

* **Fits:** larger organisations with strong isolation needs, teams with very different workloads, separate business units, or strict blast-radius requirements.
* **Built from:** cluster automation, a fleet GitOps setup (ArgoCD ApplicationSets or Flux), central identity, central observability. [ADR-0007](../architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md) and [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) build environments this way.
* **Run by:** a platform team with strong automation; without it, cluster sprawl.
* **Strengths:** hard isolation, independent upgrades, clear ownership and cost.
* **Limits:** every cluster has overhead; fleet upgrades and consistency become the main job.

### 5. Portal-led internal developer platform

Any of the shapes above, with a developer portal (Backstage, Port) and a platform API (Crossplane, Kratix) on top: a service catalog, software templates, scorecards, docs and self-service actions in one place.

* **Fits:** organisations with many teams (twenty and up) and hundreds of services, where the problem is "who owns this, where is it, how do I start a new one?"
* **Built from:** a portal, a catalog fed from repos, templates that create repos and platform resources, and plugins for the platform's tools.
* **Run by:** a platform team that includes product and frontend skills. Backstage in particular needs people to build and maintain it.
* **Strengths:** discovery, consistency and a front door for everything.
* **Limits:** a portal on top of a weak platform is just a nicer way to file tickets. Build the platform first.

### 6. Regulated and healthcare platforms

Any shape, built so that compliance evidence is a side effect of normal work. Typical for healthcare (IEC 62304, IEC 81001-5-1, HIPAA, GDPR, NHS DSPT), finance (PCI DSS, DORA) and the public sector.

* **Fits:** organisations that build medical device software, handle patient or financial data, or have to pass audits.
* **Built from:** everything in the security, secrets and backup layers done fully: signed images, admission policy, audit logs, short-lived credentials, encryption, tested restores, data residency, and a control mapping that links each requirement to the code that meets it ([IEC 81001-5-1 mapping](../security/iec-81001-5-1-control-mapping.md)). Often on-prem or in a specific region. Often with healthcare-specific services such as FHIR and terminology servers ([Snowstorm](https://github.com/charlmex/Snowstorm-Terminology-Server)).
* **Run by:** a platform team that works with security, quality and compliance, not around them.
* **Strengths:** audits become exports, not projects.
* **Limits:** slower to change. Every new tool brings evidence work. Avoid tools you can't justify.

### 7. On-prem, hybrid and edge

Clusters in data centres, factories, hospitals, ships or shops, sometimes with no or intermittent internet.

* **Fits:** data that must stay on site, low-latency processing near devices, existing hardware investment.
* **Built from:** RKE2, k3s, Talos or OpenShift; Rancher or a fleet tool for many sites; pull-based GitOps so each site fetches its config; local storage (Longhorn, Rook-Ceph); a private registry and mirrors for air-gapped sites.
* **Run by:** a platform team that also owns hardware lifecycle, or works closely with the team that does.
* **Strengths:** control and data locality.
* **Limits:** you own everything the cloud would otherwise do: storage, load balancers, upgrades, spare parts.

### 8. Data and ML platforms

A platform focused on batch jobs, pipelines, notebooks, GPUs and model serving.

* **Fits:** data science, analytics and ML teams.
* **Built from:** GPU node pools with the NVIDIA GPU Operator, a batch scheduler (Kueue, Volcano), workflow tools (Argo Workflows, Airflow, Kubeflow Pipelines), notebooks (JupyterHub), object storage, and model serving (KServe, vLLM, Ray).
* **Run by:** a platform team with ML engineering knowledge, often alongside the general platform.
* **Strengths:** shared, expensive GPUs used efficiently; reproducible pipelines.
* **Limits:** GPU scheduling, quota fairness and cost are hard problems in their own right.

## Choosing: a quick guide

| Situation | Start with | Grow into |
|---|---|---|
| Startup, 1 to 5 teams, cloud | Managed PaaS (1) | Managed cluster with a thin layer (2) when you need more control |
| Scale-up, 5 to 15 teams, cloud | Managed cluster with a thin layer (2) | Shared tenants (3) or cluster-per-environment (4) as teams grow |
| Many small trusted teams, on-prem | Shared multi-tenant clusters (3) | Add vcluster for teams that need more |
| Large org, separate business units | Cluster-per-team or per-environment (4) | A portal (5) for discovery and templates |
| Hundreds of services, ownership unclear | Fix the platform first, then a portal (5) | Scorecards and a platform API |
| Healthcare, finance, public sector | Shape 2, 3 or 4 built as a regulated platform (6) | Automated evidence export |
| Factories, hospitals, shops | On-prem and edge (7) | Fleet management from one place |
| Data and ML heavy | Your general platform plus a data and ML layer (8) | Shared GPU scheduling and model serving |

Two rules hold across all of them:

* **Choose the smallest shape that meets today's needs, and know what the next shape is.** Over-building is the more common failure than under-building.
* **Shapes combine.** A real organisation often has a managed cluster per environment (2 and 4), tenants inside each (3), regulated controls throughout (6), and later a portal (5) on top.

---

Next: [5. Building and running the platform as a product](05-building-and-running.md)
