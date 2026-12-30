<img src="assets/moo-money.png" width="80" height="80" alt="Moo Money">

# Moo Money MCP

Ask your assistant about spending, budgets, recurring payments and investments in your Moo Money household. The [Moo Money MCP server](https://moomoney.net/mcp) gives your assistant read-only access to the information you choose.

This repository contains the [Gemini CLI extension](gemini-extension.json) and [Grok Build plugin](.cursor-plugin/plugin.json). Moo Money hosts the server, so you don’t need to run any code locally.

## Connect

With an active trial or subscription, open **Settings** and select **AI Connections** to check which assistants are available. Choose one setup method below.

### Gemini CLI

Review the extension when prompted during installation.

```sh
gemini extensions install https://github.com/moo-money/moo-money-mcp
```

Restart Gemini CLI and enter `/mcp auth moo-money`.

### Grok Build

If you installed the plugin, select its **moo-money** server. To set it up manually instead, open **Customize** and select **MCP**. Add an HTTP server named `moo-money` with this URL.

```text
https://api.moomoney.net/mcp
```

Save and connect with OAuth.

### Approve access

Sign in to Moo Money, confirm the assistant and household, select what to share and choose **Allow access**. Only approve a request you started. Never paste a password, API token or sign-in link into chat.

## Try asking

“How much did we spend on groceries last month?”

“Which recurring payments are due this month?”

“Show my last five investment transactions.”

## Privacy and control

Your assistant can read data within the permissions you grant. It cannot edit records, transfer money or place trades. Open **AI Connections** to review activity, remove permissions or disconnect. Your assistant provider may retain data it already received.

For help with your account, [contact Moo Money](https://moomoney.net/contact). Keep financial details and sign-in information out of public issues.

Learn more about [Moo Money MCP](https://moomoney.net/mcp), read our [privacy policy](https://moomoney.net/privacy) or review the [terms of service](https://moomoney.net/terms).
