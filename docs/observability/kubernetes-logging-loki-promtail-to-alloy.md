# Kubernetes Logging with Loki: From Promtail to Alloy

**Promtail reached end of life on March 2, 2026. This guide covers what that means, why Alloy replaces it, how to migrate, and the design choices to make along the way.**

Reference implementation: [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (`values/alloy.yaml`, `values/loki.yaml`)

---

## The short version

- **Promtail is end of life.** Grafana deprecated it in early 2025 (with Loki 3.4) and gave it a long-term-support period. Since **March 2, 2026** it gets no fixes and no security updates. All new development happens in Grafana Alloy.
- **Alloy is the replacement.** It is Grafana's OpenTelemetry Collector distribution, and it handles logs, metrics, traces and profiles in one agent.
- **Migration is mostly mechanical.** `alloy convert` turns a Promtail config into an Alloy config in one command. The parts that need thought are positions, Kubernetes discovery, and your dashboards and alerts for the agent itself.
- **Loki itself doesn't change.** Alloy pushes to the same `/loki/api/v1/push` endpoint. Your log queries, dashboards and retention stay the same.

Running an unmaintained agent as a DaemonSet with access to every node's log files is a security problem, not just technical debt. If Promtail is still in your clusters, the migration belongs on the roadmap now.

---

## Why logs need a shipper at all

Loki stores and queries logs, but it doesn't collect them. Something has to run in the cluster, find every container's output, attach labels, and push it to Loki:

```
Pods ──stdout/stderr──▶ container runtime ──▶ /var/log/pods/... on each node
                                                        │
                                          shipper (Promtail → Alloy)
                                          discovers pods, adds labels
                                                        │
                                                        ▼
                                                      Loki ◀── Grafana (LogQL)
```

For years Promtail was that shipper. It did one job, logs to Loki, and did it well.

## Why Promtail was retired

Grafana ended up maintaining several overlapping agents: Promtail for logs, Grafana Agent (static and flow modes) for metrics and traces, and its own OpenTelemetry Collector work. Each had its own config format, release cycle and bugs. Alloy, released in 2024, merged them into a single agent:

| | Promtail | Alloy |
|---|---|---|
| Signals | Logs only | Logs, metrics, traces, profiles |
| Config | YAML (`scrape_configs`, `pipeline_stages`) | Alloy syntax: components connected into a pipeline |
| OpenTelemetry | No | Native OTLP receive and export |
| Debugging | Logs and metrics | Built-in UI showing each component, its inputs, outputs and health |
| Status | **End of life since March 2, 2026** | Actively developed |

The case for Alloy goes beyond "Promtail is dead". A platform that runs Promtail for logs, Prometheus node exporters or Grafana Agent for metrics, and an OTel Collector for traces can replace three agents with one.

---

## How Alloy config works

Promtail config is a list of scrape jobs. Alloy config is a **pipeline of components**, where each component's output feeds the next:

```alloy
// 1. Find every pod in the cluster
discovery.kubernetes "pods" {
  role = "pod"
}

// 2. Turn Kubernetes metadata into Loki labels
discovery.relabel "pods" {
  targets = discovery.kubernetes.pods.targets

  rule {
    source_labels = ["__meta_kubernetes_namespace"]
    target_label  = "namespace"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_name"]
    target_label  = "pod"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_container_name"]
    target_label  = "container"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name"]
    target_label  = "app"
  }
}

// 3. Read the pods' logs
loki.source.kubernetes "pods" {
  targets    = discovery.relabel.pods.output
  forward_to = [loki.write.default.receiver]
}

// 4. Push to Loki
loki.write "default" {
  endpoint {
    url = "http://loki.logging.svc:3100/loki/api/v1/push"
  }
}
```

Once you read it as "discover, relabel, read, write", it is easier to follow than a long Promtail YAML file, and the Alloy UI draws exactly this graph.

---

## Migrating from Promtail

### Step 1: Convert the config

```bash
alloy convert --source-format=promtail \
  --output=config.alloy \
  --report=convert-report.txt \
  promtail.yaml
```

Read the report. Anything the converter couldn't handle is listed there. `--bypass-errors` produces a best-effort result past non-critical problems, which is useful for a first look but not for production.

For a gradual migration, Alloy can also run a Promtail config directly with `--config.format=promtail`. That's a reasonable bridge, but plan to commit a real `config.alloy` afterwards. A config you can't read in its native format is hard to debug.

### Step 2: Handle what the converter doesn't

| Gap | What to do |
|---|---|
| **Command-line flags** (for example `-max-line-size`) | Not converted. Set the equivalent in the Alloy config. |
| **Environment variables** used in the config | Not converted. Use Alloy's `sys.env()` or set them on the new deployment. |
| **Positions file** | Alloy stores positions somewhere else. Without them it re-reads files from the start, which floods Loki with duplicates. On a DaemonSet with hostPath positions, plan the cutover or accept a one-off re-read. |
| **Kubernetes discovery** | The converter assumes pod discovery means a DaemonSet reading node files. If you deploy Alloy differently (see below), review the generated config. |
| **Agent metrics** | Metric names differ. Dashboards and alerts that watch Promtail itself must be rewritten. |

### Step 3: Cut over safely

1. Deploy Alloy next to Promtail, writing to a **separate Loki tenant or with an extra label** such as `collector="alloy"`.
2. Compare the two in Grafana. Line counts per namespace over the same window should match.
3. Point Alloy at the real destination and remove Promtail in the same change, so logs aren't shipped twice.
4. Replace the Promtail health alerts with Alloy ones.

### Step 4: Update your alerts

Don't forget the alert that tells you logging is broken. It should watch what arrives in Loki, not the agent, so it keeps working whichever shipper you run:

```yaml
- alert: LogsNotArriving
  expr: sum(rate(loki_distributor_lines_received_total[15m])) == 0
  for: 15m
  annotations:
    summary: Loki has received no log lines for 15 minutes
```

---

## Design choice: DaemonSet or Deployment?

Promtail was almost always a DaemonSet that mounted `/var/log/pods` from every node. Alloy gives you a choice.

### Option A: DaemonSet reading node files (`loki.source.file`)

- One Alloy pod per node, reading log files from a hostPath mount.
- **Pros:** scales with the cluster, since each pod handles only its own node. Doesn't load the Kubernetes API. Keeps working if the API server is slow.
- **Cons:** needs hostPath volumes and usually root access to read the files. Admission policies such as Pod Security Standards (Restricted) or Kyverno's privileged and hostPath rules need an exception for it.

### Option B: Deployment reading through the Kubernetes API (`loki.source.kubernetes`)

- One (or a few) Alloy pods that stream logs through the API, the same way `kubectl logs` does.
- **Pros:** no hostPath, no root. It runs as non-root with a read-only root filesystem and all capabilities dropped, so it passes the strictest admission policies with no exceptions.
- **Cons:** every log line passes through the API server and kubelets. Fine for a small or medium cluster, but it becomes a bottleneck on large, busy ones.

### What I chose and why

On the platform bootstrap I run **Option B**: a single unprivileged Deployment.

```yaml
controller:
  type: deployment
alloy:
  securityContext:
    runAsNonRoot: true
    readOnlyRootFilesystem: true
    allowPrivilegeEscalation: false
    capabilities:
      drop: [ALL]
```

The platform enforces Kyverno policies against privileged containers and audits non-root and read-only filesystems. A log agent that needed an exception to all of them would have been the biggest hole in the security model. For one cluster at this size, not needing hostPath is worth more than the scaling headroom of a DaemonSet.

The rule I'd give another team: **start with the Deployment if your cluster is small and your admission policies are strict. Move to a DaemonSet when log volume or node count makes the API path a bottleneck,** and give that DaemonSet a narrow, documented policy exception.

Two small details from that setup:

- With a read-only root filesystem, Alloy still needs somewhere to keep its positions. An `emptyDir` mounted at its storage path does the job.
- Set `enableReporting: false`, unless you're happy for the agent to send usage statistics to Grafana Labs.

---

## The Loki side

Loki doesn't care which agent sends the logs, but a few settings matter for any setup:

| Setting | Why |
|---|---|
| **Deployment mode** | *Monolithic* (one pod, every component) for dev and small clusters. *Simple scalable* or *microservices* on object storage for production. |
| **Schema `v13` with the `tsdb` index** | The current recommended index format. Starting a new cluster on anything older means a migration later. |
| **Retention with the compactor** | `retention_period` alone does nothing. The compactor needs `retention_enabled: true` to actually delete old data. |
| **`GOMEMLIMIT`** | Set it a little below the container's memory limit, so Go's garbage collector works harder before the kernel OOM-kills the pod. |
| **Label cardinality** | Keep labels to bounded values: namespace, app, container, pod. Never request IDs or user IDs, which belong in the log line and can be found with LogQL filters. |

That last point matters most, and it applies just as much to Promtail as to Alloy. Each unique label combination creates a new stream in Loki, and high cardinality is the most common reason a Loki installation gets slow and expensive.

---

## Checklist

- [ ] No Promtail left in any cluster (`kubectl get pods -A | grep -i promtail`)
- [ ] Alloy config is committed in its native format, not run from a Promtail file
- [ ] Positions are kept on a volume, so a restart doesn't re-ship old logs
- [ ] Deployment model (DaemonSet or Deployment) is chosen on purpose and matches your admission policies
- [ ] Alloy runs non-root with a read-only root filesystem, or has a documented exception
- [ ] Alloy's own metrics are scraped (ServiceMonitor), with dashboards updated from Promtail's
- [ ] An alert fires when Loki stops receiving lines, whatever the agent
- [ ] Loki labels are low-cardinality; IDs stay in the log line
- [ ] Loki retention is enforced by the compactor

## Sources

- [Promtail documentation: end-of-life notice](https://grafana.com/docs/loki/latest/send-data/promtail/)
- [Migrate from Promtail to Grafana Alloy](https://grafana.com/docs/alloy/latest/set-up/migrate/from-promtail/)
- [Grafana Alloy documentation](https://grafana.com/docs/alloy/latest/)
- [Loki label best practices](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/)
