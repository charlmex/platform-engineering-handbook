# ADR-0004: Keep secrets out of Git with External Secrets Operator

| | |
|---|---|
| **Status** | Accepted. Dev store replaced by OpenBao in [ADR-0010](0010-openbao-as-the-secret-manager.md) |
| **Date** | 2026-12-05 |
| **Area** | GitOps / Security |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `base/secrets/`, `scripts/kind-up.sh`, [PR 6](https://github.com/charlmex/k8s-platform-bootstrap/pull/6) |

## Context

The platform is deployed entirely from Git by ArgoCD. Several components need secrets: Grafana's admin password, S3 credentials for Velero and SeaweedFS, Keycloak's admin and client secrets, and later a tenant's backup credentials.

Before this decision, the Grafana admin password was the chart default, which means a fixed password committed in values. That is the classic GitOps mistake: everything lives in Git, so secrets end up in Git too.

The platform has three environments. Dev runs on a laptop kind cluster with no cloud account. Staging and prod are meant to run on AWS. Whatever I chose had to work on both without a second set of manifests for dev.

## Problem

How do we give components their secrets through GitOps, without any secret value ever being stored in Git, and with the same manifests in every environment?

## Options considered

### Option A: SOPS-encrypted secrets in Git

- How it would work: secrets are committed encrypted with SOPS (age or KMS keys). ArgoCD decrypts them at render time through a plugin such as KSOPS or helm-secrets.
- Pros: Git stays the single source of truth, including secret values. No extra controller in the cluster.
- Cons: the ciphertext is still in Git forever. A leaked or poorly rotated key exposes every past version in history. ArgoCD needs a config management plugin and access to the decryption key. Each environment has its own encrypted values, so dev and prod manifests differ.

### Option B: Sealed Secrets

- How it would work: a controller in each cluster holds a private key. Engineers encrypt secrets with the public key and commit SealedSecrets.
- Pros: simple, no plugin in ArgoCD.
- Cons: same ciphertext-in-Git trade-off as SOPS. A SealedSecret is tied to one cluster's key, so the files differ per environment. Losing the controller key means re-sealing everything.

### Option C: External Secrets Operator (ESO)

- How it would work: Git holds `ExternalSecret` objects that say *which* secret a workload needs and *where it comes from*. ESO fetches the value from a secret store and writes a Kubernetes Secret.
- Pros: no secret value, encrypted or not, is in Git. The store is swappable (AWS Secrets Manager, Vault, GCP, Azure) without touching the ExternalSecrets. Rotation happens in the store and ESO refreshes the Secret on its own.
- Cons: one more controller to run, and it sits early in the dependency chain. Needs a real secret store, which a laptop doesn't have.

### Option D: Do nothing

Keep chart defaults and pass the rest as plain values. Not acceptable: it makes the repository itself a credential.

## Decision

Option C. External Secrets Operator reads from a `ClusterSecretStore` named `platform`. Every environment has a store with that same name, backed by a different provider:

- **dev:** ESO's Kubernetes provider reads a locked-down `platform-secrets` namespace through a read-only ServiceAccount. `kind-up.sh` fills it with generated values.
- **staging and prod:** AWS Secrets Manager, reached through IRSA, so no AWS access keys exist anywhere.

The ExternalSecrets in `base/secrets/externalsecrets/` are identical in every environment. Only `platform/envs/<env>.yaml` picks which store is installed.

## Why

The deciding factor was that **nothing secret enters Git, not even encrypted**. With SOPS or Sealed Secrets, the security of every secret ever committed depends on one key staying safe for the life of the repository. With ESO, Git only records names and references. Leaking the repository leaks nothing.

The second factor was **one set of manifests for every environment**. Giving the store the same name everywhere means a component never knows where its secret comes from. The dev store is a stand-in that behaves like a real one, so the dev cluster tests the same wiring that prod uses. Swapping AWS for Vault later is a change to one store file per environment.

Rotation also becomes an operational task instead of a Git task. Change the value in the store, and ESO updates the Kubernetes Secret within `refreshInterval`. No PR, no re-encryption.

## Consequences

- **Easier:** adding a secret is two steps: create it in the store, add an ExternalSecret. Consumers use the normal Kubernetes Secret (for example `grafana.admin.existingSecret`), so charts need no special support.
- **Harder:** ESO must be up before anything that needs a secret, so it runs at sync wave -2 and the stores at -1. If ESO is down, existing Secrets keep working, but new ones don't appear.
- **To maintain:** the dev seeding in `kind-up.sh`, which has to grow every time a secret is added. The `platform` AppProject has to allow `ClusterSecretStore` and the ESO namespaces.
- **Risk:** a `ClusterSecretStore` can read every secret behind it. Anyone who can create an `ExternalSecret` in any namespace can pull any secret into it. This is why tenants can't create ExternalSecrets themselves ([ADR-0003](0003-tenant-isolation-with-argocd-appprojects.md)), and why ArgoCD's own client secret syncs through a project that may create only ExternalSecrets in `argocd`.
- **Revisit when:** tenants need to manage their own secrets. At that point, give each tenant a namespaced `SecretStore` scoped to its own path in the secret manager instead of sharing the cluster-wide store.

## Outcome

Every secret on the platform now comes through this path: Grafana, Velero and SeaweedFS credentials, Keycloak's admin, client and demo user secrets, ArgoCD's OIDC secret and the tenant's Postgres backup credentials. CI checks on every PR that the `grafana-admin` ExternalSecret becomes Ready on a fresh kind cluster. The AWS stores for staging and prod are rendered and validated, but not yet run against a real account.

**Update, 2026-12-19:** the dev store is no longer a namespace. It is OpenBao, running in the cluster, which generates the values itself, gives each consumer its own policy, logs every read, and hands tenants one-hour database logins with their own role instead of access to the shared store. The ExternalSecrets didn't change. See [ADR-0010](0010-openbao-as-the-secret-manager.md).
