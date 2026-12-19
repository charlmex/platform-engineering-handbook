# Mapping Platform Controls to IEC 81001-5-1 (and ISO 27001)

**What the security controls in my platform repositories would count for under the health software security lifecycle standard, and where the gaps are.**

Reference implementations: [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap), [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform), [helm-charts](https://github.com/charlmex/helm-charts), [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server), [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab)

---

## Why this page exists

IEC 81001-5-1:2021 (*Health software and health IT systems safety, effectiveness and security, Part 5-1: Security, Activities in the product life cycle*) is the standard medical device and health software manufacturers use to show that security is built into how they develop and maintain software. In the EU it is harmonised under the MDR and IVDR, and regulators and notified bodies expect it. The FDA's premarket cybersecurity guidance asks for much of the same evidence: a secure development framework, threat modelling, an SBOM and a plan for handling vulnerabilities after release.

The standard is based on IEC 62443-4-1 (secure product development for industrial systems) and fits next to IEC 62304 (the software lifecycle) and ISO 14971 (risk management). It does not prescribe tools. It asks for **activities and evidence**: that the manufacturer plans security, designs for it, tests it, releases software with integrity, keeps it patched and handles vulnerabilities.

Most of my platform work is the infrastructure those activities run on: the pipeline, the cluster, the access model and the runtime. That makes it a good test of a useful question:

> If a health software team shipped on this platform, which 81001-5-1 activities would the platform already produce evidence for, and which ones would still be theirs to do?

This page answers that clause by clause, and is honest about the gaps. The repositories are portfolio projects, not a certified product, so none of this is a claim of conformance.

---

## How to read the mapping

| Status | Meaning |
|---|---|
| **Covered** | A control exists in a public repo and CI proves it on every change. |
| **Partial** | Some of the activity is there, but not all the standard asks for, or not enforced yet. |
| **Gap** | Nothing in the repos addresses it yet. Usually a process or document a manufacturer must own. |
| **Product** | Belongs to the manufacturer of the health software itself, not to the platform. Listed so the boundary is clear. |

Clause numbers and titles follow the 2021 edition. A revision is in progress at IEC and ISO, so check the edition before relying on numbering.

---

## Clause 4: General requirements

| Clause | What it asks | Evidence in my repos | Status |
|---|---|---|---|
| 4.1.1 Quality management system | Security activities run inside a QMS (ISO 13485 for devices) | None. These are personal repos. ADRs and PR review are the closest thing to controlled records | **Gap / Product** |
| 4.1.2 Identification of responsibilities | Named roles for security activities | Roles are defined for the *platform* (platform-admins vs team groups in Keycloak, platform-owned vs team-owned AppProjects, [ADR-0003](../architecture/decisions/0003-tenant-isolation-with-argocd-appprojects.md)), not for a product's security process | **Partial** |
| 4.1.4 Security expertise | People doing the work are trained | Not something a repo can show | **Gap** |
| 4.1.5 Software items from third-party suppliers | Assess and control third-party components | Every chart, image and CLI is pinned to a version, and kind node images to a digest. Renovate turns each update into a PR that CI deploys to a real cluster before it can merge. Trivy Operator scans running third-party images | **Partial**: no supplier assessment and no SBOM yet |
| 4.1.6 Continuous improvement | Learn from issues and improve the process | Troubleshooting write-ups and lessons learned in this handbook, for example [deploy the whole platform in CI](../lessons-learned/deploy-the-whole-platform-in-ci.md) | **Partial** |
| 4.1.7 Disclosing security-related issues | A way to receive and disclose vulnerabilities | No `SECURITY.md` or disclosure policy in any repo | **Gap** |
| 4.1.8 Periodic review of security defect management | Review how defects are handled | Not formalised | **Gap** |
| 4.1.9 Accompanying documentation review | Security docs shipped to users are reviewed | READMEs and docs go through PRs | **Partial** |
| 4.2 Security risk management | A security risk management process (see clause 7) | ADRs record trade-offs and what each control blocks, but there is no risk register | **Partial** |
| 4.3 Software item classification (risk transfer) | Classify maintained, supported and required software | Implicit: my own manifests and images are maintained; upstream charts are pinned and scanned; the kind node and cluster are required software | **Partial**: not written down as a classification |

---

## Clause 5: Software development process

| Clause | What it asks | Evidence in my repos | Status |
|---|---|---|---|
| 5.1.1 Activities in the life cycle | Plan which security activities happen when | CI runs the same gates on every PR: render, kubeconform, kube-linter, Kyverno policy unit tests, then a full deploy to kind with smoke tests | **Covered** for the platform |
| 5.1.2 Development environment security | Protect the build and source environment | CI workflows default to `permissions: contents: read`; only the release job gets `packages: write` and `id-token: write`. No long-lived signing key exists ([ADR-0005](../architecture/decisions/0005-keyless-image-signature-verification.md)). No secret is stored in Git ([ADR-0004](../architecture/decisions/0004-secrets-with-external-secrets-operator.md)) | **Partial**: branch protection and action pinning by digest not shown in the repos |
| 5.1.3 / 5.5.1 Secure coding standards | Use and enforce secure coding rules | For infrastructure code: kube-linter with all checks in helm-charts, the Kyverno baseline as policy-as-code. The demo Go app runs `go vet` and `go test -race` | **Partial**: no SAST or secret scanning |
| 5.2.1 Health software security requirements | Written security requirements | Requirements exist as executable policies (non-root, read-only filesystem, signed images, no privileged pods), not as a requirements document | **Partial** |
| 5.2.3 Security risks for required software | Risks from the platform the product depends on | The [layered security guide](cluster-security-trivy-kyverno-rbac.md) and ADR-0009 list what tenants can and can't isolate, and when vcluster or a separate cluster is needed | **Partial** |
| 5.3.1 Defense-in-depth architecture | Layered controls | RBAC (who can ask), Kyverno admission (what may run), Trivy (what became dangerous), NetworkPolicies, Pod Security Standards `restricted` on Snowstorm, SSO at the edge for apps with no login of their own | **Covered** |
| 5.3.2 / 5.4.2 Secure design best practices | Least privilege, secure defaults | ArgoCD `default` project emptied; cluster-scoped kinds allow-listed; team roles can't edit their own guardrails; groups not users; break-glass logins documented ([accessing the platform](https://github.com/charlmex/k8s-platform-bootstrap/blob/main/docs/accessing-the-platform.md)) | **Covered** |
| 5.3.3 / 5.4.4 Security design review | Review designs for security | ADRs with rejected alternatives; every change through a PR | **Partial**: no separate security reviewer |
| 5.4.3 Secure interfaces | Protect external interfaces | Keycloak OIDC for every UI, oauth2-proxy or traefik-forward-auth in front of UIs without login, Snowstorm's REST and FHIR APIs only reachable through authenticated ingress; NetworkPolicy limits Elasticsearch to Snowstorm | **Covered** for the platform; TLS with real certificates is still on the roadmap |
| 5.6 Integration testing | Test the integrated system | The whole platform is deployed to a fresh kind cluster in CI and must reach Synced and Healthy, with real Keycloak logins per role | **Covered** |
| 5.7.1 Security requirements testing | Test that requirements are met | CI proves negative cases: an unsigned `ghcr.io/charlmex` image is refused, policy denials fire, NetworkPolicies are tested both ways in Snowstorm, users get only their roles in ArgoCD, Grafana and Rancher, and the self-service repo tests the RBAC policy | **Covered** |
| 5.7.2 Threat mitigation testing | Test each mitigation against its threat | The negative tests above are threat mitigation tests, but there's no threat model they trace back to | **Partial** |
| 5.7.3 Vulnerability testing | Scan for known vulnerabilities | Trivy Operator scans running workloads continuously; an alert fires for a fixable critical CVE running for over an hour | **Partial**: no image scan gate in CI before release |
| 5.7.4 Penetration testing | Pen test the product | None | **Gap** |
| 5.7.5 Tester / developer independence | Manage conflict of interest | Solo projects: I write and review everything | **Gap** (inherent) |
| 5.8.1 Resolve findings before release | No release with open findings | CI must pass before merge; Kyverno `Deny` policies block non-compliant workloads | **Partial**: three Restricted policies still in `Audit`, by design, until upstream charts comply |
| 5.8.2 Release documentation | Notes, hardening guide, defense-in-depth docs | Chart READMEs and CHANGELOGs in helm-charts; hardening is described in each repo's README | **Partial**: not in the Annex E structure |
| 5.8.3 File integrity | Users can verify what they get | Own images signed with cosign keyless and recorded in Rekor; signature checked by CI and again at admission; admitted images pinned to digest | **Covered** for demo-app; **Gap** for the Snowstorm MCP image and Helm chart packages, which aren't signed yet |
| 5.8.4 Controls for private keys | Protect signing keys | Keyless signing: the identity is the GitHub OIDC token of a workflow on `main` or a tag, so there is no key to leak | **Covered** |
| 5.8.7 Secure decommissioning | Guidance for retiring the software safely | Teardown is `kind delete cluster`; nothing on data deletion or credential revocation | **Gap** |

---

## Clause 6: Software maintenance process

| Clause | What it asks | Evidence in my repos | Status |
|---|---|---|---|
| 6.1.1 Timely delivery of security updates | Plan and deliver updates in time | Renovate runs weekly; tenant image releases become PRs that ship as Argo Rollouts canaries with metric analysis | **Partial**: no stated patch timelines (for example critical CVEs within N days) |
| 6.2.1 Monitoring public incident reports | Watch for new vulnerabilities in what you ship | Trivy Operator re-scans as its database updates; [staying current](../staying-current.md) covers release notes and advisories | **Partial** |
| 6.2.2 Security update verification | Verify updates before release | Every Renovate PR deploys the full platform to kind and runs the smoke tests and the backup-restore drill | **Covered** |
| 6.3.2 / 6.3.3 Update delivery and integrity | Deliver updates with integrity | GitOps: ArgoCD only applies what is in Git; signed images pinned to digest | **Covered** |

---

## Clause 7: Security risk management process

| Clause | What it asks | Evidence in my repos | Status |
|---|---|---|---|
| 7.1.2 Product security context | Intended use, environment, users | Each README describes the intended deployment and its assumptions | **Partial** |
| 7.2 Identify vulnerabilities, threats, impacts | A threat model | None written. Annex C suggests STRIDE or attack trees | **Gap**: the biggest one |
| 7.3 Estimate and evaluate risk | Rate the risks | None | **Gap** |
| 7.4 Control security risks | Choose and implement controls | Plenty of controls, and ADRs say what each blocks, but they don't trace to rated risks | **Partial** |
| 7.5 Monitor effectiveness of risk controls | Check the controls keep working | Platform alerts for Kyverno's fail-closed webhook down, ArgoCD drift, fixable critical CVEs and log pipeline loss; PolicyReports show Audit violations | **Partial**: Alertmanager routes to a `null` receiver until there is a real one |

---

## Clauses 8 and 9: Configuration management and problem resolution

| Clause | What it asks | Evidence in my repos | Status |
|---|---|---|---|
| 8 Configuration management | Identify and control configuration items | Everything is in Git, deployed by ArgoCD; versions pinned; drift alerted; one ApplicationSet per environment ([ADR-0007](../architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md)) | **Covered** |
| 9.2 Receiving vulnerability notifications | Intake for vulnerability reports | No disclosure channel (same gap as 4.1.7) | **Gap** |
| 9.3 to 9.5 Review, analyse, address | Triage and fix | Trivy findings and Renovate PRs, but no documented triage or severity rules | **Partial** |

---

## The gaps, ranked by what they'd take to close

1. **Threat model (7.2, 7.3, 5.7.2).** A STRIDE model of the platform with each Kyverno policy, NetworkPolicy and RBAC rule traced to the threat it mitigates, and each CI negative test traced to a mitigation. This turns existing controls into evidence. Highest value.
2. **SBOM and image scanning in CI (4.1.5, 5.7.3).** Generate a CycloneDX or SPDX SBOM with Syft or Trivy at release, attach it as a cosign attestation, and fail the release on fixable critical CVEs. The FDA requires an SBOM in premarket submissions.
3. **`SECURITY.md` and a vulnerability handling policy (4.1.7, 9).** Where to report, response times, severity rules (CVSS plus exploitability), and patch timelines.
4. **Sign everything I publish (5.8.3).** Extend keyless signing to the Snowstorm MCP image and the Helm chart packages, and verify them at admission.
5. **Enforce the Restricted policies (5.8.1).** Move `require-run-as-non-root`, `require-read-only-root-filesystem` and `restrict-capabilities` from Audit to Deny as the PolicyReports clear.
6. **A real alert receiver (7.5).** Route Alertmanager to a receiver so monitoring of risk controls reaches a person.
7. **SAST and secret scanning (5.5).** CodeQL or Semgrep on the demo app, and gitleaks on every repo.
8. **Decommissioning guide (5.8.7).** Data deletion, backup expiry and credential revocation when a tenant or environment is retired.

Some gaps can't be closed in personal repos: a QMS (4.1.1), independent testers (5.7.5) and penetration testing (5.7.4). Those belong to a manufacturer's organisation.

---

## ISO 27001:2022: the same controls seen from an operator

IEC 81001-5-1 is about the **product's** lifecycle. ISO 27001 is about the **organisation's** information security management system. A hospital or a SaaS health platform operating this stack would map it to Annex A instead. The same evidence carries over:

| ISO 27001:2022 Annex A control | Evidence | Status |
|---|---|---|
| 5.15 Access control, 5.16 Identity management, 5.18 Access rights | Keycloak groups mapped to ArgoCD, Grafana and Rancher roles; realm defined in Git | **Covered** |
| 5.17 Authentication information | Client secrets from the secret store via External Secrets, never in Git; on dev, generated inside OpenBao and readable only through per-consumer policies, with one-hour database logins for tenants ([ADR-0010](../architecture/decisions/0010-openbao-as-the-secret-manager.md)) | **Covered** |
| 8.2 Privileged access rights | No day-to-day cluster-admin; documented break-glass logins | **Partial**: break-glass use isn't logged centrally yet |
| 8.5 Secure authentication | OIDC SSO for every UI | **Partial**: no MFA policy in the realm |
| 8.8 Management of technical vulnerabilities | Trivy Operator, CVE alert, Renovate | **Partial**: no patch SLA |
| 8.9 Configuration management | GitOps, pinned versions, drift alerts | **Covered** |
| 8.13 Information backup | Velero and CloudNativePG Barman backups, restore drill on every PR ([ADR-0006](../architecture/decisions/0006-backups-with-velero-and-a-restore-drill.md)) | **Covered** |
| 8.15 Logging, 8.16 Monitoring activities | Loki and Alloy for logs, Prometheus and Alertmanager; every secret read and refusal in OpenBao's audit log, in Loki | **Partial**: no Kubernetes API audit log shipped, alerts unrouted |
| 8.20 Network security, 8.22 Segregation of networks | NetworkPolicies (Snowstorm), Capsule tenants ([ADR-0009](../architecture/decisions/0009-one-shared-cluster-per-network-with-capsule-tenants.md)) | **Partial**: no default-deny across the platform |
| 8.24 Use of cryptography | Keyless signing, mTLS between CloudNativePG and its backup plugin | **Partial**: real TLS certificates on ingress still to do |
| 8.25 Secure development life cycle, 8.29 Security testing | CI gates and negative tests, as in clause 5 above | **Covered** |
| 8.28 Secure coding | Linting and policy-as-code | **Partial**: no SAST |
| 8.31 Separation of development, test and production | Environments as clusters ([ADR-0007](../architecture/decisions/0007-environments-as-clusters-with-one-applicationset.md)) | **Covered** |
| 8.32 Change management | Every change is a reviewed PR that CI deploys before merge | **Covered** |
| 5.24 to 5.28 Incident management | Troubleshooting write-ups | **Gap**: no incident response process |

---

## What I take from this

- **Platform controls are strong evidence for the technical clauses** (5.3 defense in depth, 5.6 and 5.7.1 testing, 5.8.3 and 5.8.4 integrity and keys, 6.2.2 update verification, 8 configuration management). They come free to every team that ships on the platform, which is the argument for building them into the platform rather than each product.
- **The standard is mostly about process and traceability.** The largest gaps aren't missing tools. They're the threat model, risk evaluation and vulnerability handling process that link controls to risks and make them auditable.
- **Negative tests in CI are underrated evidence.** "An unsigned image is refused" proven on every PR is stronger than a policy document saying images must be signed.

---

## Further reading

- IEC 81001-5-1:2021, and its Annex D mapping to IEC 62443-4-1
- FDA, *Cybersecurity in Medical Devices: Quality System Considerations and Content of Premarket Submissions*
- AAMI TIR57, *Principles for medical device security: risk management*
- MDCG 2019-16, *Guidance on Cybersecurity for medical devices* (EU)
- [Layered cluster security: RBAC, Kyverno and Trivy](cluster-security-trivy-kyverno-rbac.md)
