![Lago](assets/icon.png)

# Lago Billing

Lago is the open-source billing engine for usage-based, subscription and hybrid pricing. This plugin connects Claude to your Lago organization through Lago's hosted MCP server. Ask in plain language to set up pricing, explain an invoice, or review a customer's billing. Claude reads and changes Lago through the MCP tools, so Lago stays the single source of truth.

## What you can ask

- "Set up a plan that charges $0.002 per API call after 10,000 free calls a month." Claude proposes the billable metric, the plan and its charges with a worked example, then creates them after you confirm.
- "Why is invoice LAG-1234-005 higher than last month?" Claude pulls the invoice, its fees, the usage behind them and any credit notes, then explains the difference.
- "Give me a billing overview of customer acme." Claude summarizes subscriptions, current usage, recent invoices and payment status.

Claude asks for your explicit confirmation before any change in Lago: creating, updating, voiding, refunding or deleting. It proves new pricing with an invoice preview, which creates nothing.

## Setup

This plugin works in Claude Code today. Claude chat and Cowork need the Lago connector, which comes with OAuth sign-in on the hosted MCP server.

1. Install it in Claude Code:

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

Self-hosted Lago: this plugin targets Lago Cloud. Run the `ghcr.io/getlago/mcp-server` image as described in the [MCP server docs](https://getlago.com/docs/guide/ai-agents/mcp-server) and add it with `claude mcp add`.

## What this plugin runs, sends and stores

- **No local code.** The plugin is Markdown skills plus an MCP connection. It runs no scripts, hooks or package installs.
- **One network destination.** Requests go only to the MCP URL you chose. Your API key is sent there as an `Authorization: Bearer` header, the same key the Lago REST API uses.
- **Stored settings.** The region URL is stored in your Claude Code settings. The API key is marked sensitive and stored in Claude Code's credential store: the macOS Keychain, or `~/.claude/.credentials.json` where no keychain is available.
- **Rate limits.** The hosted MCP allows 5 requests per second per organization, or 1 per second for self-serve sandboxes.

Docs: [Lago MCP server](https://getlago.com/docs/guide/ai-agents/mcp-server). Issues: [getlago/lago-plugin](https://github.com/getlago/lago-plugin/issues).
