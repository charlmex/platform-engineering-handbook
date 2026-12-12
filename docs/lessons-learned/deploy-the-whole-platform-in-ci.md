# Deploy the whole platform in CI: what static checks never caught

| | |
|---|---|
| **Area** | GitOps / CI / Reliability |
| **Project** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap), `.github/workflows/validate.yaml` |
| **Period** | December 2026, about 17 PRs |

## The setup

Every pull request on the platform repo runs two kinds of checks.

**Static checks**, in a minute or two:

- render every chart for dev, staging and prod, the way ArgoCD would
- `helm lint`, kubeconform against the Kubernetes schemas, kube-linter on our own manifests
- `kyverno test`: 28 fixtures proving each policy passes good workloads and rejects bad ones

**A full deploy to a fresh kind cluster**, which only starts once the static checks pass. A whole run takes about 10 to 18 minutes:

- create the cluster and install ArgoCD with `kind-up.sh`, pointed at the PR's commit, through the same root → ApplicationSet → app-of-apps chain that master uses
- wait for every Application to be Synced and Healthy
- smoke tests: ingress routes, policy denials, an unsigned image refused, an ExternalSecret Ready
- real Keycloak logins to every UI, checking the role each user gets
- the example tenant end to end: signed image admitted, notes written to Postgres, a Postgres backup taken, a canary analysis catching a broken pod
- a Velero backup, delete and restore drill, with the time it took

The static checks are cheap and catch typos. The question was whether the expensive deploy was worth it on a portfolio project. Looking back over the PRs, almost every real bug was found by actually deploying the platform: most in CI, a few on my laptop cluster.

## What only a real deploy caught

Every one of these passed render, lint, schema validation and policy tests.

| What broke | Why static checks couldn't see it |
|---|---|
| The Velero bucket was sometimes never created, so no backups ran ([write-up](../troubleshooting/velero-backup-location-unavailable-nosuchbucket.md)) | A Helm hook that ArgoCD runs only after a *successful* sync. It depends on timing at runtime. |
| Changing the bucket Job left the app at Unknown, then the Job never ran at all ([write-up](../troubleshooting/argocd-job-field-is-immutable.md)) | The manifests were valid. The problem was how ArgoCD compares and when it syncs. The second half showed up as `NoSuchBucket` in the restore drill. |
| On a slow connection, the External Secrets webhook took more than five minutes to start, the secrets app ran out of sync retries, and the SSO secrets were never created | Startup time and retry budgets only exist on a running cluster. Fixed by raising the retry limit to 10 with backoff capped at 3 minutes, about 25 minutes of headroom. |
| oauth2-proxy asked Keycloak for a scope the realm didn't define, and a scripted login lost Keycloak's Secure cookies over HTTP ([write-up](../troubleshooting/keycloak-sso-fails-outside-the-browser.md)) | Both are behaviour between two running services. |
| The restore drill's own Deployment was denied by Kyverno for having no resource limits | The policy and the drill were each correct. Only running them together showed the conflict. |
| The image signing release job couldn't resolve `sigstore/cosign-installer@v4` | The action has no floating major tag. Only running the workflow finds that out. |

## What I learned

**"Valid" and "works" are different claims.** Schema validation proves a manifest is well formed. It says nothing about ordering, timing, controllers, webhooks, DNS or cookies. On a GitOps platform most of the interesting failures live in exactly those places.

**Check outcomes, not statuses.** Several of these bugs hid behind a green ArgoCD app: Synced and Healthy, with no bucket and no backups. The useful checks ask the real question: is the backup location Available, does a restore bring the data back, does `developer` get Viewer in Grafana.

**Make the drill part of the pipeline.** A restore drill that runs on every PR stops being a quarterly chore and becomes a number you can quote (restored in 7 to 12 seconds for the drill namespace). The same goes for security controls: CI proves an unsigned image is denied, not just that the policy exists.

**Print what you saw when a check fails.** The first versions of the SSO and backup checks only reported failure. Adding Velero's error lines and the page a login ended on turned each later failure into a diagnosis instead of a re-run.

**Fresh clusters hide upgrade bugs.** CI always starts from nothing. The Job "field is immutable" error only happens when a resource already exists. A fresh-cluster pipeline is necessary, but it isn't the whole story: an upgrade test, deploying master first and then the PR on top, would have caught that one too. That is the next improvement.

## The cost

A whole run takes about 10 to 18 minutes on a standard GitHub runner, most of it pulling images and waiting for components to become healthy. The deploy job has a 30-minute timeout. To keep that manageable:

- the static checks run first, and the deploy job `needs` them, so a typo fails in a couple of minutes without spinning up a cluster
- a new push to the same branch cancels the run in progress
- the workflow can also be started by hand (`workflow_dispatch`), so a run can be repeated without a new commit

For a platform that other teams depend on, that cost is small next to finding any of the bugs above in production.
