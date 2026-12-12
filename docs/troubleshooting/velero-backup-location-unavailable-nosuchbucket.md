# Velero backup location "Unavailable": NoSuchBucket after a slow first boot

| | |
|---|---|
| **Area** | GitOps / Backups |
| **Severity** | Hidden failure: no backups were being taken |
| **Environment** | kind, ArgoCD, Velero 1.18 with the AWS plugin, SeaweedFS chart |
| **Fixed in** | [k8s-platform-bootstrap PR 13](https://github.com/charlmex/k8s-platform-bootstrap/pull/13) |

## Symptom

On some fresh clusters, Velero's backup location never became usable:

```bash
velero backup-location get
# NAME      PROVIDER   BUCKET/PREFIX   PHASE         ...
# default   aws        velero          Unavailable   ...
```

Velero's error said the bucket didn't exist (`NoSuchBucket`). Every ArgoCD app was Synced and Healthy, and SeaweedFS itself was running and answering. On faster first boots, the same commit worked fine.

## Impact

No backups. The nightly schedule would fail and the CI restore drill failed at its first step, which waits for the location to be Available. On a real cluster this is the worst kind of failure: everything looks green, and you find out during the restore you needed.

## Background

The bucket was created by the SeaweedFS chart itself, through a Helm `post-install` hook that runs a bucket-creation Job.

ArgoCD doesn't run `helm install`. It renders the chart with `helm template` and applies the result. Helm hooks are mapped to ArgoCD hooks: `post-install` becomes a **PostSync** hook. A PostSync hook runs only after a sync has **succeeded** and every resource is healthy.

## Investigation

1. **The bucket really was missing.** SeaweedFS was up and answering, so this wasn't the endpoint or the credentials. The step that creates the bucket simply hadn't happened.
2. **Who creates the bucket?** The SeaweedFS chart, in a `post-install` hook. Under ArgoCD that is a PostSync hook, which runs only after a successful sync.
3. **Was the first sync successful?** Not always. On a slow first boot, SeaweedFS waits for its credentials Secret, which External Secrets creates from the secret store. When that wait was long enough, the first sync operation failed. ArgoCD retried and the app ended up Synced and Healthy, but the hook belonged to the sync that failed, and no later sync ran it.
4. **Why only sometimes?** It depended on timing: how fast images were pulled and how soon External Secrets delivered the Secret.

## Root cause

- **Trigger:** a slow first start, where SeaweedFS waited for its Secret long enough for the first sync to fail.
- **Underlying cause:** a one-time setup step lived in a Helm hook. Under ArgoCD, that hook runs only at the end of a successful sync, and nothing ever runs it again once the app is healthy. "Run once after install" quietly became "run once if the first try goes perfectly".

## Fix

Replace the chart's hook with a Job of our own, as a separate component (`seaweedfs-bucket`, wave 1, dev only):

- It **retries until SeaweedFS answers**, instead of assuming SeaweedFS is ready.
- Creating the bucket is **idempotent**, so running it again is harmless.
- It runs non-root with a read-only root filesystem, so it passes the Kyverno policies.
- Renovate bumps its image together with the SeaweedFS chart.

The CI deploy job waits for the backup location to be `Available` before running the restore drill, which proves the Job created the bucket.

This Job later had to change on a running cluster (to add a `postgres` bucket), which led to a second problem: [ArgoCD Job "field is immutable"](argocd-job-field-is-immutable.md). The final shape is a Sync hook with its script in a ConfigMap.

## Prevention

- Don't rely on Helm `post-install` hooks for setup that *must* happen under ArgoCD. Either make it a resource ArgoCD manages directly, or an ArgoCD Sync hook that runs on every sync.
- Any setup step should retry until its dependency is ready, and be safe to run more than once.
- Check the outcome, not the app status. "Synced and Healthy" said nothing about whether the bucket existed. The CI check now waits for the backup location to be Available, and the `VeleroNoRecentBackup` alert fires if no nightly backup succeeds for 36 hours.

## What I learned

Helm charts are written for `helm install`, and ArgoCD only approximates that lifecycle. Hooks are where the two differ most. When a chart does real work in a hook, read how ArgoCD will translate it, and ask what happens if the first sync fails. Also: an intermittent failure on a fresh cluster is usually a race with a dependency. Look for the step that assumes something else is already ready.
