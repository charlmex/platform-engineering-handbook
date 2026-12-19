# 3. Who Uses the Platform, and How to Make Them Independent

**The people a platform serves, what each needs from it, how they reach it, and what it takes for them to use it well without the platform team in the loop.**

[Back to the platform guide](README.md)

---

## The platform's customers

A platform has more customers than "developers", and they want different things. Designing for only one of them is the most common way platforms fail: built for SRE taste, and unusable for the app teams who were supposed to adopt it.

| Who | What they want from the platform | How they mostly use it | What they shouldn't have to know |
|---|---|---|---|
| **Application developers** | Ship features quickly and safely, see whether their service is healthy, fix it when it isn't | Git and pull requests, a template, ArgoCD and Grafana UIs, the docs | Kubernetes internals, how ingress, certificates, secrets or backups work |
| **Data and ML engineers** | Run jobs, notebooks and pipelines, get GPUs and large storage, schedule work, serve models | Workflow tools (Airflow, Argo Workflows, Kubeflow), notebooks, object storage | Node pools, drivers, how GPUs are shared |
| **SRE and operations** | Reliability, incident response, capacity, knowing what changed when something broke | Grafana, Alertmanager, ArgoCD history, `kubectl`, runbooks | How each team's app works inside |
| **Security and compliance** | Proof that controls exist and work, vulnerability status, access reviews, audit logs | Policy reports, scan results, audit logs, evidence exports | How to deploy anything |
| **Auditors and regulators** (healthcare, finance) | Evidence mapped to a standard, change history, who approved what | Exported reports, Git history, the control mapping | The tools themselves |
| **Team leads and engineering managers** | Delivery speed, cost, risk, and whether the platform is worth it | Dashboards, cost reports, DORA metrics | Anything technical in depth |
| **The platform team** | A platform that's easy to change, upgrade and support, with few tickets | Everything, from the cluster up | |

Two of these deserve a special mention.

**Developers are the primary customer.** If the people shipping software don't choose to use the platform, everything else is moot. Their experience is the product.

**Security and compliance are a customer, not a gate.** If the platform produces their evidence automatically (policy reports, signed images, audit logs, Git history), they stop needing to slow teams down to collect it. In healthcare that's the difference between a platform that helps certification and one that gets in its way ([IEC 81001-5-1 mapping](../security/iec-81001-5-1-control-mapping.md)).

## How people reach the platform: interfaces

Pick interfaces for the people, not for the tools.

| Interface | Good for | Watch out for |
|---|---|---|
| **Git (pull requests)** | Every change that should be reviewed and repeatable: deploys, config, tenants, alerts | Too much YAML. Keep what teams write small and templated. |
| **Tool UIs** (ArgoCD, Grafana, Rancher) | Seeing state, debugging, actions that don't belong in Git (sync, restart, log search) | A UI that allows changes Git doesn't know about. Make Git win. |
| **A portal** (Backstage, Port) | Discovery and ownership across many services, starting new services from templates, one place to look | Building a portal before you have something worth putting in it |
| **A CLI** | Scaffolding, local development, power users | Becoming the only way to do something |
| **`kubectl`** | Platform team and SRE, read access for app teams for debugging | Write access as the normal way to deploy |
| **Chat** (Slack, Teams) | Alerts, deploy notifications, support | Support that lives only in DMs and never becomes docs |

A good rule: **every action has one supported path**, and the platform makes that path the easiest one. Other paths can exist for the platform team, but teams shouldn't have to choose.

## Making teams independent

Independence is the goal. A team is independent when it can do the common things (start a service, deploy it, see it, fix it, give someone access, get a secret, get a database) without asking anyone. Six things get you there.

### 1. Golden paths

A golden path is the supported, opinionated way to do a common thing, paved so well that people choose it. "Create a new HTTP service" should be one template that already includes CI, signing, a chart with probes and limits, monitoring, network policy, secrets and docs.

* **Opinionated, not mandatory.** Teams can leave the path, but then they own what they changed. Most won't, because the path is easier.
* **Few of them.** Start with the two or three things most teams do (an HTTP service, a worker, a scheduled job). Add more only when several teams need the same thing.
* **Maintained.** A template that drifts behind the platform is worse than none. Test it in CI by deploying it, the same way the platform is tested.

### 2. Self-service with guardrails

Self-service without guardrails is a free-for-all; guardrails without self-service is a ticket queue. The platform gives teams real power inside a boundary they can't cross:

* Teams create their own namespaces, inside their tenant ([namespace-first](../architecture/namespace-first-self-service.md)).
* Teams deploy their own apps, inside their AppProject ([self-service with ArgoCD](../architecture/self-service-deployments-with-argocd.md), [ADR-0003](../architecture/decisions/0003-tenant-isolation-with-argocd-appprojects.md)).
* Teams manage their own secrets, inside their OpenBao paths ([ADR-0010](../architecture/decisions/0010-openbao-as-the-secret-manager.md)).
* Admission policy rejects what's unsafe, with a message that says how to fix it.

When a guardrail blocks someone, the error message is part of the product. "Denied by policy" is a ticket. "Image `x` is not signed by a workflow on `main` of `org/repo`; see docs/signing.md" is a fix.

### 3. Documentation that matches how people learn

Platform docs fail when they're a reference manual nobody reads. Organise them by need, using the four kinds of documentation (Diátaxis):

| Kind | Example | Answers |
|---|---|---|
| **Tutorial** | "Deploy your first service in 30 minutes" | I'm new, show me |
| **How-to guide** | "Add a database", "Give a colleague access", "Roll back" | I know what I want, how? |
| **Reference** | Chart values, policy list, alert catalogue | What exactly does this do? |
| **Explanation** | Why images must be signed, why namespaces come first | Why is it like this? |

Keep docs next to the code they describe, and test the commands in them. The tutorials in [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab) and [terraform-aws-platform-lab](https://github.com/charlmex/terraform-aws-platform-lab) run every command in CI for that reason.

### 4. Onboarding

The first day decides whether a team trusts the platform. Measure the time from "new team" to "first deploy in dev" and drive it down.

* An onboarding request is one pull request (or one form) that creates the team's group, tenant, AppProject, secret paths and Grafana folder together.
* The first task is the tutorial, with a working service at the end.
* Each new team gets a named contact in the platform team for the first few weeks.

### 5. A support model that scales

| Level | What it is |
|---|---|
| **Self-serve** | Docs, FAQ, troubleshooting guides, good error messages. Most questions should end here. |
| **Community** | A public support channel where teams help each other and the platform team answers in the open, so answers are searchable. |
| **Office hours** | A regular slot for design questions and new use cases. |
| **Embedded help** | A platform engineer working inside a team for a short time, for a migration or a hard adoption. |
| **Incidents** | A clear on-call path for when the platform itself is broken. |

Every question asked twice becomes a doc. Every ticket for a routine task is a sign a golden path or self-service action is missing.

### 6. Listening and measuring

A platform is a product, so it needs product signals.

| Measure | Examples |
|---|---|
| **Delivery (DORA)** | Deployment frequency, lead time for changes, change failure rate, time to restore |
| **Adoption** | Share of services on the golden path, number of teams onboarded, templates used |
| **Friction** | Time to first deploy, tickets per team per month, the most common support questions |
| **Platform reliability** | SLOs for the things teams depend on: deploy success, API availability, log delay, backup success |
| **Satisfaction** | A short survey each quarter, and talking to teams |
| **Cost** | Cost per team and per environment, idle resources |

Use them to decide what to build next, not to rank teams.

## The platform team's stance

Team Topologies describes the platform team's job well: provide a **"thinnest viable platform"** as a service, consumed by stream-aligned teams with **as little interaction as possible**, and use **enabling** work (pairing, embedding) to help teams adopt it. The goal is for the platform team to become unnecessary for routine work, so they can spend their time making the platform better.

---

Next: [4. Kinds of platforms, and which fits which team](04-platform-types.md)
