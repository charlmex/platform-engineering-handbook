# ADR-0011: An AI assistant on the platform, read-only, with a human approving every change

| | |
|---|---|
| **Status** | Accepted. Builds on [ADR-0002](0002-keycloak-realm-design.md) (one realm, groups decide roles), [ADR-0008](0008-rancher-for-cluster-access-next-to-argocd.md) (opt-in add-ons) and [ADR-0010](0010-openbao-as-the-secret-manager.md) (secrets from OpenBao) |
| **Date** | 2026-12-20 |
| **Area** | Architecture / Security / Developer experience |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `base/ai/`, `values/open-webui.yaml`, `values/grafana-mcp.yaml`, the `ai-config`, `kubernetes-mcp`, `grafana-mcp` and `open-webui` components in `platform/values.yaml`, the `ai` CI job, [docs/ai-assistant.md](https://github.com/charlmex/k8s-platform-bootstrap/blob/main/docs/ai-assistant.md) |

## Context

Most of the time in an incident goes to finding the right question to ask: which namespace, which pod, which dashboard, which PromQL. The answers are all on the platform already, in the Kubernetes API, in Prometheus and Loki, and in the team's documentation. People who don't live in `kubectl` and PromQL every day spend the longest getting to them.

Language models are now good at exactly that step, if they can run the queries themselves instead of guessing. The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is the standard way to give them tools, and the tools this platform runs already have MCP servers: [kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server), Grafana's [mcp-grafana](https://github.com/grafana/mcp-grafana), and Outline's built-in `/mcp` endpoint. My [Snowstorm chart](https://github.com/charlmex/helm-charts/tree/main/charts/snowstorm) already ships one for SNOMED CT, and the [Snowstorm LLM lab](https://github.com/charlmex/Snowstorm-Terminology-Server/blob/main/docs/llm-local-lab.md) showed the pattern working: a chat UI (Open WebUI), a model, and the model calling tools that query a real system.

The same pattern pointed at a platform is also how things go wrong. A model with a cluster-admin kubeconfig is one confident misreading away from deleting the wrong namespace. A model that can read Secrets can repeat them in a chat. And every tool result becomes part of a prompt sent to whoever runs the model. On a platform that hosts healthcare workloads, a log line can hold a patient identifier.

This repo is a dev platform on kind, but the decision is written for the production version of it.

## Problem

How do we give the platform's users an assistant that can investigate the cluster, the metrics and logs, and the team's docs, without giving a model the ability to change anything, read credentials, or send regulated data somewhere it shouldn't go?

## Options considered

### Option A: No assistant. People use their own AI tools on their laptops

- How it works: engineers run Claude Desktop, Cursor or similar with whatever MCP servers they set up, using their own kubeconfig.
- Pros: nothing for the platform team to run.
- Cons: the model gets the engineer's own credentials, often admin. Nobody knows which tools are connected, which model the data goes to, or what was asked. This is what happens by default when nobody decides, which is the reason to decide.

### Option B: A separate "AI platform" repo with its own stack

- How it works: a new project with its own cluster, Grafana, Keycloak and so on, built to show off the assistant.
- Pros: a clean showcase.
- Cons: it would rebuild the systems it's meant to help with, and talk to copies of them instead of the real ones. The guard rails (SSO, secrets, NetworkPolicies, audit) are the interesting part, and they already exist in the bootstrap repo.

### Option C: An add-on in the bootstrap platform, with full access and a "confirm before acting" prompt

- How it works: MCP servers with write tools, and the chat asks the user to confirm each change.
- Pros: the assistant can fix things, not only find them.
- Cons: a confirmation dialog in a chat is not a review. People click yes. The change bypasses git, so ArgoCD reverts it (self-heal) or, worse, it sticks as drift that nobody can trace back to a PR. And the MCP servers' own docs call their read-only and confirmation settings "best-effort guardrails": the identity's permissions are what counts.

### Option D: An add-on in the bootstrap platform, read-only by construction, changes through git

- How it works: Open WebUI behind the platform's Keycloak login. MCP servers that run with identities that can only read, and that don't even register write tools. The assistant explains and proposes a fix; a person makes it as a PR, and ArgoCD applies it like any other change.
- Pros: reuses the platform's identity, secrets, network policy and logging. The worst a misbehaving model can do is read something it's allowed to read.
- Cons: the assistant can't "just fix it". Someone has to turn its suggestion into a PR.

## Decision

Option D, as an opt-in add-on (`AI=1`, like Rancher), with five rules:

1. **Read-only by construction, not by configuration.** Each MCP server runs as an identity that can only read: its own ClusterRole for Kubernetes (`get`, `list`, `watch` on an explicit list of kinds), a Viewer service account in Grafana, a read-scoped API key for Outline. The servers' own switches (`read_only`, `--disable-write`) are a second fence that keeps write tools out of the model's sight, not the control we rely on.
2. **No credentials in reach.** The Kubernetes identity can't read Secrets, exec into pods, port-forward or use the node proxy. Secrets and RBAC objects are also denied in the MCP server's client. Every key the add-on needs (OIDC client, session key, provider key, Grafana caller token) comes from OpenBao through External Secrets.
3. **A human approves every change, in git.** There is no write path from the assistant to the platform. It may draft a manifest or a diff; a person opens the PR, CI tests it, a reviewer approves it, ArgoCD applies it. The same path as every other change.
4. **Every tool call is logged where the platform's logs already go.** Open WebUI's audit log records who sent each message (metadata only, not the text); each MCP server logs each tool call with its arguments. All of it is stdout, so Alloy ships it to Loki.
5. **No patient data to an external model.** The model is chosen by what may leave the network, not by benchmark. Hosted models only see platform metadata. Where tools can return personal or patient data (logs, documents), the model runs inside the network (vLLM, Ollama), or the tools that return that data are switched off.

The add-on stays generic: Kubernetes, Grafana and Outline are tools every platform team has. Domain servers like Snowstorm's plug in the same way (one entry in the connection list, a NetworkPolicy label), but live in their own repos.

## Why

**The identity is the guard rail.** kubernetes-mcp-server's documentation says it plainly: `read_only`, `denied_resources` and tool filters "do not change the cluster permissions of the identity the server authenticates as". So the ClusterRole is the decision, written as an explicit list rather than the built-in `view` role. `view` is aggregated, and any CRD that adds itself to it would quietly widen what the assistant can read. The explicit list grows only in a PR. The same logic puts Grafana at Viewer even though `--disable-write` already hides the write tools, and makes the Grafana token's role something a Job resets to Viewer on every sync.

**Two fences are better than one, for a different reason each.** The identity limits what can happen. Unregistering tools limits what the model is offered, which matters because a model that is shown a `delete` tool will sometimes try it, and each failed attempt costs a turn and confuses the conversation. Fewer tools also means fewer tokens in every request.

**Why not let it apply changes with a confirmation.** The platform's whole design is that git is the record of what runs (ADR-0001, ADR-0007). A change made through a chat is a change made outside git: ArgoCD's self-heal undoes it, or it lingers as drift with no PR to explain it. And a confirmation click in a chat isn't the review a PR gets, with CI deploying the change to kind first. The assistant is most useful at the part people are slowest at, finding what's wrong and saying what to change. Writing that change as a PR is a small cost for keeping one deploy path.

**The network decides who can reach the tools.** The MCP servers trust whoever connects to them; that's how MCP over HTTP works without an OAuth setup in front. So a NetworkPolicy lets only Open WebUI's pod connect, the Grafana server additionally wants a bearer token only Open WebUI has, and Open WebUI itself sits behind Keycloak with roles from groups. A tenant's pod on the same cluster gets no connection at all. CI proves it.

**Configuration from git, not from the admin panel.** Open WebUI by default copies its environment into its database on first start and ignores the environment after that. Turned off (`ENABLE_PERSISTENT_CONFIG=False`), which tools exist, who may use them and which model is called are all in a reviewed file. Users can't add their own tools or connections.

**What leaves the network is the real decision.** Everything a tool returns becomes prompt text sent to the model provider. For pod names and CPU graphs that's acceptable with most providers' terms. For a log line from a clinical application it may not be: in the EU that's health data under GDPR Article 9, and for medical device software it falls under the manufacturer's own security and privacy obligations ([IEC 81001-5-1 mapping](../../security/iec-81001-5-1-control-mapping.md)). The add-on takes any OpenAI-compatible endpoint, so the same configuration points at a hosted API for platform metadata or at a model served inside the network for everything else. Which one is a per-environment decision, recorded where the base URL is set.

**Audit where people already look.** A separate audit store for the assistant would be one more thing nobody checks. Loki already has every pod's logs and Grafana already has the login. Open WebUI's audit level is `METADATA`: the user, the path and the time, not the message, so the audit log doesn't become a second copy of every prompt. The tool calls themselves, which are the actions that matter, are logged in full by the MCP servers.

**An add-on, not a default.** Open WebUI needs about 1 GB, and the assistant is useless without a model, which costs money or a GPU. Following ADR-0008, it runs only on clusters labelled for it, with its own CI job so the default platform and its CI don't get heavier.

## Consequences

- **Easier:** anyone with a platform login can ask "why is this app Degraded?" or "what did error rates do after the 14:00 deploy?" and get an answer built from live data, with the queries shown. The guard rails are tested on every PR: Keycloak roles, read-only tool lists, Secrets refused, the Grafana account's role, logged calls, and the NetworkPolicy.
- **Harder or riskier:**
  - **The servers act as themselves, not as the person.** A developer can read through the assistant what the assistant's identity can read, which is more than ArgoCD's read-only role shows them (all of it read-only, no Secrets). Passing the person's own identity through needs the API server to trust Keycloak tokens (and Grafana's on-behalf-of tokens). Until then, "who asked" is reconstructed from the Open WebUI audit entry next to the tool call.
  - **Prompt injection through tool results.** A pod log or a document can contain text written to steer the model. With read-only tools the worst outcome is a misleading answer, not an action, which is one more reason rule 1 matters. Answers are a starting point; the person checks the query before acting.
  - **Open WebUI quirks.** It runs non-root with every capability dropped (Pod Security `restricted` in its namespace), but it rewrites its static files at startup, so its root filesystem stays writable. It makes the first user ever to log in an admin regardless of groups, so a new cluster's first login should be a platform admin.
  - **Egress is open.** Plain NetworkPolicy can't restrict by hostname, so Open WebUI can reach any address. On Cilium, an FQDN policy should limit it to the model endpoint, Outline and Keycloak.
- **To maintain:** the ClusterRole's list of kinds as the platform grows; the chart and image pins (Renovate covers both); the list of disabled Grafana tool categories when mcp-grafana adds new ones.
- **Revisit when:** the API server trusts Keycloak (then switch the Kubernetes server to pass the user's token through, so each person sees only what they may see); a team asks for write actions (then the answer is an agent that opens PRs, reviewed like any other, never direct apply); or a model inside the network becomes good enough at tool use that hosted models aren't needed at all.

## Outcome (fill in later)

To fill in after the assistant has been used in real incidents: did it shorten the time to find the cause? Which tools did people use, and which never? Did anyone hit a case where read-only stopped them from doing something they needed?

**First evidence (December 2026, dev cluster).** Asked "are any pods not running or restarting often?" on an overloaded laptop cluster, Claude Opus 5.5 listed pods and events through the Kubernetes server, was refused the node's stats (the ClusterRole leaves out `nodes/proxy`), switched to Prometheus through the Grafana server, and traced a dozen restarting pods, Keycloak and Kyverno among them, to one CPU-starved node. It said what it couldn't confirm and what to do, and changed nothing. The refusal and the fallback are the guard rails working as decided above: a read-only identity narrows what the model sees without stopping it from being useful. Screenshots: [What it looks like](https://github.com/charlmex/k8s-platform-bootstrap/blob/main/docs/ai-assistant.md#what-it-looks-like) in k8s-platform-bootstrap.
