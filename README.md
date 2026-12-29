# 2nd Cortex Labs — Organizational Guidebook Templates

> [!IMPORTANT]
> **Template Store Only — Do Not Reference Directly From Any Project**
> Every `<slug>.md` file in this repository is an organization-level **starting-point template** (`kind: template`, `atlas: "<proprietary roadwork system value>"`, `destination: "<proprietary roadwork system value>"`).
> **Never reference this repository or its files directly as a live project guidebook, and never attach it as a project Target or Reference repository.**
> Always copy and tailor templates into your project's own local guidebooks directory (preserving `<slug>.source.md` if tracking upstream changes).

Reusable, organization-wide **Guidebook Templates** (`kind: template`) capturing 2nd Cortex Labs' default starting-point architectures, stacks, vendors, standards, and engineering judgements.

## Available Templates

| Template Slug | Fits Architectures |
|---|---|
| [`cloudflare-workers-d1`](./cloudflare-workers-d1.md) | Edge APIs, operational dashboards, MCP servers, webhooks, lightweight SaaS backends |
| [`railway-containers-tunnels`](./railway-containers-tunnels.md) | Stateful workers, long-running Docker runtimes, persistent-volume services |
| [`secrets-and-zero-trust`](./secrets-and-zero-trust.md) | All web apps, internal platforms, and external client deliverables (Plane A vs. Plane B) |
| [`github-repos-and-git-ops`](./github-repos-and-git-ops.md) | Multi-repo products, 2-Org Ops vs. Target setups, automated Git workflows |
| [`mcp-and-llm-routing`](./mcp-and-llm-routing.md) | StreamableHTTP MCP servers, LLM broker proxies, voice/mobile AI connectors |
| [`node-esm-and-bash-cli`](./node-esm-and-bash-cli.md) | CLI toolkits, automation scripts, zero-dependency Node.js 22+ services |
| [`sqlite-d1-persistence`](./sqlite-d1-persistence.md) | D1 / SQLite web apps, queues, orderbooks, audit logs, encrypted vaults |
| [`ops-dashboards-and-ui`](./ops-dashboards-and-ui.md) | Operational dashboards, internal admin consoles, real-time monitoring UIs |

## Authoring a New Template

Start from [`GUIDEBOOK_TEMPLATE.md`](./GUIDEBOOK_TEMPLATE.md) when adding a new domain or stack template. Keep `kind: template`, `atlas: "<proprietary roadwork system value>"`, and `destination: "<proprietary roadwork system value>"` in the frontmatter.
