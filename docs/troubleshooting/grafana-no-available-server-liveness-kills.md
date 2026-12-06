# Grafana "no available server": exit 137 that wasn't OOMKilled

| | |
|---|---|
| **Area** | Observability / Kubernetes |
| **Severity** | Degraded: Grafana UI unavailable on and off |
| **Environment** | kind, kube-prometheus-stack, Grafana 12, Traefik |
| **Fixed in** | [k8s-platform-bootstrap PR 17](https://github.com/charlmex/k8s-platform-bootstrap/pull/17) |

## Symptom

Opening Grafana in the browser returned Traefik's error page:

```
no available server
```

But at first glance everything looked fine. The pod was `Running`, and the Service and its endpoint existed.

## Investigation

1. **What "no available server" means.** Traefik returns it when a route has no *ready* backend. So the question became why Grafana was sometimes not ready, not why it was down.

2. **Watching the pod.** The READY column moved between `2/3` and `3/3`, with 2 restarts. While it showed `2/3`, the Grafana container was failing its readiness probe and the endpoint was removed from the Service, so Traefik had nowhere to send traffic.

   ```bash
   kubectl -n monitoring get pods -l app.kubernetes.io/name=grafana
   kubectl -n monitoring get endpointslices -l kubernetes.io/service-name=kube-prometheus-stack-grafana
   ```

3. **The logs** showed requests taking a full minute, and timeouts from Grafana 12's built-in API server:

   ```
   logger=grafana-apiserver level=error msg="Unhandled Error" err="apiserver was unable to write a JSON response: http: Handler timeout"
   logger=context ... path=/api/folders status=500 time_ms=60727 duration=1m0.727s
   ```

4. **Why the restarts?** My first guess was memory. The container had a 256Mi limit, and Grafana 12 does more in-process than older versions (an embedded API server and a search index). I expected OOMKilled, but `describe` said otherwise:

   ```
   Last State:  Terminated
     Reason:    Error
     Exit Code: 137
   ```

   Exit code 137 means the process got `SIGKILL` (128 + 9). It does **not** always mean out of memory. When the kernel OOM killer does it, Kubernetes shows `Reason: OOMKilled`. Here it said `Error`, which means the kubelet killed the container itself, because the **liveness probe** failed too many times in a row.

## Root cause

Grafana was starved of resources. With a 256Mi limit and only a 50m CPU request, it got so slow that:

- the **readiness** probe failed, the endpoint was removed, and Traefik answered "no available server";
- the **liveness** probe failed too, so the kubelet restarted the container (exit 137, reason `Error`).

Memory pressure caused the slowness. It never went over the limit, so there was never an OOM kill.

## Fix

Raised the resources in `values/kube-prometheus-stack.yaml`:

```yaml
grafana:
  resources:
    requests:
      cpu: 100m      # was 50m
      memory: 256Mi  # was 128Mi
    limits:
      memory: 512Mi  # was 256Mi
```

Quick relief before the fix was merged: `kubectl -n monitoring rollout restart deploy/kube-prometheus-stack-grafana`.

I kept no CPU limit on purpose. A CPU limit would add throttling to a service that was already struggling. The request is what guarantees it a share of CPU when the node is busy.

## Prevention

- Size memory from what the app uses in practice, and look again after a major version upgrade. Grafana 12 needs noticeably more than older releases did.
- Alert on restarts *with* the reason. `kube_pod_container_status_last_terminated_reason` tells OOMKilled apart from other kills.
- If the probes still fail after the resource fix, give the liveness probe more slack (higher `timeoutSeconds` or `failureThreshold`) than the readiness probe. A slow app should be taken out of rotation, not restarted over and over.

## What I learned

- **Exit 137 is a signal, not a diagnosis.** Read the `Reason` before deciding it's memory.
- **"No available server" from an ingress usually means "not ready", not "not running".** Check endpoints before anything else.
- Readiness and liveness have different jobs. Readiness says "don't send me traffic right now". Liveness says "I'm stuck, restart me". When both fail for the same slowness, the restarts make the outage longer instead of fixing it.
