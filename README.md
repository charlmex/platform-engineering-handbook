# Platform Engineering Handbook 🚀

A living collection of architecture decisions, engineering lessons, troubleshooting guides, and practical patterns from building and operating secure cloud-native platforms.

This repository documents the **reasoning behind platform engineering decisions** — not just the commands or tools used.

The goal is to capture real-world experiences around Kubernetes, GitOps, cloud infrastructure, observability, security, automation, and healthcare platforms in a way that can be reused by engineers building reliable production systems.

---

# The projects behind it

Most of the ADRs and write-ups here come from building these repositories. The handbook explains the *why*; the repos show the *how*. Each of them is deployed to a fresh kind cluster in CI on every change.

| Project | What it is | CI |
|---|---|---|
| [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) | A full GitOps platform on kind: ArgoCD, Keycloak SSO, Kyverno and signed images, External Secrets with OpenBao (HA Raft, auto-unseal, dynamic database credentials, audit log), Prometheus/Loki, Velero, CloudNativePG and an example tenant, across dev, staging and prod | [![validate](https://github.com/charlmex/k8s-platform-bootstrap/actions/workflows/validate.yaml/badge.svg)](https://github.com/charlmex/k8s-platform-bootstrap/actions/workflows/validate.yaml) |
| [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) | Multi-team self-service deployments: Keycloak groups mapped to locked-down ArgoCD projects | [![validate](https://github.com/charlmex/argocd-self-service-platform/actions/workflows/validate.yaml/badge.svg)](https://github.com/charlmex/argocd-self-service-platform/actions/workflows/validate.yaml) |
| [k8s-observability-platform](https://github.com/charlmex/k8s-observability-platform) | Metrics, logs, alerts and dashboards (Prometheus, Grafana, Loki, Alloy) delivered by ArgoCD | [![validate](https://github.com/charlmex/k8s-observability-platform/actions/workflows/validate.yaml/badge.svg)](https://github.com/charlmex/k8s-observability-platform/actions/workflows/validate.yaml) |
| [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab) | A step-by-step tutorial: Capsule tenants on one shared kind cluster, team members deploying apps and Helm charts into their own namespaces, and vcluster for what tenants can't isolate. CI runs every command as written | [![tutorial](https://github.com/charlmex/k8s-multi-tenancy-lab/actions/workflows/tutorial.yaml/badge.svg)](https://github.com/charlmex/k8s-multi-tenancy-lab/actions/workflows/tutorial.yaml) |
| [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server) | A SNOMED CT / FHIR terminology server for healthcare platforms, hardened and behind Keycloak login | [![validate](https://github.com/charlmex/Snowstorm-Terminology-Server/actions/workflows/validate.yaml/badge.svg)](https://github.com/charlmex/Snowstorm-Terminology-Server/actions/workflows/validate.yaml) |

```mermaid
flowchart TB
  hb["Platform Engineering Handbook<br/>the reasoning"]
  boot["k8s-platform-bootstrap<br/>ADR-0001 to 0008, ADR-0010, ADR-0012, ADR-0013, troubleshooting, CI lesson"]
  self["argocd-self-service-platform<br/>self-service guide, ADR-0002, ADR-0003"]
  obs["k8s-observability-platform<br/>Loki and Alloy guide"]
  snow["Snowstorm-Terminology-Server<br/>healthcare platforms"]
  lab["k8s-multi-tenancy-lab<br/>ADR-0009"]
  hb --- boot
  hb --- self
  hb --- obs
  hb --- snow
  hb --- lab
```

---

# Start Here

## The platform guide

The big picture the rest of the handbook fits into: what a Kubernetes platform is made of, how the parts fit together, who it serves, and how to build and run one.

| Chapter | What it covers |
|---|---|
| [The Kubernetes platform, layer by layer](docs/platform/README.md) | Overview, the whole platform in one diagram, and where each layer is built in my repos |
| [1. The layers](docs/platform/01-the-layers.md) | Twelve layers from infrastructure to the developer interface: each one's job, what good looks like, tools and alternatives, and when to pick each |
| [2. How the layers knit together](docs/platform/02-how-the-layers-fit-together.md) | One identity, Git as the source of truth, policy at admission and observability everywhere, and one service's journey through every layer |
| [3. Who uses the platform](docs/platform/03-users-and-enablement.md) | The platform's customers, the interfaces they use, and golden paths, docs, onboarding, support and metrics that make teams independent |
| [4. Kinds of platforms](docs/platform/04-platform-types.md) | From managed PaaS to multi-tenant clusters, cluster-per-team, portals, regulated, edge and ML platforms, and which fits which team |
| [5. Building and running it as a product](docs/platform/05-building-and-running.md) | The thinnest viable platform and the order to build it in, team shape, ownership, upgrades, SLOs, cost and deprecations |

## Architecture decisions

| ADR | Decision |
|---|---|
| [0001: ArgoCD App-of-Apps](docs/architecture/decisions/0001-argocd-app-of-apps.md) | Why cluster add-ons are managed with App-of-Apps instead of CI Helm installs or ApplicationSets |
| [0002: Keycloak realm design](docs/architecture/decisions/0002-keycloak-realm-design.md) | One realm with a client per tool, compared with a realm per tool federated to LDAP |
| [0003: Tenant isolation with AppProjects](docs/architecture/decisions/0003-tenant-isolation-with-argocd-appprojects.md) | Why each tenant is split into a platform-owned and a team-owned ArgoCD project, and what that blocks |
| [0004: Secrets with External Secrets Operator](docs/architecture/decisions/0004-secrets-with-external-secrets-operator.md) | Why no secret enters Git, not even encrypted: ESO over SOPS and Sealed Secrets, with one store name in every environment |
| [0005: Keyless image signature verification](docs/architecture/decisions/0005-keyless-image-signature-verification.md) | Admitting our own images only if CI signed them from a reviewed branch, with no signing key to protect |
| [0006: Backups with Velero and a restore drill](docs/architecture/decisions/0006-backups-with-velero-and-a-restore-drill.md) | Backing up state, not manifests, why SeaweedFS replaced MinIO, and proving restores on every PR |
| [0007: Environments as clusters, one ApplicationSet](docs/architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md) | Why environments are clusters, not namespaces, and how one definition deploys dev, staging and prod |
| [0008: Rancher for cluster access, next to ArgoCD](docs/architecture/decisions/0008-rancher-for-cluster-access-next-to-argocd.md) | Why teams create their namespaces in Rancher Projects while ArgoCD stays the only deploy path, and what Rancher costs on kind |
| [0009: One shared cluster per network, with Capsule tenants](docs/architecture/decisions/0009-one-shared-cluster-per-network-with-capsule-tenants.md) | Dev, test and prod as Capsule tenants instead of clusters: what a tenant isolates, what it can't, and why experiments need vcluster and a sandbox cluster (proposed) |
| [0010: OpenBao as the secret manager](docs/architecture/decisions/0010-openbao-as-the-secret-manager.md) | Why OpenBao over Vault and a Kubernetes namespace: a secret manager that configures itself from git, per-consumer policies, an audit log and one-hour database logins for tenants |
| [0011: AI assistant guard rails](docs/architecture/decisions/0011-ai-assistant-guardrails.md) | An LLM assistant with MCP tools for Kubernetes, Grafana and Outline: read-only identities, changes only through git, every tool call in Loki, and the model chosen by what data may leave the network |
| [0012: Production readiness of the bootstrap platform](docs/architecture/decisions/0012-production-readiness-of-the-bootstrap-platform.md) | What is already production-grade, what isn't (Keycloak start-dev, OpenBao's key in a Secret, TLS, DNS, storage, HA, restores, upgrades, kind-only assumptions), and closing the gaps with a prod overlay (proposed) |
| [0013: Adoption model, platform repo and app repos](docs/architecture/decisions/0013-adoption-model-platform-repo-and-app-repos.md) | How an organisation adopts the platform: its own platform repo, the start-up script as day 0 only, tools as toggled components, upstream tagged releases, and app teams in their own repos behind an onboarding request (proposed) |

## Design guides

| Guide | What it covers |
|---|---|
| [Self-service deployments with ArgoCD](docs/architecture/self-service-deployments-with-argocd.md) | Letting teams own their releases safely: Keycloak groups, ArgoCD RBAC and AppProject boundaries, with a checklist |
| [Namespace-first self-service with Rancher and ArgoCD](docs/architecture/namespace-first-self-service.md) | Teams create their own namespaces in Rancher projects, ArgoCD never does, and an admission policy ties the two together: why admins shouldn't create namespaces either |
| [Layered cluster security: RBAC, Kyverno and Trivy](docs/security/cluster-security-trivy-kyverno-rbac.md) | How access control, admission policies and continuous vulnerability scanning cover each other's gaps, with rollout lessons and a checklist |
| [Mapping platform controls to IEC 81001-5-1](docs/security/iec-81001-5-1-control-mapping.md) | Which health software security lifecycle activities (and ISO 27001 controls) the platform repos already produce evidence for, and an honest, ranked list of the gaps |
| [Kubernetes logging with Loki: from Promtail to Alloy](docs/observability/kubernetes-logging-loki-promtail-to-alloy.md) | Promtail's end of life, why Alloy replaces it, how to migrate, and choosing between a DaemonSet and an unprivileged Deployment |
| [Ask an LLM about SNOMED CT](https://github.com/charlmex/Snowstorm-Terminology-Server/blob/main/docs/llm-local-lab.md) | A local lab where a chat model answers terminology questions by calling Snowstorm through an MCP server and Open WebUI, and why the tool definitions alone ruled out free LLM tiers |
| [Grafana and LLMs](docs/observability/grafana-and-llms.md) | Grafana's three LLM integrations (LLM app plugin, Assistant, MCP server), setup steps, and how to use them without leaking data |
| [Staying current](docs/staying-current.md) | Where I follow the cloud-native ecosystem (CNCF projects and TAGs, KubeCon, Kubernetes releases) and how that turns into platform work |

## Troubleshooting and lessons learned

| Write-up | What happened |
|---|---|
| [Common platform engineering problems](docs/troubleshooting/README.md) | Twelve problems that come up on most Kubernetes and GitOps platforms, with symptom, cause, fix, and reasoning |
| [ArgoCD Job "field is immutable"](docs/troubleshooting/argocd-job-field-is-immutable.md) | Why a Job managed by ArgoCD should be a Sync hook, and why a hook on its own never runs |
| [Grafana "no available server"](docs/troubleshooting/grafana-no-available-server-liveness-kills.md) | Exit code 137 that wasn't OOMKilled: liveness probes restarting a starved Grafana |
| [Velero location "Unavailable": NoSuchBucket](docs/troubleshooting/velero-backup-location-unavailable-nosuchbucket.md) | A Helm hook that ArgoCD only runs after a successful sync, and backups that silently never happened |
| [Keycloak SSO fails outside the browser](docs/troubleshooting/keycloak-sso-fails-outside-the-browser.md) | One OIDC issuer for browsers and pods, an unknown scope, and Secure cookies over HTTP on `*.localhost` |
| [Lesson: deploy the whole platform in CI](docs/lessons-learned/deploy-the-whole-platform-in-ci.md) | The bugs that passed every static check and were only found by deploying the platform end to end |

## Templates

[ADR template](templates/adr-template.md) and [troubleshooting template](templates/troubleshooting-template.md): the formats I use to record decisions and write up incidents.

---

# Why this repository exists

Modern platform engineering is not only about deploying Kubernetes clusters or installing tools.

The challenging parts are:

* Designing systems that scale.
* Choosing the right tools for the right problems.
* Understanding trade-offs.
* Building secure and observable platforms.
* Reducing operational complexity.
* Learning from failures.

This handbook captures the **problems, investigations, decisions, and solutions** behind platform engineering work.

It has four kinds of content:

* **The platform guide:** the whole platform, layer by layer, and the people and teams it serves.
* **Design guides and principles:** platform patterns that other teams can reuse, such as self-service deployments and tenant isolation.
* **Architecture decisions (ADRs):** what I chose, what I rejected, and why.
* **Troubleshooting and lessons learned:** real problems from my own projects and from work, with how they were investigated and solved.

---

# Topics Covered

The topics this handbook is growing into. Content so far is listed in [Start Here](#start-here); the other directories are placeholders for what comes next.

## GitOps

Practical notes on managing infrastructure and applications through declarative workflows.

Topics include:

* Why GitOps?
* ArgoCD architecture and patterns
* Application management strategies
* App-of-Apps pattern
* Secrets management in GitOps environments
* Continuous delivery workflows

Directory:

```
docs/gitops/
```

---

## Kubernetes

Design patterns and operational knowledge for running Kubernetes platforms.

Topics include:

* Workload reliability
* Scheduling decisions
* Resource management
* Pod lifecycle behaviour
* Cluster operations
* Production troubleshooting

Directory:

```
docs/kubernetes/
```

---

## Observability

Building systems that are measurable, debuggable, and operationally reliable.

Topics include:

* Prometheus architecture
* Metrics cardinality
* Loki logging strategies
* Alert design
* Reducing monitoring noise
* Designing useful dashboards

Directory:

```
docs/observability/
```

---

## Security

Security practices for cloud-native platforms.

Topics include:

* Policy as Code
* Kubernetes security controls
* Image scanning
* Runtime security
* Supply chain security
* Medical device and health software security (IEC 81001-5-1)
* Secure platform design

Directory:

```
docs/security/
```

---

## Architecture

Design decisions and patterns used when designing platforms.

Topics include:

* Platform architecture
* Multi-tenancy
* Environment separation
* Healthcare platform design
* Infrastructure evolution

Directory:

```
docs/architecture/
```

---

## Troubleshooting

Real-world investigation notes and solutions.

Topics include:

* Kubernetes failures
* GitOps synchronization problems
* Networking issues
* Monitoring incidents
* Production debugging approaches

Directory:

```
docs/troubleshooting/
```

---

## Lessons Learned

Engineering experiences, mistakes, improvements, and reflections.

Topics include:

* Production incidents
* Platform migrations
* Technology decisions
* Operational improvements

Directory:

```
docs/lessons-learned/
```

---

## Platform Engineering Philosophy

A good platform should:

- ✅ Enable developers to move faster
- ✅ Reduce operational complexity
- ✅ Provide secure defaults
- ✅ Be observable by design
- ✅ Automate repetitive tasks
- ✅ Treat infrastructure as software
- ✅ Make the right thing the easiest thing to do

---

# Technologies Covered

This handbook includes experience and patterns around:

* Kubernetes
* Helm
* ArgoCD
* GitOps
* Terraform
* AWS
* Docker
* CI/CD
* Prometheus
* Grafana
* Loki
* Vault
* Kyverno
* External Secrets Operator
* Sigstore / cosign
* Velero
* Keycloak
* Falco
* FHIR / HL7 healthcare platforms

---

# Repository Structure

```
platform-engineering-handbook/
├── README.md
├── templates/
│   ├── adr-template.md
│   └── troubleshooting-template.md
└── docs/
    ├── platform/             # the platform guide, layer by layer
    ├── architecture/
    │   └── decisions/        # numbered ADRs
    ├── gitops/
    ├── kubernetes/
    ├── observability/
    ├── security/
    ├── troubleshooting/      # common problems guide + incident write-ups
    └── lessons-learned/
```

---

# Continuous Improvement

This repository is continuously evolving as new challenges, technologies, and lessons are encountered.

The goal is not to document every command.

The goal is to document **engineering decisions, trade-offs, and solutions** that help build better platforms.

---

# Author

**Charlmex**

Platform Engineer focused on:

* Kubernetes platforms
* GitOps
* Cloud-native infrastructure
* Healthcare technology
* Secure automation

---

⭐ If you find these notes useful, feel free to explore the projects and discussions connected to this handbook.
