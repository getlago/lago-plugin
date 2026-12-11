![Lago](assets/icon.png)

# Lago

Lago is the open-source billing engine for usage-based, subscription and hybrid pricing. This plugin connects Claude to your Lago organization through Lago's hosted MCP server. Ask in plain language to set up pricing, explain an invoice, or review a customer's billing. Claude reads and changes Lago through the MCP tools, so Lago stays the single source of truth.

## What you can ask

- "Set up a plan that charges $0.002 per API call after 10,000 free calls a month." Claude creates the billable metric, the plan and its charges, then shows you the result before anything else.
- "Why is invoice LAG-1234-005 higher than last month?" Claude pulls the invoice, its fees, the usage behind them and any credit notes, then explains the difference.
- "Give me a billing overview of customer acme." Claude summarizes subscriptions, current usage, recent invoices and payment status.

Claude asks for your explicit confirmation before any change in Lago: creating, updating, voiding, refunding or deleting.

## Setup

1. Install **Lago** from the Claude directory, or in Claude Code:

   ```text
   /plugin marketplace add getlago/lago-plugin
   /plugin install lago-billing@lago-plugins
   ```

2. Choose your region. The hosted MCP URL depends on where your Lago Cloud organization lives:

   | Region | MCP URL |
   | --- | --- |
   | US (default) | `https://mcp.getlago.com/mcp` |
   | EU | `https://mcp.eu.getlago.com/mcp` |

3. Paste your Lago API key when asked. Find it in the Lago app under Developers, then API keys. Start with a sandbox organization's key if you want to try things safely.

Self-hosted Lago: run the `ghcr.io/getlago/mcp-server` image next to your instance and set the MCP URL to it.

## What this plugin runs, sends and stores

- **No local code.** The plugin is Markdown skills plus an MCP connection. It runs no scripts, hooks or package installs.
- **One network destination.** Requests go only to the MCP URL you chose. Your API key is sent there as an `Authorization: Bearer` header, the same key the Lago REST API uses.
- **Stored settings.** The region URL and the API key are stored in your Claude settings. The key is marked sensitive and kept in secure storage where the app supports it.
- **Rate limits.** The hosted MCP allows 5 requests per second per organization, or 1 per second for self-serve sandboxes.

Docs: [Lago MCP server](https://getlago.com/docs/guide/ai-agents/mcp-server). Issues: [getlago/lago-plugin](https://github.com/getlago/lago-plugin/issues).
