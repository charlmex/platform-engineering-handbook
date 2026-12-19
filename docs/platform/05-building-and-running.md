# 5. Building and Running the Platform as a Product

**What to build first, who should build it, and how to keep a platform healthy, current and trusted once teams depend on it.**

[Back to the platform guide](README.md)

---

## Start with the thinnest viable platform

The most common platform failure is building too much before anyone uses it. A platform team disappears for a year, builds a perfect stack, and finds that teams have moved on, or that the stack solves problems they didn't have.

Start from the teams' biggest pain, build the smallest thing that removes it, get one team using it, then grow.

A build order that works for most Kubernetes platforms:

| Phase | What to build | Why this order |
|---|---|---|
| **0. Foundations** | Infrastructure as code, one managed cluster per environment, GitOps controller, ingress and certificates | Everything else is delivered through these |
| **1. Ship** | A CI template, a Helm chart template, GitOps deploys for one pilot team, basic metrics and logs | The first thing teams want is to deploy and see their service |
| **2. Secure by default** | SSO for every tool, group-based RBAC, secrets from a secret manager, Pod Security `restricted`, image scanning | Easier to add before many teams depend on loose defaults |
| **3. Self-service** | Tenants, namespace creation, team AppProjects, onboarding as one PR, the first golden path | Now the platform team stops being the bottleneck |
| **4. Data and resilience** | Database operators or managed databases, backups with a restore drill, alerts that route to teams | Stateful workloads arrive once teams trust the platform |
| **5. Harden and prove** | Signed images verified at admission, runtime detection, audit logs, SLOs, cost per team, control mapping | Turns the platform into something you can stand behind in an audit or an incident |
| **6. Scale the experience** | A portal, more golden paths, scorecards, progressive delivery | Only when the number of teams and services makes discovery the problem |

[k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) is phases 0 to 5 in one repo, on kind, tested end to end in CI.

## Run it like a product

A platform with no users is a hobby. Treat it as a product with customers.

* **Have a product owner.** Someone decides what the platform does next, based on what teams need, and says no to the rest.
* **Publish a roadmap.** Teams plan around it. It also makes saying "not yet" easier.
* **Talk to users.** Interviews, surveys, office hours and support questions are the backlog.
* **Market it internally.** Demos, release notes, a changelog, and success stories from teams that adopted it.
* **Make adoption optional where you can.** A platform people choose is one that works. If you must mandate, mandate the outcome (signed images, backups) not the tool.

## Team shape

| Organisation size | Platform team |
|---|---|
| 1 to 5 product teams | No dedicated team. One or two engineers with platform skills, part-time. Buy managed services. |
| 5 to 15 teams | A platform team of 2 to 5. Generalists who can cover delivery, Kubernetes, cloud, security basics and observability. |
| 15 to 50 teams | 5 to 12 people, possibly split by area (runtime, delivery, observability, developer experience), with a product owner. |
| 50+ teams | Several platform teams, each owning a layer as a product, plus enabling teams for adoption and a security platform team. |

Skills that matter beyond Kubernetes: writing (docs are the interface), empathy for developers, product thinking, and the discipline to automate a thing instead of doing it twice.

## Ownership: who owns what

Unclear ownership is how platforms fail during incidents. Write it down.

| The platform team owns | Application teams own |
|---|---|
| Clusters, nodes and upgrades | Their code, images and charts |
| The add-ons (GitOps, ingress, policy, secrets, observability, backup) | Their namespaces, inside their tenant |
| Tenants, quotas and guardrails | Their alerts, dashboards and SLOs |
| Golden paths and templates | Their data, and the decision of what to back up and how often |
| The platform's own SLOs and on-call | On-call for their own services |
| Docs for the platform | Docs for their services |

Shared responsibility is spelled out in the [contracts](02-how-the-layers-fit-together.md#the-contracts-between-the-platform-and-the-team).

## Lifecycle: keeping it current

A platform starts ageing the day it's built. Kubernetes ships three minor versions a year and each is supported for about fourteen months; every add-on has its own cycle. Falling behind is how a platform becomes unpatchable.

* **Automate version bumps.** Renovate opens pull requests for charts, images, actions and Terraform providers. CI deploys the whole platform with the change, so a bump is tested before it's merged.
* **Upgrade clusters on a calendar.** At least twice a year, dev first, then staging, then prod, with the same runbook each time. Check for removed APIs before each upgrade (kubent, Pluto).
* **Track the ecosystem.** End-of-life announcements (Promtail, ingress-nginx), licence changes (Terraform and Vault moving to the BSL in 2023) and projects going into maintenance mode (MinIO's community edition) usually come with months of warning. Read the release notes ([staying current](../staying-current.md)).
* **Make every component replaceable.** Keep the contract with teams stable (the store name in an ExternalSecret, the chart values) so the backend can change underneath.

## Reliability: SLOs, on-call and incidents

* **Set SLOs for what teams feel.** Deploys succeed within N minutes; the API server is available; logs arrive within a minute; secrets are delivered; backups succeed daily and restores are tested weekly.
* **Alert on SLOs, not on symptoms.** Fewer, better alerts. Every alert has a runbook.
* **Have a platform on-call.** Separate from the application teams', with clear escalation between them.
* **Write up incidents without blame.** Every write-up in [troubleshooting](../troubleshooting/README.md) is an example: what happened, why, the fix, and what changed so it doesn't happen again.
* **Test the platform the way it's used.** Deploy it end to end in CI, run the restore drill, log in as a team and try to cross its boundaries ([lesson](../lessons-learned/deploy-the-whole-platform-in-ci.md)).

## Cost

* Show cost per team and per environment, and send it to the teams. Visibility changes behaviour more than policy does.
* Right-size requests from real usage. Most clusters run at well under half their requested capacity.
* Scale dev and test down outside working hours, and delete preview environments automatically.
* Prefer managed services where the total cost (including people) is lower, and revisit as you grow.

## Changing things without breaking teams

* **Version the platform's interface.** Templates, charts and APIs have versions and changelogs.
* **Deprecate with a timeline.** Announce, provide a migration path and a tool or PR to do it, warn in CI and admission (Kyverno `Audit` before `Enforce`), then remove.
* **Migrate for teams where you can.** A platform team opening the PRs that move every team to a new chart version is faster and friendlier than asking each team to do it.
* **Roll out policies in audit mode first.** See what would break, fix it with the teams, then enforce ([security guide](../security/cluster-security-trivy-kyverno-rbac.md)).

## How you know the platform is working

* Teams deploy many times a day, and recover from failures in minutes.
* A new team's first deploy happens on their first day.
* The platform team spends most of its time improving the platform, not answering tickets.
* Security and compliance get their evidence without asking.
* When a better tool appears, swapping it in is a project, not a rewrite.

---

[Back to the platform guide](README.md)
