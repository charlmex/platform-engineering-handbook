# ADR-0012: Production readiness of the bootstrap platform

| | |
|---|---|
| **Status** | Proposed. The prod overlay it describes is future work |
| **Date** | 2026-12-21 |
| **Area** | Architecture / Kubernetes / Operations |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `scripts/kind-up.sh`, `bootstrap/`, `platform/envs/`, `values/<env>/`, `base/networking/ingressroute-overlays/` |

## Context

[k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) brings up a whole platform from git with one command: ArgoCD, Traefik, Keycloak SSO, OpenBao and External Secrets, Kyverno, Prometheus, Grafana, Loki and Alloy, Velero with SeaweedFS, CloudNativePG, Argo Rollouts, cert-manager, and opt-in Rancher and an AI assistant. CI deploys all of it to a fresh kind cluster on every pull request, waits for every Application to be Synced and Healthy, logs in through Keycloak, and runs a backup and restore drill.

The question that keeps coming up is: can this run on a real cluster, an EKS cluster or an on-prem RKE2 cluster, and how far is it from production?

Part of the answer is already there. `scripts/kind-up.sh` has a `SKIP_CLUSTER=1` switch that skips `kind create cluster` and uses whatever cluster the current kubeconfig context points at. CI uses it on every run. From a VM with kubectl, git and openssl, this deploys the platform onto an existing, empty cluster:

```bash
kubectl config use-context <eks-or-rke2-context>
SKIP_CLUSTER=1 scripts/kind-up.sh
scripts/wait-for-apps.sh
sudo -E kubectl -n traefik port-forward svc/traefik 80:80   # then http://grafana.localhost
```

But the script always registers the cluster as `env=dev`, so what lands there is the laptop flavour of the platform. `platform/envs/staging.yaml` and `platform/envs/prod.yaml` exist, and the ApplicationSet already deploys them to any cluster with the right label ([ADR-0007](0007-environments-as-clusters-with-one-applicationset.md)). They still use `example.com` domains, a placeholder Keycloak database, placeholder S3 buckets and IAM roles, and no one has ever synced them.

This ADR records what is production-grade today, what isn't, and how the gaps get closed.

## Problem

What separates the bootstrap platform from something I would run production workloads on, and how should that gap be closed without losing the one-command, tested-on-every-PR dev platform?

## What is already production-grade

These parts hold up on a real cluster as they are, and the prod env already turns on the production settings where they differ:

- **GitOps all the way down.** One root Application, one ApplicationSet, one app of apps per cluster, sync waves gated on health ([ADR-0001](0001-argocd-app-of-apps.md), [ADR-0007](0007-environments-as-clusters-with-one-applicationset.md)). Promotion is a `revision` change per environment. Renovate opens the chart bumps.
- **Tested end to end.** Every PR deploys the whole platform and waits for it to be healthy. Most platforms never get this.
- **Identity.** One Keycloak realm as code, OIDC for ArgoCD, Grafana, OpenBao, Rancher and the AI assistant, oauth2-proxy for UIs with no login of their own, ArgoCD roles by Keycloak group ([ADR-0002](0002-keycloak-realm-design.md)).
- **Secrets.** Nothing secret in git. External Secrets reads one store name in every environment: OpenBao on dev, AWS Secrets Manager on staging and prod ([ADR-0004](0004-secrets-with-external-secrets-operator.md), [ADR-0010](0010-openbao-as-the-secret-manager.md)). OpenBao has per-consumer policies, an audit log in Loki and one-hour database logins for tenants.
- **Policy and supply chain.** Kyverno enforces non-root, no privileged containers, dropped capabilities, read-only root filesystems, requests and limits and no `latest` tags, and admits our own images only with a keyless signature from CI ([ADR-0005](0005-keyless-image-signature-verification.md)). Trivy scans continuously. The prod env runs Kyverno's admission controller with three replicas.
- **Tenancy.** Each team is a platform-owned onboarding project and a team-owned workload project ([ADR-0003](0003-tenant-isolation-with-argocd-appprojects.md)), with quotas and NetworkPolicies.
- **Observability.** Metrics, logs, platform alert rules, ServiceMonitors, an SLO and a dashboard for the demo app.
- **Backups.** Velero for cluster state and volumes, CloudNativePG with Barman Cloud for Postgres point-in-time recovery, and a restore drill in CI ([ADR-0006](0006-backups-with-velero-and-a-restore-drill.md)).
- **Prod values that exist already.** Keycloak in production mode on PostgreSQL with two replicas, Traefik as a LoadBalancer with two replicas, a PDB and spread over nodes, Prometheus on a 50 Gi volume with 15 days of retention, Velero to S3 in another region with IRSA, and only the UIs that have their own login exposed, over HTTPS.

## The gaps

### 1. Dev shortcuts that must not reach production

- **Keycloak runs `start-dev`** on its built-in file database on dev, which is lost on restart. That is deliberate (the realm is code and is reimported on every start), but it means dev never exercises production mode. `values/prod/keycloak.yaml` switches to `start` on PostgreSQL, but nothing has ever run it, and the database it points at (`keycloak-db.example.internal`) doesn't exist. Production also needs the realm managed after first import (keycloak-config-cli), because Keycloak never overwrites an existing realm.
- **OpenBao's unseal key lives in a Kubernetes Secret** (`openbao-unseal`) next to the data it protects. Anyone who can read Secrets in `openbao`, or a backup of etcd, holds the key. Production needs auto-unseal through a KMS (`seal "awskms"` on AWS, a Transit seal or an HSM on prem), so the key never sits in the cluster. Staging and prod currently avoid the question by using AWS Secrets Manager. An on-prem cluster has no such option, so OpenBao is the store there and the seal has to be solved.
- **OpenBao and most internal traffic are plain HTTP** (`tlsDisable: true`), with NetworkPolicies as the only control.

### 2. DNS, TLS and the load balancer

- Dev hostnames are `*.localhost`, which only ever resolve to the machine the browser runs on. Pods reach Keycloak at the same name because `kind-up.sh` rewrites it in CoreDNS.
- Traefik is a NodePort on 30080 and 30443, mapped to the laptop's ports 80 and 443 by `bootstrap/kind-config.yaml`. The prod values switch to a LoadBalancer, which needs the AWS Load Balancer Controller on EKS, or MetalLB or kube-vip on prem.
- There are no certificates. The prod ingress overlay uses `tls: {}`, which serves Traefik's self-signed default. cert-manager is installed but has no `ClusterIssuer`. Production needs a real domain, external-dns (or managed records), and a Let's Encrypt or internal-CA issuer.

### 3. Storage and object storage

- On kind, everything stateful lands on local-path, one node's disk. EKS needs the EBS CSI driver add-on with an IAM role and a default gp3 StorageClass. RKE2 has no StorageClass at all: Longhorn is in the repo but disabled, and needs open-iscsi on the nodes and a Kyverno exclusion.
- SeaweedFS runs all-in-one on a 10 Gi volume inside the same cluster it backs up. A backup that lives in the cluster it protects is not a backup. Prod points Velero and Barman at S3 in another region; on prem that has to be an object store outside the cluster.
- Loki runs monolithic on a filesystem volume with 72 hours of retention. Production needs object storage and a replicated deployment mode.

### 4. HA, sizing and load

- Dev runs one replica of nearly everything. Prod sets replicas for Keycloak, Traefik and Kyverno only. ArgoCD, Prometheus, Alertmanager, Grafana, External Secrets, cert-manager, oauth2-proxy and OpenBao's anti-affinity (disabled for a one-node cluster) still need HA settings.
- Requests and limits are sized to fit a laptop, not measured. The sizes should come from load tests: a realistic number of Applications in ArgoCD, log volume through Alloy and Loki, series count in Prometheus, logins per minute in Keycloak, and tenant database load.
- Alertmanager routes everything to a `null` receiver. Nobody gets paged.

### 5. Restore and upgrade procedures

- The CI restore drill restores one namespace into the same cluster. Production needs a tested restore of the whole platform into a new cluster, with a measured RTO and RPO, and a tested OpenBao Raft snapshot restore and Postgres point-in-time recovery.
- There is no upgrade runbook. Renovate bumps chart versions one by one, and CI proves they deploy fresh, but not that they upgrade in place. Production needs an order for Kubernetes version upgrades (control plane, nodes, add-ons whose API ranges matter), staging first, and a rollback plan for charts whose CRDs change.

### 6. Kind-only assumptions in the bootstrap script

Found by reading the code with EKS and RKE2 in mind:

| Assumption | Where | What happens on EKS / RKE2 |
|---|---|---|
| CoreDNS ConfigMap is called `coredns` | `kind-up.sh` | RKE2's is `rke2-coredns-rke2-coredns`, so the script exits before ArgoCD is installed. On EKS a managed CoreDNS add-on can overwrite the edit on update |
| `keycloak.localhost` is rewritten in CoreDNS | `kind-up.sh` | Only makes sense for dev. A real environment uses public or internal DNS |
| Every cluster is registered as `env=dev` | `kind-up.sh` | No way to bring up staging or prod with the script |
| A default StorageClass exists | every PVC | EKS needs the EBS CSI driver and a default class, RKE2 needs one installed |
| Traefik is a NodePort mapped to host ports | `values/traefik.yaml`, `bootstrap/kind-config.yaml` | Reachable only through a port-forward, and EKS security groups block NodePorts |
| One ingress controller | Traefik | RKE2 ships ingress-nginx as well, which should be disabled |
| NetworkPolicies are enforced | OpenBao, AI, tenants | EKS's VPC CNI ignores them unless network policy is turned on in the add-on. RKE2's Canal enforces them |
| Kyverno exclusions list kind's namespaces | `base/security/kyverno-policies/` | `local-path-storage` is excluded. `longhorn-system` and other add-on namespaces aren't |
| OpenBao anti-affinity off | `values/openbao.yaml` | Fine on one node, but on a real cluster the three Raft pods can land on one node |
| Pod Security Admission off by default | kind | RKE2 with the CIS profile enforces `restricted` cluster-wide. Every chart has to be checked against it, and any that can't comply needs an exemption |

## Options considered

### Option A: Make dev itself production-grade

- How it would work: drop `start-dev`, turn on TLS, run HA replicas and a KMS seal everywhere, including kind.
- Pros: one configuration, no drift between dev and prod.
- Cons: the laptop and CI platform stops fitting in 7 GB, CI runs get slower and flakier, and a KMS and real DNS can't exist in CI without cloud credentials. The thing that makes the repo valuable, one command on a laptop, tested on every PR, would be lost.

### Option B: A separate production repository

- How it would work: fork the platform into a prod repo with its own values.
- Pros: prod changes can't break dev.
- Cons: two copies drift from the first day, and every fix lands twice. It throws away the environment model of ADR-0007.

### Option C: A prod overlay on the same platform

- How it would work: dev stays as it is. `platform/envs/prod.yaml`, `values/prod/*.yaml` and the ingress overlay become complete and real instead of placeholders, with an on-prem variant where AWS services don't exist. `kind-up.sh` learns to register a cluster as staging or prod and skips the dev-only CoreDNS step there. Staging runs the same overlay, smaller, and every release goes through it first.
- Pros: one platform definition, dev keeps its speed, and the difference between dev and prod is exactly the files in `values/prod/`, which is easy to review and to explain.
- Cons: prod settings aren't exercised on every PR unless a staging cluster runs them, which costs money. Some gaps (KMS, DNS, load tests) need real infrastructure to test at all.

### Option D: Do nothing

- The platform stays a well-tested dev platform and a portfolio piece. Running it on EKS or RKE2 with `SKIP_CLUSTER=1` works as a trial, but nobody should put real data on it.

## Decision

Option C. Keep dev exactly as it is, and close the gaps with a prod overlay on the same platform definition, proven on a staging cluster before anything is called production.

The order:

1. **Bootstrap script:** an `ENV` variable for the registration label (default `dev`), the dev-only CoreDNS step skipped outside dev, the CoreDNS ConfigMap found by label so RKE2 works, and `docs/existing-cluster.md` with the prerequisites per distribution.
2. **Edge:** real domain, external-dns, a cert-manager ClusterIssuer and TLS on every route, a LoadBalancer implementation per platform.
3. **State:** a storage class per platform, object storage outside the cluster for Velero, Barman and Loki.
4. **Secrets and identity:** Keycloak in production mode on a CloudNativePG cluster with keycloak-config-cli, OpenBao with a KMS or Transit seal and TLS where OpenBao is the store.
5. **HA and sizing:** replicas, PDBs and anti-affinity for every platform component, then sizes from load tests.
6. **Operations:** a real Alertmanager receiver, a full-cluster restore test with measured RTO and RPO, and an upgrade runbook.

## Why

The value of this repository is that the whole platform comes up from git in one command and is proven on every change. Option A would trade that away for settings that can't be tested in CI anyway. Option B would give up the environment model the platform is built on. Option C keeps both: the same charts, waves, policies and SSO run everywhere, and production differs only in the overlay, which is where the real differences between a laptop and production (DNS, certificates, KMS, storage, sizing) actually belong.

Listing what is already production-grade matters too. Most of the hard design work, GitOps, identity, secrets, policy, tenancy and backups, is done and tested. The gaps are mostly infrastructure the cluster sits in and operational proof, not missing architecture.

## Consequences

- **What gets easier:** running the platform on any conformant cluster, and explaining exactly what separates dev from prod: the files under `values/prod/`.
- **What gets harder or riskier:** prod settings aren't exercised on every PR. A staging cluster has to run them, and its cost has to be justified. Two ingress overlays and two seal configurations (cloud KMS and on-prem) need keeping in step.
- **What we now have to maintain:** the prod overlay, the staging cluster, load test scripts, the restore test and the upgrade runbook.
- **When this decision should be revisited:** when the first real workload is about to move onto the platform, or if a managed service (EKS add-ons, a managed Keycloak) makes part of the overlay unnecessary.

## Outcome (fill in later)

Not built yet. Record here how long each step took, which gaps turned out bigger than expected, and the first measured RTO and RPO.
