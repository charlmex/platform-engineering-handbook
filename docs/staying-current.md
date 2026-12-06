# Staying Current: Where I Follow the Cloud-Native Ecosystem

Platform tools change fast. Promtail reached end of life. Kyverno replaced `ClusterPolicy` with a new API. Helm charts move between organisations. Kubernetes removes APIs every few releases. A platform that was well designed two years ago can quietly fall behind if nobody is watching.

These are the sources I use to keep up, and what each one is good for. Most of them come from the **Cloud Native Computing Foundation (CNCF)**, which hosts Kubernetes and most of the tools in this handbook (Argo, Prometheus, Helm, Kyverno, Falco, cert-manager, CloudNativePG and many more).

---

## Choosing tools: is this project safe to build on?

| Source | What it's good for |
|---|---|
| [CNCF Landscape](https://landscape.cncf.io) | A map of the whole ecosystem by category. Useful when you need a tool for a job and want to see every option at once. |
| [CNCF Projects](https://www.cncf.io/projects/) | Each project's **maturity level**: *Sandbox* (early, experimental), *Incubating* (used in production, growing), *Graduated* (stable, widely adopted, passed a security audit). I treat this as a first filter for anything the platform will depend on for years. |
| [CNCF Annual Survey and reports](https://www.cncf.io/reports/) | What organisations actually run in production, and how that's changing. Good evidence when making a case to a team or manager. |

Maturity is a signal, not a verdict. A Sandbox project can be the right choice, but then the ADR should say so and explain the risk.

## Design guidance: how other platform teams think

CNCF **Technical Advisory Groups (TAGs)** are community groups that write vendor-neutral guidance. They were reorganised in 2025. The current list is at [contribute.cncf.io/community/tags](https://contribute.cncf.io/community/tags/).

| Source | What it's good for |
|---|---|
| [Platforms white paper and Platform Engineering Maturity Model](https://tag-app-delivery.cncf.io/wgs/platforms/) | The closest thing to a shared definition of platform engineering: what a platform is, who it's for, and how platforms mature from provisional to optimising. A good lens for reviewing your own platform. |
| [TAG Security and Compliance](https://contribute.cncf.io/community/tags/security-and-compliance/) ([GitHub](https://github.com/cncf/tag-security)) | Cloud-native security white papers, supply chain security guidance, and the security assessments of CNCF projects. |

## News and changes: what's about to break

| Source | What it's good for |
|---|---|
| [Kubernetes blog](https://kubernetes.io/blog/) | Release announcements and the "what's new" posts for every Kubernetes version, including deprecations ahead of time. |
| [Kubernetes deprecated API migration guide](https://kubernetes.io/docs/reference/using-api/deprecation-guide/) | Which API versions are removed in which release. Check this before every cluster upgrade. |
| [CNCF blog](https://www.cncf.io/blog/) | Project announcements, graduations, end-user case studies, and community posts. |
| Each tool's release notes and GitHub releases | The real source of breaking changes. I watch releases on GitHub for the tools the platform depends on, and Renovate turns new versions into PRs. |
| [endoflife.date](https://endoflife.date) | Support and end-of-life dates for Kubernetes, managed Kubernetes services, databases and many other tools, in one place. |

## Learning from others: KubeCon and the community

| Source | What it's good for |
|---|---|
| [KubeCon + CloudNativeCon](https://www.cncf.io/kubecon-cloudnativecon-events/) | The main cloud-native conference, held in North America, Europe, Asia and India each year. The most useful talks for platform teams are the **end-user talks**, where companies explain what they built, what went wrong and what they would do differently. |
| [CNCF YouTube channel](https://www.youtube.com/@cncf) | Recordings of nearly every KubeCon talk, usually online within a few weeks. Free, and searchable by tool or topic. |
| [CNCF community groups](https://community.cncf.io) | Local meetups (Cloud Native Community Groups). A good place to meet people solving the same problems nearby. |
| [CNCF Slack](https://slack.cncf.io) | Channels for most CNCF projects. Often the fastest way to get an answer from maintainers. |

---

## How I turn this into platform work

Reading is only useful if it changes something. My routine:

1. **Before adopting a tool:** check its CNCF maturity level, its release cadence, and whether it's mentioned in recent KubeCon end-user talks. Record the reasoning in an ADR.
2. **Before each cluster upgrade:** read the Kubernetes release blog and the deprecated API guide, then check what the platform's charts still use.
3. **When a tool announces a deprecation:** add it to the roadmap right away with the end-of-life date, the way Promtail's retirement became [the move to Alloy](observability/kubernetes-logging-loki-promtail-to-alloy.md).
4. **After a KubeCon:** pick two or three talks relevant to the platform, watch them, and note anything worth trying. Good ideas become ADRs or experiments here.
