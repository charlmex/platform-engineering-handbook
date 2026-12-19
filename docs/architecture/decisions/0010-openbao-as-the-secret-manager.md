# ADR-0010: OpenBao as the secret manager behind External Secrets

| | |
|---|---|
| **Status** | Accepted. Builds on [ADR-0004](0004-secrets-with-external-secrets-operator.md): the ExternalSecrets stay, the dev store behind them changes |
| **Date** | 2026-12-19 |
| **Area** | Security / Secrets |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `values/openbao.yaml`, `base/openbao/`, `base/secrets/stores/openbao/`, `base/tenants/demo/`, [docs/openbao.md](https://github.com/charlmex/k8s-platform-bootstrap/blob/main/docs/openbao.md) |

## Context

[ADR-0004](0004-secrets-with-external-secrets-operator.md) put every secret on the platform behind External Secrets Operator (ESO) and one `ClusterSecretStore` called `platform`. Staging and prod read AWS Secrets Manager. Dev, which runs on a laptop and in CI with no cloud account, read a locked-down namespace of plain Kubernetes Secrets that `kind-up.sh` filled with random values. ADR-0004 called that a stand-in.

A stand-in was enough to prove the wiring, and nothing else:

- **No access control below "the store".** ESO's ServiceAccount could read every Secret in the namespace. There was no way to say "this consumer may read these entries".
- **No audit trail.** Kubernetes Secrets have no per-read log unless the API server's audit log is on and shipped, which on kind it isn't.
- **No dynamic credentials.** Every credential was static and lived until someone rotated it by hand. The demo team's database login was CloudNativePG's static `app` password.
- **Secrets created outside the store.** A shell script generated the values and wrote them with `kubectl`, so the place that created a secret was not the place that kept it.
- **Nothing to learn for production.** The dev store behaved like nothing a real platform runs.

ADR-0004 also left a question open: "Revisit when tenants need to manage their own secrets. Give each tenant a store scoped to its own path."

## Problem

What should hold the dev platform's secrets, so that dev exercises the same controls a production secret manager gives (per-consumer policy, audit, short-lived credentials), while still coming up from git with one command and no cloud account?

## Options considered

### Option A: Keep the Kubernetes namespace

- How it would work: as before.
- Pros: nothing to run, no memory cost, starts instantly.
- Cons: every gap above stays. Dev keeps testing a store nobody runs in production.

### Option B: HashiCorp Vault

- How it would work: Vault in the cluster with Raft storage, ESO's `vault` provider.
- Pros: the reference implementation, the most documentation and integrations, ESO support is mature.
- Cons: since 2023 Vault is under the Business Source License, not an open source license. For a portfolio, and for an organisation that has to justify every license, that matters. Vault also has no equivalent of OpenBao's self-initialization or config-file audit devices, the two features that make a hands-off GitOps install possible.

### Option C: OpenBao

- How it would work: OpenBao, the Linux Foundation fork of Vault (MPL-2.0), in the cluster with Raft storage. ESO's `vault` provider talks to it unchanged, because the API is the same.
- Pros: open source under a foundation. API-compatible with Vault, so ESO, the CLI habits and most docs carry over. It adds what a GitOps install needs: **self-initialization** (a new cluster configures itself from a file on first start, with no root token handed out), **declarative audit devices** in the server config, and a **static-key seal** for auto-unseal without a cloud KMS.
- Cons: a smaller ecosystem than Vault, and fewer answers online. Integrations written for Vault usually work, but not all are tested against it. Metric names still say `vault_`.

### Option D: A cloud secret manager for dev too

- How it would work: point dev at AWS Secrets Manager like staging and prod.
- Pros: one backend everywhere.
- Cons: dev and CI would need a cloud account and credentials, which is exactly what the platform avoids. And AWS Secrets Manager has no dynamic database credentials of its own.

## Decision

Option C. On dev, the `platform` ClusterSecretStore points at OpenBao running in the cluster:

- **Three nodes with integrated Raft storage.** A pod can die without losing reads or writes.
- **Auto-unseal with a static key.** `kind-up.sh` writes 32 random bytes into a Kubernetes Secret; it's the only secret created outside OpenBao.
- **Self-initialization.** `base/openbao/init.hcl` enables the KV and database mounts and Kubernetes auth, loads one policy per consumer, creates the roles, and generates every platform secret inside OpenBao (`{{ random 32 }}`). The root token used for this is revoked as soon as it finishes.
- **Kubernetes auth with one role per consumer.** ESO may read `platform/data/*` and nothing else. The demo team has its own ServiceAccount and role that can only create logins for its own database. An operator role, bound to a ServiceAccount nobody runs as, is the break-glass path (`scripts/bao.sh`).
- **Dynamic Postgres credentials for tenants.** OpenBao's database engine creates a Postgres user per request, valid for an hour, that acts as the database owner. Revoking it ends its sessions and drops it. ESO fetches one every 30 minutes through a `VaultDynamicSecret` generator.
- **Audit log declared in config**, to stdout, so Alloy ships it to Loki with every other log.
- **NetworkPolicy:** only ESO's and Prometheus's namespaces can open a connection.

Staging and prod keep AWS Secrets Manager. The ExternalSecrets are the same in all three environments.

## Why

The deciding factor was **self-initialization**. Every other secret manager install I've seen has a manual step at the start: run `init`, store the unseal keys somewhere, keep the root token somewhere, configure auth by hand or with a separate Terraform run. On a GitOps platform that step is the one part that isn't in git and isn't reproducible. With OpenBao's `initialize` stanza, a new cluster comes up configured from a file a reviewer can read, and no human or CI job ever holds a root token or a secret value.

The second factor was **the license**. OpenBao is MPL-2.0 under the Linux Foundation. Vault's community edition is now BSL. For something that holds every credential on a platform, being able to fork, audit and run it without license questions is worth the smaller ecosystem.

The third was that **ESO doesn't change**. Its `vault` provider works against OpenBao as is, so the ExternalSecrets from ADR-0004 stay identical and staging and prod are untouched. The store is still swapped in one file per environment, which was the promise of ADR-0004.

Dynamic database credentials also answer ADR-0004's open question for the most common case. A tenant doesn't need to manage its own secrets if the secret it needs most, a database login, is created for it on demand and expires on its own. The tenant gets its own OpenBao role, scoped to its own database, instead of access to the shared store.

## Consequences

- **Easier:** reasoning about access. Who can read what is three short policy files, and the audit log shows every read with the ServiceAccount that made it. Rotating a platform secret is one `kv patch`; ESO delivers it.
- **Easier:** a new cluster needs nothing by hand except the unseal key.
- **Harder:** OpenBao is now the first thing that has to work. If it can't unseal, ESO can't refresh any Secret (existing Secrets keep working). It costs about 200 MB for three pods.
- **Harder:** the database engine needs a privileged role in each tenant database (`CREATEROLE`, `ADMIN` on the owner role), granted once at bootstrap. That's a deliberate trust: OpenBao can create users that act as the owner, and nothing above it.
- **To maintain:** `init.hcl` only runs on a new cluster. A change to a running cluster goes through the API and has to be mirrored in `init.hcl` by hand, or the next new cluster differs. Renovate bumps the chart, but the StatefulSet uses `OnDelete`, so an upgrade means deleting the standbys, then the active node.
- **Risk, found while building it:** with `init.hcl` on every pod, a node that hadn't joined a cluster within Raft's election timeout bootstrapped one of its own. Three nodes became three one-node clusters, each healthy, each with different secrets. Only `openbao-0` now gets `init.hcl`, and only when no peer is initialized. CI checks for three voters. Write-up: [OpenBao self-initialization split the Raft cluster](../../troubleshooting/openbao-self-init-split-raft-cluster.md).
- **Risk:** the dev unseal key sits in a Kubernetes Secret next to OpenBao, so anyone who can read that Secret and the Raft volumes has everything. That is the dev trade-off, accepted because the alternative is a cloud account. Production would seal with a cloud KMS key through IRSA, so the key never exists in the cluster.
- **Revisit when:** dev needs human logins (OIDC through Keycloak, `platform-admins` to an admin policy), when staging or prod move to OpenBao (KMS seal, TLS on the listener, Raft snapshots to object storage), or when an app needs PKI certificates or transit encryption from it.

## Outcome

Every dev secret now comes from OpenBao: Grafana, Keycloak's admin and OIDC client secrets, oauth2-proxy, the demo users' passwords, the S3 credentials for SeaweedFS and Velero, and the demo team's database logins. CI checks on every PR that the Raft cluster has three voters, that ESO is refused anything outside its policy and the refusal is in the audit log, that a revoked database login stops working and its user is gone, that deleting the active node fails over and the pod comes back unsealed by itself, and that a pod outside the allowed namespaces can't connect. The demo app still reads CloudNativePG's static login; moving it to the short-lived one needs the app to reread credentials on each new connection, which is the next change to it.
