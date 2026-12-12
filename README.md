# Platform Engineering Handbook 🚀

A living collection of architecture decisions, engineering lessons, troubleshooting guides, and practical patterns from building and operating secure cloud-native platforms.

This repository documents the **reasoning behind platform engineering decisions** — not just the commands or tools used.

The goal is to capture real-world experiences around Kubernetes, GitOps, cloud infrastructure, observability, security, automation, and healthcare platforms in a way that can be reused by engineers building reliable production systems.

---

# Start Here

| Document | What it covers |
|---|---|
| [Self-service deployments with ArgoCD](docs/architecture/self-service-deployments-with-argocd.md) | A design guide for letting teams own their releases safely: Keycloak groups, ArgoCD RBAC and AppProject boundaries, with a checklist |
| [Layered cluster security: RBAC, Kyverno and Trivy](docs/security/cluster-security-trivy-kyverno-rbac.md) | How access control, admission policies and continuous vulnerability scanning cover each other's gaps, with rollout lessons and a checklist |
| [Kubernetes logging with Loki: from Promtail to Alloy](docs/observability/kubernetes-logging-loki-promtail-to-alloy.md) | Promtail's end of life, why Alloy replaces it, how to migrate, and choosing between a DaemonSet and an unprivileged Deployment |
| [Staying current](docs/staying-current.md) | Where I follow the cloud-native ecosystem (CNCF projects and TAGs, KubeCon, Kubernetes releases) and how that turns into platform work |
| [Grafana and LLMs](docs/observability/grafana-and-llms.md) | Grafana's three LLM integrations (LLM app plugin, Assistant, MCP server), setup steps, and how to use them without leaking data |
| [Common platform engineering problems](docs/troubleshooting/README.md) | Twelve problems that come up on most Kubernetes and GitOps platforms, with symptom, cause, fix, and reasoning |
| [ADR-0001: ArgoCD App-of-Apps](docs/architecture/decisions/0001-argocd-app-of-apps.md) | Why cluster add-ons are managed with App-of-Apps instead of CI Helm installs or ApplicationSets |
| [ADR-0002: Keycloak realm design](docs/architecture/decisions/0002-keycloak-realm-design.md) | One realm with a client per tool, compared with a realm per tool federated to LDAP |
| [ADR-0003: Tenant isolation with AppProjects](docs/architecture/decisions/0003-tenant-isolation-with-argocd-appprojects.md) | Why each tenant is split into a platform-owned and a team-owned ArgoCD project, and what that blocks |
| [ArgoCD Job "field is immutable"](docs/troubleshooting/argocd-job-field-is-immutable.md) | Why a Job managed by ArgoCD should be a Sync hook, and why a hook on its own never runs |
| [Grafana "no available server"](docs/troubleshooting/grafana-no-available-server-liveness-kills.md) | Exit code 137 that wasn't OOMKilled: liveness probes restarting a starved Grafana |
| [ADR-0004: Secrets with External Secrets Operator](docs/architecture/decisions/0004-secrets-with-external-secrets-operator.md) | Why no secret enters Git, not even encrypted: ESO over SOPS and Sealed Secrets, with one store name in every environment |
| [ADR-0005: Keyless image signature verification](docs/architecture/decisions/0005-keyless-image-signature-verification.md) | Admitting our own images only if CI signed them from a reviewed branch, with no signing key to protect |
| [ADR-0006: Backups with Velero and a restore drill](docs/architecture/decisions/0006-backups-with-velero-and-a-restore-drill.md) | Backing up state, not manifests, why SeaweedFS replaced MinIO, and proving restores on every PR |
| [ADR-0007: Environments as clusters, one ApplicationSet](docs/architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md) | Why environments are clusters, not namespaces, and how one definition deploys dev, staging and prod |
| [Velero location "Unavailable": NoSuchBucket](docs/troubleshooting/velero-backup-location-unavailable-nosuchbucket.md) | A Helm hook that ArgoCD only runs after a successful sync, and backups that silently never happened |
| [Keycloak SSO fails outside the browser](docs/troubleshooting/keycloak-sso-fails-outside-the-browser.md) | One OIDC issuer for browsers and pods, an unknown scope, and Secure cookies over HTTP on `*.localhost` |
| [Lesson: deploy the whole platform in CI](docs/lessons-learned/deploy-the-whole-platform-in-ci.md) | The bugs that passed every static check and were only found by deploying the platform end to end |
| [ADR template](templates/adr-template.md) | The format I use to record architecture decisions |
| [Troubleshooting template](templates/troubleshooting-template.md) | The format I use to write up incidents and investigations |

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

It has three kinds of content:

* **Design guides and principles:** platform patterns that other teams can reuse, such as self-service deployments and tenant isolation.
* **Architecture decisions (ADRs):** what I chose, what I rejected, and why.
* **Troubleshooting and lessons learned:** real problems from my own projects and from work, with how they were investigated and solved.

---

# Topics Covered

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

# Related Projects

This handbook supports and documents concepts used across my platform engineering projects:

## Kubernetes Platform Bootstrap

A GitOps-based Kubernetes platform foundation including:

* ArgoCD
* Helm
* Observability
* Security tooling
* Secrets management
* Storage solutions

---

## Kubernetes Observability Platform

A monitoring and logging platform using:

* Prometheus
* Grafana
* Loki
* Helm
* GitOps workflows

---

## Healthcare Platform Engineering

Exploring cloud-native healthcare systems involving:

* FHIR interoperability
* Terminology services
* Kubernetes-native healthcare workloads
* Secure data platforms

---

# Repository Structure

```
platform-engineering-handbook/
├── README.md
├── templates/
│   ├── adr-template.md
│   └── troubleshooting-template.md
└── docs/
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
