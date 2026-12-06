# ArgoCD app stuck at Unknown: Job "field is immutable"

| | |
|---|---|
| **Area** | GitOps |
| **Severity** | Annoyance at first, then a hidden failure |
| **Environment** | kind, ArgoCD with server-side diff, SeaweedFS, CloudNativePG |
| **Fixed in** | [k8s-platform-bootstrap PR 17](https://github.com/charlmex/k8s-platform-bootstrap/pull/17) |

## Symptom

After I changed a Kubernetes Job in Git, the ArgoCD app that owns it went to sync status `Unknown` and stayed there. The app condition said:

```
Failed to compare desired state to live state: failed to calculate diff:
error calculating server side diff: serverSideDiff error: error running server
side apply in dryrun mode for resource Job/seaweedfs-velero-bucket:
Job.batch "seaweedfs-velero-bucket" is invalid: spec.template: Invalid value: ...
field is immutable
```

My wait script, which waits for every app to be Synced and Healthy, timed out at 25 of 26 apps.

## Background

The Job creates buckets in SeaweedFS, the S3 store the dev cluster uses for backups. I had added a second bucket, `postgres`, for CloudNativePG backups and WAL archiving. On a fresh cluster in CI the change worked. It only failed on my laptop, where the old Job already existed.

## Investigation

1. At first it looked like the cause of a second problem: the new Postgres cluster was slow to start, and a missing bucket would explain that. I deleted the old Job so ArgoCD would recreate it. The new Job's log said `Bucket postgres already exists`, so the bucket had been there all along and Postgres was just slow pulling images. Two symptoms had shown up at the same time, and only one of them was caused by the Job. Worth remembering: check the obvious link before acting on it.
2. Back to the Job itself. A Job's `spec.template` can't be changed after the Job is created. Changing the script or the image is a change to the pod template, so the API server rejects it.
3. The Job already had `argocd.argoproj.io/sync-options: Replace=true`, which should make ArgoCD delete and recreate the resource. It didn't help, because the error comes earlier. With server-side diff, ArgoCD runs a dry-run apply just to *compare* Git with the cluster. That dry run fails, the comparison fails, and the app never gets to a sync where `Replace` would apply.

## Root cause

- **Trigger:** changing the pod template of a Job that already exists.
- **Underlying cause:** a Job is a run-once resource, but I was managing it like a long-lived one. ArgoCD keeps every resource in step with Git, and a Job can't follow along.

## Fix, part 1: make the Job a Sync hook

```yaml
metadata:
  annotations:
    argocd.argoproj.io/hook: Sync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
```

ArgoCD doesn't diff a hook against the cluster. On every sync it deletes the old Job and creates a new one. I used `BeforeHookCreation` instead of `HookSucceeded` so the finished Job and its logs stay around until the next sync.

## Fix, part 2: a hook on its own never runs

CI caught this one. After the change the Job didn't run at all, and the backup step failed with `NoSuchBucket`.

ArgoCD auto-sync only starts when an app is OutOfSync. Hooks aren't part of the comparison, so an app that holds *only* a hook is always Synced. Editing the hook in Git doesn't change that, and the hook never runs.

The fix was to move the script and the bucket list into a ConfigMap that the Job mounts:

| Resource | Sync wave | Role |
|---|---|---|
| ConfigMap `seaweedfs-buckets` | -1 | Holds `buckets: velero postgres` and the script |
| Job (Sync hook) | 0 | Runs `/bin/sh /config/create-buckets.sh` |

Now a change to the script or the bucket list changes the ConfigMap. That makes the app OutOfSync, the sync applies the ConfigMap first, and then it runs the Job with the new content.

## Prevention

- Rule for myself: **a Job managed by ArgoCD should be a hook**, unless it is truly created once and never edited.
- Put what the Job does (scripts, lists, settings) in a ConfigMap, so changing it gives ArgoCD something to compare.
- Keep the Job idempotent. A hook runs on every sync, so creating a bucket that already exists has to be harmless.
- Test changes on an *existing* cluster, not only a fresh one. CI on a new kind cluster passed. The failure only shows up when you upgrade.

## What I learned

ArgoCD keeps resources in their desired state, and a Job doesn't have one after it finishes. When a resource type doesn't fit that model (Jobs, one-time migrations, bootstrap tasks), use the hook mechanism ArgoCD provides instead of fighting the diff. Also check what the app *compares*, because that decides whether anything ever runs.
