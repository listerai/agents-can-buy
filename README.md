# Agents Can Buy MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-listerai-agents-can-buy-7c82c80d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-listerai-agents-can-buy-7c82c80d)

Check whether AI agents can shop on a website, what is missing, and how to fix it.

- **Address:** `https://agentscanbuy.com/api/mcp`
- **Type:** Streamable HTTP, hosted. There is nothing to install.
- **Sign-in:** none, and no key
- **Website:** https://agentscanbuy.com
- **Official MCP registry:** `com.agentscanbuy/agents-can-buy`

Agents Can Buy reads a few public pages of an online shop and says whether an AI agent can reach it, read its products, see price and stock, connect to it and start an order. It then gives the steps to fix what is missing, written for the shop's own system: Shopify, WooCommerce, BigCommerce, Magento or Adobe Commerce, Squarespace, Wix, Salesforce Commerce Cloud or custom code.

## Connect

**Claude Code**

```sh
claude mcp add --transport http agents-can-buy https://agentscanbuy.com/api/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "agents-can-buy": { "url": "https://agentscanbuy.com/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "agents-can-buy": { "type": "http", "url": "https://agentscanbuy.com/api/mcp" }
  }
}
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/listerai/agents-can-buy
```

**Claude and ChatGPT on the web:** add a custom connector and paste `https://agentscanbuy.com/api/mcp`.

## Tools

| Tool | What it does |
|---|---|
| `check_site` | Check one shop and get a score, five answers and the list of what is missing |
| `explain_check` | What one check looks for, why it matters and the usual fix |
| `get_fix_steps` | Steps to fix what is missing, for the shop's own system |
| `request_fix` | Ask a person to fix a shop. They reply by email. Sending it orders nothing |

## Things to ask

- Can AI agents buy from allbirds.com?
- What should I fix so ChatGPT can read my WooCommerce shop?
- Explain what the UCP check means.

## Without MCP

Check a shop and get the answer as JSON:

```sh
curl "https://agentscanbuy.com/api/check?site=example-shop.com"
```

- API description: https://agentscanbuy.com/openapi.json
- For language models: https://agentscanbuy.com/llms.txt
- For AI agents: https://agentscanbuy.com/for-agents
- Agent card (A2A): https://agentscanbuy.com/.well-known/agent-card.json

## What is in this repository

The connection details for the hosted server: `server.json` for MCP registries, `gemini-extension.json` for Gemini CLI, and a skill in `skills/`. The server itself runs at https://agentscanbuy.com.

Questions or a mistake to report: open an issue or write to hello@agentscanbuy.com.
