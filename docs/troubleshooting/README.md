# Common Platform Engineering Problems

These are problems that come up again and again on Kubernetes and GitOps platforms. For each one I write down what you see, what usually causes it, how to fix it, and why the fix works. Knowing the "why" is what lets you handle the version of the problem that doesn't match the textbook.

Detailed write-ups of specific incidents live in this folder as separate files, using the [troubleshooting template](../../templates/troubleshooting-template.md).

## Incident write-ups

- [ArgoCD app stuck at Unknown: Job "field is immutable"](argocd-job-field-is-immutable.md)
- [Grafana "no available server": exit 137 that wasn't OOMKilled](grafana-no-available-server-liveness-kills.md)
- [Velero backup location "Unavailable": NoSuchBucket after a slow first boot](velero-backup-location-unavailable-nosuchbucket.md)
- [Keycloak SSO works in the browser, fails everywhere else](keycloak-sso-fails-outside-the-browser.md)
- [OpenBao self-initialization split the Raft cluster: three healthy one-node clusters](openbao-self-init-split-raft-cluster.md)

## Contents

**Kubernetes workloads**
1. [Pod stuck in CrashLoopBackOff](#1-pod-stuck-in-crashloopbackoff)
2. [Container killed with OOMKilled](#2-container-killed-with-oomkilled)
3. [Pod stuck in Pending](#3-pod-stuck-in-pending)
4. [ImagePullBackOff](#4-imagepullbackoff)
5. [Service returns no response or connection refused](#5-service-returns-no-response-or-connection-refused)
6. [CPU throttling with low average CPU usage](#6-cpu-throttling-with-low-average-cpu-usage)

**GitOps**

7. [ArgoCD application always OutOfSync](#7-argocd-application-always-outofsync)
8. [Manual change in the cluster keeps getting reverted](#8-manual-change-in-the-cluster-keeps-getting-reverted)

**Observability**

9. [Prometheus memory keeps growing](#9-prometheus-memory-keeps-growing)
10. [Alert fatigue](#10-alert-fatigue)

**Security and access**

11. [Pods blocked after enabling a policy engine](#11-pods-blocked-after-enabling-a-policy-engine)
12. [Secrets committed to Git](#12-secrets-committed-to-git)

---

## Kubernetes workloads

### 1. Pod stuck in CrashLoopBackOff

**Symptom:** `kubectl get pods` shows `CrashLoopBackOff` and the restart count keeps climbing.

**Usual causes:**
- The application exits on startup: missing environment variable, bad config file, unreachable database.
- The liveness probe fails before the app has finished starting, so Kubernetes kills a healthy but slow container.
- The container command is wrong, or the process finishes and exits with code 0 (a one-shot script running as a Deployment).

**How I investigate:**

```bash
kubectl describe pod <pod>                 # Last State, Exit Code, Events
kubectl logs <pod> --previous              # logs from the crashed container, not the new one
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].lastState}'
```

Exit code 1 usually points to the app itself. Exit code 137 means the container was killed (OOM or a failed probe). Exit code 0 means the process finished normally and the container has no long-running work to do.

**Fix:** Fix the config or dependency the logs point to. If the probe is the problem, add a `startupProbe` so the liveness probe only starts once the app is up.

**Why:** `--previous` is the step people skip. The current container has often just started and has nothing useful in its logs. The crash reason is in the previous one.

---

### 2. Container killed with OOMKilled

**Symptom:** `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`.

**Usual causes:**
- The memory limit is lower than what the app actually needs at peak.
- The runtime doesn't respect container limits. Older JVMs and some Node.js setups size their heap from the node's memory, not the container's.
- A real memory leak.

**How I investigate:** Compare actual usage over time (`container_memory_working_set_bytes` in Prometheus) with the limit. A steady climb until the kill points to a leak. Sudden spikes point to load or a large request.

**Fix:** Set the limit from observed peak usage plus headroom. For the JVM, use `-XX:MaxRAMPercentage` instead of a fixed `-Xmx`. Set the memory request equal to the limit for important workloads.

**Why:** Memory is not compressible. CPU over the limit gets throttled, but memory over the limit gets killed. Setting request equal to limit also means the scheduler reserves the full amount, so the node can't be overcommitted into evicting the pod.

---

### 3. Pod stuck in Pending

**Symptom:** The pod never gets scheduled.

**How I investigate:** `kubectl describe pod <pod>` and read the Events. The scheduler tells you why:

| Event message | Meaning |
|---|---|
| `Insufficient cpu` / `Insufficient memory` | No node has enough *unrequested* capacity. Check requests, not usage. |
| `node(s) had untolerated taint` | The pod lacks a toleration for the nodes available. |
| `didn't match Pod's node affinity/selector` | A `nodeSelector` or affinity rule matches no node. |
| `pod has unbound immediate PersistentVolumeClaims` | Storage isn't available, often a StorageClass or zone problem. |

**Fix:** Depends on the message. Common ones: lower oversized requests, add nodes or let the cluster autoscaler do it, fix the label or toleration, or use `WaitForFirstConsumer` volume binding so the volume is created in the same zone as the pod.

**Why:** Scheduling uses requests, not real usage. A cluster can look 30% busy in Grafana and still be "full" because every pod has requested far more than it uses.

---

### 4. ImagePullBackOff

**Symptom:** `ErrImagePull` followed by `ImagePullBackOff`.

**Usual causes:** typo in the image name or tag, the tag was deleted or never pushed, missing or wrong `imagePullSecrets` for a private registry, registry rate limits (Docker Hub), or nodes that can't reach the registry.

**How I investigate:** `kubectl describe pod` shows the exact pull error. `manifest unknown` means the tag doesn't exist. `unauthorized` means credentials. A timeout means network.

**Fix:** Correct the reference, attach the pull secret to the pod's ServiceAccount, or mirror public images into your own registry.

**Why:** Pinning images by digest or immutable tag and mirroring them removes a whole class of outages that come from someone else's registry.

---

### 5. Service returns no response or connection refused

**Symptom:** Pods are running, but calling the Service fails.

**How I investigate:** Work from the Service down.

```bash
kubectl get endpoints <service>     # empty = the selector matches no ready pods
kubectl get pods -l <selector> --show-labels
kubectl exec -it <debug-pod> -- curl -v http://<service>.<namespace>.svc.cluster.local:<port>
```

**Usual causes:**
- The Service selector doesn't match the pod labels, so there are no endpoints.
- Pods exist but aren't Ready, so they're excluded from endpoints.
- `targetPort` doesn't match the port the container is listening on.
- The app listens on `127.0.0.1` instead of `0.0.0.0`.
- A NetworkPolicy is blocking the traffic.

**Why:** Empty endpoints explain most of these cases, and checking them takes five seconds. I always check them before looking at DNS or the network.

---

### 6. CPU throttling with low average CPU usage

**Symptom:** Latency spikes, but CPU graphs show the pod well under its limit.

**Cause:** CPU limits are enforced in short periods (100 ms by default). A multi-threaded app can use its whole quota in the first part of the period and then sit throttled for the rest. Averages over a minute hide this.

**How I investigate:** Look at `container_cpu_cfs_throttled_periods_total` divided by `container_cpu_cfs_periods_total`. Anything consistently above a few percent on a latency-sensitive service is worth fixing.

**Fix:** Raise the CPU limit, or remove CPU limits for latency-sensitive workloads and rely on accurate requests for fair sharing.

**Why:** Requests guarantee a share of CPU when the node is busy. Limits cap usage even when the node is idle. For many services, the cap causes more harm than the noisy-neighbour problem it is meant to prevent.

---

## GitOps

### 7. ArgoCD application always OutOfSync

**Symptom:** You sync, it goes green, and moments later it shows OutOfSync again.

**Usual causes:**
- Something in the cluster changes the resource after ArgoCD applies it: a mutating webhook, an HPA changing `replicas`, an operator adding defaults.
- Helm templates that produce a new value on every render, such as random passwords or timestamps.
- Fields that the API server normalizes differently from how they're written in Git.

**How I investigate:** Open the diff in the ArgoCD UI or run `argocd app diff <app>`. The field that keeps changing tells you who is changing it.

**Fix:** Remove `replicas` from the manifest when an HPA owns it, or add a targeted `ignoreDifferences` entry for fields legitimately managed by another controller. Stop generating random values in templates.

**Why:** `ignoreDifferences` should be narrow and documented. Using it broadly hides real drift, which defeats the reason for using GitOps.

---

### 8. Manual change in the cluster keeps getting reverted

**Symptom:** Someone runs `kubectl edit` during an incident and the change disappears a few minutes later.

**Cause:** ArgoCD self-heal is working as designed. Git is the source of truth.

**Fix:** For an emergency, either commit the change to Git (preferred) or temporarily disable auto-sync on that one application and record that you did it. Re-enable it afterwards.

**Why:** This is a process problem more than a technical one. The team needs a clear, fast path to make emergency changes through Git, or people will keep fighting the controller.

---

## Observability

### 9. Prometheus memory keeps growing

**Symptom:** Prometheus gets OOMKilled or needs more memory every few weeks.

**Cause:** Almost always high cardinality. A label with unbounded values (user ID, request ID, full URL path, pod name on a high-churn workload) creates a new time series for every value.

**How I investigate:**

```promql
topk(10, count by (__name__) ({__name__=~".+"}))
```

The Prometheus TSDB status page (`/tsdb-status`) also lists the metrics and labels with the most series.

**Fix:** Drop or rewrite the offending labels with `metric_relabel_configs`, fix the instrumentation to use bounded values (route templates instead of raw paths), and set `sample_limit` on scrape jobs so one bad target can't take Prometheus down.

**Why:** Memory scales with the number of active series, not the number of targets. One bad label can cost more than a hundred new services.

---

### 10. Alert fatigue

**Symptom:** The on-call channel is full of alerts that nobody acts on, and real problems get missed.

**Cause:** Alerts on causes (high CPU, a pod restarted once) instead of symptoms users feel, thresholds with no `for:` duration, and alerts with no owner or runbook.

**Fix:**
- Page only on user-facing symptoms: error rate, latency, availability, ideally as SLO burn-rate alerts.
- Send cause-level signals to dashboards or a low-priority channel.
- Every paging alert needs an owner and a runbook link.
- Review alerts regularly and delete the ones that never led to action.

**Why:** An alert that doesn't need a human to do something right now shouldn't wake a human up. Each noisy alert teaches the team to ignore the next one.

---

## Security and access

### 11. Pods blocked after enabling a policy engine

**Symptom:** After rolling out Kyverno or Gatekeeper policies, deployments fail with admission errors, sometimes including system components.

**Cause:** Policies were enforced cluster-wide before existing workloads were brought into line.

**Fix:** Roll out every policy in `Audit` mode first, review the policy reports, fix the workloads, then switch to `Enforce`. Exclude system namespaces explicitly and on purpose.

**Why:** Audit mode tells you exactly what would break without breaking it. Going straight to enforce turns a security improvement into an outage, and the team loses trust in the policy program.

---

### 12. Secrets committed to Git

**Symptom:** A password, token, or kubeconfig shows up in a repository, often found by a scanner or in a code review.

**Fix:**
1. Rotate the secret first. Assume it's compromised the moment it was pushed. Rewriting history doesn't help if someone already cloned it.
2. Then remove it from the repo and history.
3. Move secrets into a proper store: External Secrets Operator with Vault or a cloud secret manager, or Sealed Secrets / SOPS for encrypted values in Git.
4. Add a pre-commit or CI secret scanner (gitleaks, trufflehog).

**Why:** GitOps means everything lives in Git, which makes this mistake easy to make. The design has to make the safe path the default, so nobody needs to remember not to paste a plaintext secret.
