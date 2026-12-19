# 1. The Layers

**What each layer of a Kubernetes platform is for, what "good" looks like, which tools do the job, and when an alternative is the better choice.**

[Back to the platform guide](README.md)

---

Every layer below follows the same shape:

* **Its job:** the one thing this layer owns.
* **Good looks like:** how you can tell the layer is done well, from the point of view of the teams who depend on it.
* **Options:** the common tools and when each is the right pick. No tool wins everywhere; the right one depends on the team, the cloud, and how much you want to run yourself.
* **What I chose:** the choice in my reference platform, and where to read the reasoning.

A rule that applies to all of them: **prefer the managed or boring option for any layer that isn't your differentiator.** A platform team's time is the scarcest resource it has. Spend it where teams feel it.

---

## 1. Infrastructure and provisioning

**Its job:** create the machines, networks, accounts and managed services the clusters run on, from code, the same way every time.

**Good looks like:** a new environment or region is a pull request, not a project. Nobody clicks in a cloud console to change production. State is remote, locked and backed up. Drift is detected, not discovered.

| Option | Pick it when |
|---|---|
| **Terraform** | The default. Huge provider ecosystem, most engineers have seen it, works for every cloud and for Kubernetes itself. Watch the licence (BSL since 2023) if you build a product on it. |
| **OpenTofu** | You want Terraform's language under an open-source licence, or features like state encryption. Nearly a drop-in replacement. |
| **Pulumi** | The team would rather write infrastructure in TypeScript, Python or Go, and wants real loops, functions and unit tests. |
| **Crossplane** | You want infrastructure requested through the Kubernetes API, so teams ask for a database the same way they ask for a Deployment, and GitOps reconciles both. Powerful for self-service, but it turns your management cluster into critical infrastructure. |
| **Cloud-native IaC** (CloudFormation, Bicep) | You are firmly in one cloud and want the vendor's support and day-one coverage of new services. |

**What I chose:** Terraform, learned and taught step by step in [terraform-aws-platform-lab](https://github.com/charlmex/terraform-aws-platform-lab): first a kind cluster and a multi-tenant platform on a laptop, then reusable modules with `terraform test`, then remote state with locking, `import` and `moved` blocks.

---

## 2. Cluster management and tenancy

**Its job:** decide how many clusters there are, what runs where, how they are created, upgraded and retired, and how teams share them safely.

**Good looks like:** clusters are cattle. Creating one is automated and upgrading one is routine, done several times a year without fear. Every team knows which cluster and which namespaces are theirs, and can't touch anyone else's.

This is the layer with the biggest architectural decision in the platform: **how teams are separated.** The options form a spectrum from cheap and soft to expensive and hard.

| Isolation model | What it gives | Costs |
|---|---|---|
| **Namespaces with RBAC and quotas** | Cheap, simple, one control plane to run | Teams share CRDs, cluster-scoped resources and the API server. A noisy neighbour is possible. |
| **Tenants** (Capsule, Rancher projects, HNC) | Groups of namespaces a team can create and manage on its own, with policies inherited from the tenant | Still a shared control plane. Can't give a team its own CRDs or cluster-admin. |
| **Virtual clusters** (vcluster) | A team gets its own API server and can install CRDs and operators, while pods still run on the shared nodes | Another control plane per team to upgrade and monitor. Good for experiments and CI. |
| **Cluster per team or per environment** | Hard isolation, separate blast radius, separate upgrade windows | Many clusters to run. Only sane with strong automation. |

| Tool | Pick it when |
|---|---|
| **Managed Kubernetes** (EKS, AKS, GKE) | Almost always, in the cloud. Running your own control plane is rarely a differentiator. |
| **Rancher** | You have many clusters (on-prem, cloud or both) and want one place for access, projects and a UI that non-experts can use. |
| **Cluster API** | You want clusters themselves to be declarative Kubernetes resources, created and upgraded by GitOps. |
| **Talos, k3s, RKE2, OpenShift** | On-prem or edge. Talos for immutable, API-only nodes; k3s for small and edge; RKE2 for hardened on-prem; OpenShift when an enterprise wants a supported, opinionated distribution with everything included. |
| **Karpenter or Cluster Autoscaler** | Node scaling. Karpenter on AWS (and now Azure) picks instance types per workload and is much faster; Cluster Autoscaler works everywhere. |

**What I chose:** two designs, on purpose, because they answer different situations. In [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap), environments are separate clusters deployed by one ApplicationSet ([ADR-0007](../architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md)), with Rancher projects for team access ([ADR-0008](../architecture/decisions/0008-rancher-for-cluster-access-next-to-argocd.md)). In [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab), one shared cluster per network uses Capsule tenants, with vcluster for what tenants can't isolate ([ADR-0009](../architecture/decisions/0009-one-shared-cluster-per-network-with-capsule-tenants.md)).

---

## 3. Delivery: build, package and deploy

**Its job:** turn a commit into a running, verified version of the service in each environment, and make the state of every cluster something you can read in Git.

**Good looks like:** a team merges to main and the change reaches dev in minutes without anyone running `kubectl`. Promotion to production is a reviewed change. Rolling back is a revert. Nobody needs cluster credentials to ship.

Delivery has three parts that are often confused:

* **CI** builds, tests, scans and signs the artifact (the container image and chart).
* **Packaging** describes how the artifact is deployed (Helm, Kustomize).
* **CD** makes the cluster match what Git says (GitOps controllers).

| Part | Options and when to pick them |
|---|---|
| **CI** | **GitHub Actions** or **GitLab CI** if your code lives there, which is almost always the right answer. **Tekton** or **Argo Workflows** when CI must run inside the cluster or is part of the product. **Jenkins** only where it already exists. |
| **Packaging** | **Helm** for anything shared or third-party, and for templates teams fill in with values. **Kustomize** for patching per environment without templates. Most platforms use both: Helm for the chart, Kustomize or values files per environment. |
| **GitOps CD** | **ArgoCD** for a UI that developers actually use, multi-tenancy through AppProjects, SSO and ApplicationSets. **Flux** for a lighter, CLI-first, composable controller set, popular where nobody needs a UI. |
| **Progressive delivery** | **Argo Rollouts** or **Flagger** for canary and blue-green with automatic rollback on bad metrics. Add it once teams have SLOs worth protecting, not before. |
| **Image updates and dependency bumps** | **Renovate** for charts, images and actions across every repo. ArgoCD Image Updater or Flux image automation if you want the cluster to follow new tags. |

**What I chose:** GitHub Actions for CI, Helm and Kustomize for packaging, and ArgoCD for CD. Platform add-ons use App-of-Apps ([ADR-0001](../architecture/decisions/0001-argocd-app-of-apps.md)), environments use one ApplicationSet ([ADR-0007](../architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md)), and teams ship through locked-down AppProjects ([self-service guide](../architecture/self-service-deployments-with-argocd.md)). Shared charts live in [helm-charts](https://github.com/charlmex/helm-charts). Renovate keeps the versions current. Every repo deploys the whole platform to a fresh kind cluster in CI ([why](../lessons-learned/deploy-the-whole-platform-in-ci.md)).

---

## 4. Identity and access

**Its job:** know who every person and workload is, and decide what each of them may do, in every tool, from one place.

**Good looks like:** one login for every platform tool. Joining a team is one group membership that grants access everywhere; leaving removes it everywhere. No shared admin passwords. No long-lived cloud keys in CI or in pods.

| Part | Options and when to pick them |
|---|---|
| **Identity provider for people** | **The company's IdP** (Entra ID, Okta, Google) if one exists: use it, don't compete with it. **Keycloak** when you need a broker in front of it, on-prem, multiple realms, or full control. **Dex** as a lightweight OIDC bridge for Kubernetes and a few tools. **Authentik** or **Zitadel** as lighter alternatives to Keycloak. |
| **Kubernetes access** | OIDC login to the API server (kubelogin), with RBAC bound to groups, never to individuals. **Rancher** or **Teleport** when you want audited, short-lived access through a proxy. |
| **Workload identity** | Cloud-native: **EKS Pod Identity / IRSA**, **AKS Workload Identity**, **GKE Workload Identity**, so pods get short-lived cloud credentials without keys. **SPIFFE/SPIRE** for workload identity across clusters and clouds. |
| **CI identity** | OIDC federation from GitHub Actions or GitLab to the cloud, so pipelines hold no static keys. |

**What I chose:** Keycloak with one realm and a client per tool ([ADR-0002](../architecture/decisions/0002-keycloak-realm-design.md)), with groups that map to ArgoCD projects and Rancher projects at the same time. The [SSO troubleshooting write-up](../troubleshooting/keycloak-sso-fails-outside-the-browser.md) covers what breaks when the same issuer has to work for browsers and for pods.

---

## 5. Networking and ingress

**Its job:** connect pods to each other and to the outside world, control which connections are allowed, and give every service a name and a certificate.

**Good looks like:** a team gets a working HTTPS URL by adding a few lines to their chart. Certificates renew themselves. Pods can only talk to what they need to (default deny). DNS follows the services.

| Part | Options and when to pick them |
|---|---|
| **CNI** | **Cilium** (eBPF, network policy at L3 to L7, observability with Hubble, can replace kube-proxy) is the modern default. **Calico** is mature, widely supported and strong on policy. The **cloud's own CNI** (AWS VPC CNI, Azure CNI) when pods must have VPC addresses. |
| **Ingress and gateways** | Use the **Gateway API** for new work: it is the successor to Ingress, with separate roles for platform and app teams. **Traefik**, **Envoy Gateway**, **Cilium**, **Istio** and **NGINX Gateway Fabric** implement it. Note that the community **ingress-nginx** controller was retired in March 2026 and gets no more releases or security fixes, so plan a move if you still run it. |
| **Certificates and DNS** | **cert-manager** with Let's Encrypt or an internal CA. **external-dns** to create DNS records from Services and routes. |
| **Service mesh** | Only when you need mTLS between every service, traffic shifting or per-request telemetry, and can staff it. **Istio ambient mode** removes the sidecars and most of the cost. **Linkerd** is the simpler option. **Cilium** covers a lot of mesh features without a mesh. |
| **Network policy** | Default-deny per namespace, with allow rules shipped in the team's chart. Enforce that every namespace has one with admission policy. |

**What I chose:** Traefik for ingress, with IngressRoutes per environment, and cert-manager for internal certificates in [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap). Tenant network policies are part of the tenant module in [terraform-aws-platform-lab](https://github.com/charlmex/terraform-aws-platform-lab). A move to Gateway API is the next step.

---

## 6. Security and policy

**Its job:** make the secure way the default way, stop unsafe things before they run, and find the problems that got through.

**Good looks like:** teams don't have to remember security rules, because the platform rejects a privileged pod or an unsigned image with a clear message. Vulnerabilities in running images are visible per team. Every control produces evidence an auditor can read.

Security works in depth, at three points in a workload's life:

| Point | Options and when to pick them |
|---|---|
| **Before it is built** (supply chain) | Scan images in CI (**Trivy**, **Grype**). Sign them (**cosign** / Sigstore, keyless with the CI's OIDC identity). Produce an SBOM (**Syft**, Trivy). Aim for **SLSA** provenance. |
| **When it is admitted** (admission policy) | **Kyverno** for policies written as Kubernetes YAML, mutation and image verification in one tool, easy for platform teams to read. **OPA Gatekeeper** if the organisation already writes Rego. **ValidatingAdmissionPolicy** (built into Kubernetes, CEL) for simple rules with no extra controller. **Pod Security Admission** at `restricted` as the baseline for every tenant namespace. |
| **While it runs** (runtime) | **Trivy Operator** to keep scanning what's running. **Falco** or **Tetragon** to detect suspicious behaviour (a shell in a container, an unexpected binary). Cloud tools (GuardDuty, Defender, Security Command Center) if you're in one cloud. |

**What I chose:** RBAC, Kyverno and Trivy Operator covering each other's gaps ([guide](../security/cluster-security-trivy-kyverno-rbac.md)), and keyless cosign signatures that Kyverno verifies at admission, so only images CI built from a reviewed branch can run ([ADR-0005](../architecture/decisions/0005-keyless-image-signature-verification.md)). For regulated work, the controls are mapped to IEC 81001-5-1 and ISO 27001 with an honest list of gaps ([mapping](../security/iec-81001-5-1-control-mapping.md)).

---

## 7. Secrets

**Its job:** store credentials safely, deliver them to the workloads that need them and only those, rotate them, and record who read what.

**Good looks like:** no secret in Git, not even encrypted. Teams reference a secret by name and the platform delivers it. Database passwords are short-lived and issued per workload. Every read is in an audit log.

| Option | Pick it when |
|---|---|
| **External Secrets Operator** (ESO) | The default delivery mechanism. One `ExternalSecret` resource works against any backend, so teams' manifests don't change when the backend does. |
| **Cloud secret managers** (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) | You are in one cloud. Managed, cheap, integrated with workload identity. |
| **HashiCorp Vault** | You need dynamic secrets, PKI and encryption as a service, and can run it or pay for HCP. BSL licensed since 2023. |
| **OpenBao** | You want Vault's features under an open-source licence (it's the Linux Foundation fork). |
| **SOPS or Sealed Secrets** | Small teams with no secret manager, as a stepping stone. Secrets live in Git encrypted, which makes rotation and audit harder. |
| **Secrets Store CSI Driver** | Secrets must be mounted as files and never become Kubernetes Secrets. |

**What I chose:** ESO with one store name in every environment ([ADR-0004](../architecture/decisions/0004-secrets-with-external-secrets-operator.md)), backed by OpenBao running HA on Raft, configured from Git, with per-consumer policies, an audit log and one-hour database credentials for tenants ([ADR-0010](../architecture/decisions/0010-openbao-as-the-secret-manager.md)).

---

## 8. Storage and data services

**Its job:** give workloads persistent volumes, object storage and databases with known performance, durability and ownership.

**Good looks like:** a team asks for a database and gets one, with backups, monitoring and upgrades handled. It's clear which data is precious and which is cache. Nobody runs a stateful service in a way the platform can't restore.

| Part | Options and when to pick them |
|---|---|
| **Block and file volumes** | The **cloud's CSI driver** (EBS, Azure Disk, Persistent Disk) in the cloud. **Rook-Ceph** for serious on-prem storage with a team to run it. **Longhorn** for simpler on-prem and edge. **OpenEBS** for local NVMe performance. |
| **Object storage** | The cloud's (**S3**, Blob, GCS) if you can. In-cluster, **SeaweedFS**, **Garage** or **Ceph RGW**. MinIO removed the admin console from its community edition in mid-2025 and put the open-source project into maintenance mode in December 2025, so check its status before you depend on it. |
| **Databases** | A **managed database** (RDS, Cloud SQL, Azure Database) is the right default for most teams. In-cluster, use an **operator**: **CloudNativePG** for PostgreSQL, the Percona or MariaDB operators, and **Strimzi** for Kafka. Never a hand-written StatefulSet for production data. |
| **Self-service** | Crossplane compositions or operator CRDs, so a database is a resource in the team's repo. |

**What I chose:** CloudNativePG for PostgreSQL and SeaweedFS for S3-compatible object storage in [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap), with tenant database credentials issued by OpenBao. Why SeaweedFS replaced MinIO is in [ADR-0006](../architecture/decisions/0006-backups-with-velero-and-a-restore-drill.md).

---

## 9. Observability

**Its job:** let anyone answer "is it working, and if not, why?" for their own service and for the platform, using metrics, logs, traces and alerts.

**Good looks like:** a new service gets dashboards and basic alerts without asking. Alerts are few and each one means a person should act. A team can go from an alert to the logs and traces of the failing request in a couple of clicks, scoped to their own namespaces.

| Signal | Options and when to pick them |
|---|---|
| **Metrics** | **Prometheus** (through kube-prometheus-stack) is the standard. For long-term, multi-cluster storage, **Thanos**, **Grafana Mimir** or **VictoriaMetrics** (the simplest to run at scale). |
| **Logs** | **Loki** for cheap, label-indexed logs that sit next to Prometheus in Grafana. **Elasticsearch / OpenSearch** when people need full-text search across everything. **VictoriaLogs** as a newer, efficient option. |
| **Traces** | **OpenTelemetry** to instrument and collect, and **Tempo** or **Jaeger** to store. |
| **Collection** | **Grafana Alloy** or the **OpenTelemetry Collector** as one agent for every signal. Promtail reached end of life on 2 March 2026. |
| **Dashboards and alerts** | **Grafana** and **Alertmanager**, with dashboards and alert rules shipped as code. |
| **Hosted** | **Grafana Cloud**, **Datadog**, **New Relic** or **Dynatrace** when the team is small and money is cheaper than people. Watch the per-host and per-GB pricing as you grow. |

**What I chose:** Prometheus, Grafana, Loki and Alloy delivered by ArgoCD in [k8s-observability-platform](https://github.com/charlmex/k8s-observability-platform), with dashboards and alert rules in Git. The reasoning is in [Promtail to Alloy](../observability/kubernetes-logging-loki-promtail-to-alloy.md), and the failure that taught me about liveness probes is in [Grafana "no available server"](../troubleshooting/grafana-no-available-server-liveness-kills.md).

---

## 10. Backup and disaster recovery

**Its job:** make sure that whatever happens (a deleted namespace, a corrupted database, a lost region), the platform and the teams' data can be brought back, within a time everyone agreed on.

**Good looks like:** every stateful service has a stated RPO and RTO. Restores are tested on a schedule, not on the day you need them. Rebuilding the platform's configuration is "point ArgoCD at the repo", because Git already holds it.

The key idea: **back up state, not manifests.** Git already has the manifests. What you can't recreate is data: volumes, databases, object storage, and the few cluster resources that aren't in Git.

| Option | Pick it when |
|---|---|
| **Velero** | The open-source standard for cluster resources and volume snapshots, to any S3-compatible store. |
| **Database-native backups** | Always, for databases: CloudNativePG's Barman backups to object storage, or the managed database's point-in-time recovery. A volume snapshot of a running database is not a reliable backup. |
| **Kasten K10, CloudCasa, Trilio** | Enterprises that want a supported product, a UI, policy-driven backups and compliance reports. |
| **Cloud backup services** (AWS Backup, Azure Backup) | You're in one cloud and want backups managed with the rest of the account. |

**What I chose:** Velero to SeaweedFS, with a restore drill that runs on every pull request, so a backup is only counted when it has been restored ([ADR-0006](../architecture/decisions/0006-backups-with-velero-and-a-restore-drill.md)). The [NoSuchBucket write-up](../troubleshooting/velero-backup-location-unavailable-nosuchbucket.md) shows why: backups that silently never happened.

---

## 11. Cost and capacity

**Its job:** make spend visible per team and per service, keep the cluster the right size, and stop waste from becoming normal.

**Good looks like:** each team can see what its namespaces cost. Requests are close to real usage. Idle environments sleep. Capacity planning uses data, not guesses.

| Option | Pick it when |
|---|---|
| **OpenCost** | Open-source cost allocation per namespace, label and team, in the CNCF. The default starting point. |
| **Kubecost** | You want OpenCost's model with more features and support (IBM owns it since 2024). |
| **Cloud cost tools** | Cost Explorer, Azure Cost Management and tags, for everything outside the cluster. |
| **Right-sizing** | **VPA** in recommendation mode, Goldilocks or KRR to suggest requests; **Karpenter** to consolidate nodes. |
| **Quotas** | `ResourceQuota` and `LimitRange` per tenant, so one team can't eat the cluster. |

**What I chose:** quotas and default limits per tenant (in Rancher projects and in the Terraform tenant module). OpenCost is the next addition.

---

## 12. Developer interface

**Its job:** be the front door. Everything above is useless if teams can't find it, understand it and use it without a platform engineer next to them.

**Good looks like:** a new engineer ships a "hello world" to dev on their first day by following one page. They can see their services, deployments, logs and costs in one place. The common path takes minutes; the uncommon path is possible and documented.

| Option | Pick it when |
|---|---|
| **Git repos, templates and docs** | Always. The cheapest and most honest interface: a template repo, a chart, a README, and GitOps. Many good platforms never go further. |
| **Tool UIs with SSO** (ArgoCD, Grafana, Rancher) | Teams need to see state and act on it without `kubectl`. |
| **A CLI** | Engineers who live in the terminal, for scaffolding and common tasks. |
| **Backstage** | You have many teams and many services, and the problem is discovery and ownership: a catalog, templates, docs and plugins in one place. Powerful, but it is a product to build and staff, not a box to install. |
| **Port, Cortex, Roadie** | You want the portal without running Backstage yourself. |
| **Kratix, Crossplane, Score** | You want the platform's API (what a team can ask for) defined separately from the portal, so the same request works from Git, a CLI or a UI. |

**What I chose:** Git, templates and tool UIs behind one Keycloak login, with a [namespace-first flow](../architecture/namespace-first-self-service.md) where teams create namespaces in Rancher and deploy through ArgoCD. That is the right size for the platforms I build; [chapter 4](04-platform-types.md) covers when a portal is worth it.

---

Next: [2. How the layers knit together](02-how-the-layers-fit-together.md)
