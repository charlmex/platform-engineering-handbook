# Grafana and LLMs: AI-Assisted Observability

**What Grafana's LLM integrations do, how to set each one up, and how to use them without leaking data or handing an AI the keys to production.**

---

## Why this matters

Most time in an incident goes to finding the right question to ask, not to fixing the problem. Which dashboard? Which query? What does this PromQL even do? LLM features in Grafana aim at that gap. They help write and explain queries, summarise what a dashboard shows, and let AI agents read metrics, logs and traces directly.

They can save real time. They also send your observability data to a model, and some of them can change dashboards and alerts. Both points need a decision before you switch anything on.

## Three ways Grafana works with LLMs

| Integration | What it is | Where it runs | Who drives it |
|---|---|---|---|
| **LLM app plugin** | Connects Grafana to an LLM provider, so AI features *inside* Grafana can use it | Self-hosted Grafana or Grafana Cloud | A user in the Grafana UI |
| **Grafana Assistant** | A chat assistant in Grafana that correlates data, builds queries and answers questions | Grafana Cloud. Self-hosted Grafana only through a connection to Grafana Cloud (paid) | A user in the Grafana UI |
| **Grafana MCP server** | Exposes Grafana to *external* AI agents through the Model Context Protocol | Open source, runs next to any Grafana 9.0+ | An AI client such as Claude Desktop, Cursor or VS Code |

Their directions differ. The plugin and the Assistant bring AI **into** Grafana. The MCP server lets an AI agent you already use reach **out to** Grafana.

---

## 1. The LLM app plugin

The plugin is a shared connection to a model provider. Other Grafana features and plugins call it, so you configure the provider once instead of in every plugin.

### Supported providers

- **OpenAI** through Grafana Labs (Grafana Cloud only, nothing to configure)
- **OpenAI API** with your own key
- **OpenAI-compatible APIs**, such as Azure OpenAI
- **Anthropic API**
- **Custom APIs**, such as vLLM, Ollama, LM Studio or LiteLLM, which lets you run the model yourself

### Steps on self-hosted Grafana

The current plugin release (1.2.0) needs **Grafana 13 or later**.

1. **Install the plugin.**
   ```bash
   grafana-cli plugins install grafana-llm-app
   ```
   On Kubernetes with the Grafana Helm chart (or kube-prometheus-stack), add it to the chart's plugin list instead, so it's in Git:
   ```yaml
   grafana:
     plugins:
       - grafana-llm-app
   ```
2. **Enable it.** In Grafana go to **Administration → Plugins and data → Plugins**, open the **LLM** app, and on its **Configuration** tab click **Enable**.
3. **Choose a provider** and enter its API URL and key.
4. **Map the models.** For OpenAI-compatible and custom providers, set the **Base** and **Large** models under **Model settings → Model mappings**. Base is for quick, cheap tasks. Large is for harder ones.
5. **Save** the settings.

Self-hosted Grafana doesn't get the provider built into Grafana Cloud. You bring your own credentials or your own model.

Plugins aren't updated automatically on self-hosted installs. Pin the version in your Helm values and let Renovate (or similar) raise updates as PRs.

### Steps on Grafana Cloud

1. As an Admin, go to **Administration → Plugins and data → Plugins** and open the **LLM** plugin.
2. On the **Configuration** tab, select **Enable OpenAI access via Grafana**.
3. Accept the consent to share limited data with OpenAI. Grafana states the data is used only to provide the features, not for training.
4. Click **Save settings**.

Or pick one of the other providers above to use your own account.

---

## 2. Grafana Assistant

Grafana Assistant is a chat interface inside Grafana. It can find relevant data, build PromQL and LogQL queries, and help customise dashboards. Grafana Cloud also offers AI-assisted root cause analysis and anomaly detection, but those depend on telemetry stored in Grafana Cloud.

**On self-hosted Grafana**, the Assistant is a plugin that connects to a Grafana Cloud stack. Grafana lists it as a paid feature:

```bash
grafana cli plugins install grafana-assistant-app
# restart Grafana, then connect the instance to a Grafana Cloud stack
```

If your logs and metrics can't leave your own infrastructure, the Assistant is probably not an option. The other two integrations are.

---

## 3. The Grafana MCP server

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard for connecting AI agents to tools and data. [mcp-grafana](https://github.com/grafana/mcp-grafana) is Grafana's open source MCP server. Point an AI client at it, and the agent can work with your Grafana directly:

| Area | Examples of what the agent can do |
|---|---|
| Dashboards | Search, summarise, read panel queries, update and patch |
| Data sources | Query Prometheus and Loki, plus Tempo, Elasticsearch, CloudWatch, ClickHouse, InfluxDB and others |
| Alerting and incidents | Read alert rules, Grafana Incident, OnCall schedules and alert groups |
| Other | Annotations, snapshots, rendering panels as images, deep links |

In practice that means asking your AI client "why did error rates on checkout jump at 14:00?" and having it run the PromQL and LogQL itself, then explain what it found with links to the panels.

### Steps

1. **Create a Grafana service account** (**Administration → Users and access → Service accounts**) and a token for it. Give it the **least privilege** it needs (see below).
2. **Configure your MCP client.** For clients that run local servers (Claude Desktop, Cursor, VS Code), the Quick Start uses `uvx`:
   ```json
   {
     "mcpServers": {
       "grafana": {
         "command": "uvx",
         "args": ["mcp-grafana"],
         "env": {
           "GRAFANA_URL": "http://localhost:3000",
           "GRAFANA_SERVICE_ACCOUNT_TOKEN": "<your service account token>"
         }
       }
     }
   }
   ```
   For Grafana Cloud, `GRAFANA_URL` is your stack URL (for example `https://myinstance.grafana.net`). The project also ships a Docker image, binaries and a Helm chart.
3. **Limit what it can do.** Turn off tool categories you don't need with `--disable-<category>` (for example `--disable-oncall`). Some categories are off by default to save the model's context window and are turned on with `--enabled-tools`. Use `--disable-write` to skip the tools that change things (check the README of your version: the docs I read mention this flag only briefly).
4. **Try a read-only question first**, such as "list the dashboards in the Platform folder" or "what's the p95 latency of the demo app over the last hour?". Check the agent's answer against the dashboard.

### Permissions: don't start with Editor

Grafana's docs say the built-in **Editor** role is the easy way to make most tools work. It's also broad: an agent with Editor can change dashboards and alert rules for everyone. Prefer this order:

1. **Viewer plus `--disable-write`** for agents that investigate and explain. That's most uses.
2. **Fine-grained RBAC** (for example `dashboards:read` scoped to one folder) where you need more control. Each MCP tool needs the matching Grafana permission.
3. **Editor** only for a sandbox, or an agent whose changes go through review.

---

## Security and data: questions to answer first

**What leaves your network?** Prompts include queries, metric names, label values and often log lines. Logs can contain user IDs, email addresses, tokens, or in healthcare, patient data. Before you enable a hosted provider, check what your data protection rules allow. For regulated data, use a **self-hosted model** through the custom provider option (vLLM or Ollama inside your own network), or keep LLM features off for those data sources.

**Who can use it?** LLM features cost money per request, and an AI agent with a broad token can do a lot. Give the MCP server its own service account, so its actions are logged under its own name in Grafana's audit trail.

**Where's the key?** Treat the provider API key and the service account token like any other secret. Keep them in your secret store (External Secrets, Vault), never in Git or in a plain values file.

**Can you trust the answer?** An LLM can write a query that looks right but filters the wrong label, or confidently explain a graph it misread. Use AI to get to a hypothesis faster, then check the query and the panel yourself before acting on it, especially during an incident.

---

## Where I'd start on a platform

1. **Start with the MCP server, read-only.** It works with any Grafana 9.0+, needs no plugin in Grafana, and with Viewer plus `--disable-write` it can't break anything. It's the quickest way to see whether AI-assisted investigation actually helps your team.
2. **Add the LLM app plugin** once you know which in-Grafana features you want, with a provider your data rules allow, and install it through Helm values so it's in Git.
3. **Consider the Assistant** if you're on Grafana Cloud or already connected to it, and your data can go there.

That first step is what the bootstrap platform's AI assistant add-on does: mcp-grafana as a Viewer service account with `--disable-write`, called from Open WebUI next to a read-only Kubernetes MCP server, with every tool call logged to Loki. The reasoning is in [ADR-0011](../architecture/decisions/0011-ai-assistant-guardrails.md), the setup in [docs/ai-assistant.md](https://github.com/charlmex/k8s-platform-bootstrap/blob/main/docs/ai-assistant.md).

## Sources

- [LLM app plugin for Grafana](https://grafana.com/grafana/plugins/grafana-llm-app/) and its [installation page](https://grafana.com/grafana/plugins/grafana-llm-app/installation/)
- [Enable LLM features (Grafana Cloud docs)](https://grafana.com/docs/grafana-cloud/ai-tools/llm-plugin/llm-setup/)
- [Grafana MCP server introduction](https://grafana.com/docs/grafana/latest/ai-tools/mcp/introduction/)
- [mcp-grafana on GitHub](https://github.com/grafana/mcp-grafana)
- [Use LLMs and Grafana MCP in Grafana app plugins](https://grafana.com/developers/plugin-tools/how-to-guides/app-plugins/use-llms-and-mcp)
- [AI features in Grafana OSS (CloudRaft)](https://www.cloudraft.io/blog/ai-capabilities-in-grafana-oss)
