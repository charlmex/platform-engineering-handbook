# ADR-0005: Admit our own images only with a keyless signature from CI

| | |
|---|---|
| **Status** | Accepted |
| **Date** | 2026-12-05 |
| **Area** | Security / Supply chain |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `base/security/kyverno-policies/`, `docs/signing-images.md`, `.github/workflows/demo-app.yaml`, [PR 6](https://github.com/charlmex/k8s-platform-bootstrap/pull/6) |

## Context

The platform already had pinned chart versions, Kyverno admission policies and Trivy scanning ([layered cluster security](../../security/cluster-security-trivy-kyverno-rbac.md)). None of those answer one question: *was this image built by our pipeline?*

A tag like `ghcr.io/charlmex/demo-app:0.2.1` can be pushed by anyone with write access to the registry, from any laptop or branch. Trivy will happily scan it and Kyverno will happily admit it. The first tenant app was about to be released from GitHub Actions, so this was the moment to decide what "trusted image" means.

## Problem

How do we make sure that images we build ourselves run on the platform only if our CI built them from a reviewed branch, without creating a signing key we then have to protect?

## Options considered

### Option A: cosign with a long-lived key pair

- How it would work: generate a cosign key, store the private key as a CI secret, put the public key in the policy.
- Pros: works offline. Well understood.
- Cons: the private key is a new crown jewel. It has to be stored, rotated and revoked. Anyone who gets it can sign anything, from anywhere, and the signature looks legitimate.

### Option B: cosign keyless signing, verified at admission

- How it would work: the GitHub Actions workflow proves its identity to Sigstore's Fulcio with GitHub's OIDC token and gets a short-lived certificate for exactly that identity (repo, workflow file, ref). The signature is recorded in the public Rekor log. A Kyverno policy checks the issuer, the identity and the Rekor entry.
- Pros: no key exists to leak or rotate. The signature says *which workflow on which branch* signed it, so the policy can require main, master or a tag.
- Cons: depends on Sigstore's public services at signing time. The identity pattern in the policy has to be written carefully.

### Option C: Registry-side controls only

- How it would work: restrict who can push to `ghcr.io/charlmex`.
- Pros: nothing to add to the cluster.
- Cons: the cluster still can't tell a CI image from a hand-pushed one. Any token with push rights bypasses it.

### Option D: Do nothing

Rely on scanning. Scanning finds known vulnerabilities, not untrusted origins.

## Decision

Option B. `verify-image-signatures` is a Kyverno `ImageValidatingPolicy` in Deny mode with `failurePolicy: Fail`, matching `ghcr.io/charlmex/*` only. It admits an image only if:

- the issuer is `https://token.actions.githubusercontent.com`
- the certificate identity is a workflow in a `charlmex` repository, on `refs/heads/main`, `refs/heads/master` or `refs/tags/*`
- the signature is recorded in Rekor

Admitted images are rewritten to their digest (`mutateDigest`).

## Why

The goal was to verify *where an image came from*, and keyless signing answers exactly that. The certificate binds the signature to a workflow file and a Git ref. A tag pushed from a laptop, or signed by a workflow on a feature branch, is refused, even though the signer is a legitimate charlmex workflow. A key-based signature can't express that: it only proves someone had the key.

Not having a key was the other half. Every secret I add to the platform is one more thing to store, rotate and audit ([ADR-0004](0004-secrets-with-external-secrets-operator.md) is about removing those). Keyless signing adds supply chain protection without adding a secret.

Pinning to the digest closes the gap between check and use. Tags are mutable. Without the rewrite, the image verified at admission and the image pulled on a node restart could differ.

I scoped the policy to our own images on purpose. Upstream images (Traefik, Grafana, Kyverno) are signed by their own projects with their own identities. Pinning each vendor's identity is real maintenance work with little extra protection over pinned chart versions plus Trivy. A per-vendor policy in Audit mode is the natural next step.

## Consequences

- **Easier:** shipping a tenant app is the same as before for the team. The signing step is a few lines in their release workflow (`id-token: write`, `cosign sign` on the digest), documented in `docs/signing-images.md`.
- **Harder:** the policy is fail-closed. If Kyverno can't reach Rekor, or the signature format isn't supported, our images don't start. Kyverno runs three admission replicas in prod for this reason.
- **To maintain:** cosign and Kyverno versions have to agree on the signature format. cosign v3 writes Sigstore bundles by default. If a Kyverno version can't verify them, signing with `--new-bundle-format=false` produces the classic format.
- **Revisit when:** we run images from a private registry with no internet access (Sigstore public good instance unreachable), or when we want build provenance (SLSA attestations) rather than only a signature.

## Outcome

CI proves both sides. The kind job checks that an unsigned `ghcr.io/charlmex/demo-app` tag is **denied** at admission. Once the demo app's release workflow signed its first image, the tenant deploy check confirmed that Kyverno **admitted** the signed image and pinned it to its digest.

One lesson from the first release: `sigstore/cosign-installer` publishes only exact version tags, with no floating `v4` major tag, so `@v4` failed to resolve. It is now pinned to `v4.1.3`, and Renovate bumps it.
