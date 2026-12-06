# rheoStream Plugin

Connects [Antigravity](https://antigravity.google) and Claude Code to your [rheoStream](https://rheo.stream) workspace at [https://mcp.rheo.stream](https://mcp.rheo.stream): isolated Postgres workspaces with active work tracking (**Current**), opportunity pipelines and proposal drafting (**Leads**), durable hybrid memory (**Recallatron**), and shared contact records (**Relationships**).

## Install

You need a workspace MCP token from your rheoStream instance (starts with `rheo_mcp_`).

### Google Antigravity

Once listed in the Antigravity Marketplace, open **Customizations > Marketplace**, search for **rheoStream**, click **Add**, and enter your `rheo_mcp_` token when prompted. From a terminal:

```bash
agy plugin install rheostream@antigravity-plugins-partners
```

Or install directly from GitHub:

```bash
agy plugin install https://github.com/rheos/rheostream-plugin
```

When you toggle **rheoStream** on under **Customizations > Installed** (or `/plugin` in the CLI), Antigravity prompts for `RHEOSTREAM_MCP_TOKEN` and sends it only to `https://mcp.rheo.stream`.

### Claude Code

In Claude Code, run:

```text
/plugin marketplace add rheos/rheostream-plugin
/plugin install rheostream@rheostream
```

Or from a terminal:

```bash
claude plugin marketplace add rheos/rheostream-plugin
claude plugin install rheostream@rheostream
```

then start `claude` and run `/plugin configure rheostream@rheostream` to paste your `rheo_mcp_` token, and restart Claude Code.

## Included components

- **MCP server (`https://mcp.rheo.stream`)**: Stateless Streamable HTTP connection (`mcp_config.json` for Antigravity, `.mcp.json` for Claude Code) authenticated via your workspace `rheo_mcp_` bearer token.
- **Skill (`skills/rheostream/SKILL.md`)**: Guides the agent through the 5-tool catalog facade (`operations_catalog`, `operations_describe`, `operations_call`, `operations_get`, `operations_list`), module conventions across **Current**, **Recallatron**, **Leads**, and **Relationships**, `approval_required` gates, and `record_stale` optimistic concurrency.

## Starter prompts

- "Show a summary of open, woke, and overdue work items in Current"
- "Search Recallatron memories for past architecture decisions on this topic"
- "List open Leads opportunities with follow-ups due this week"

## Development and checks

```bash
npm test
npm run check
claude plugin validate . --strict
claude plugin validate .claude-plugin/plugin.json --strict
```

## License

MIT. See [LICENSE](./LICENSE).
