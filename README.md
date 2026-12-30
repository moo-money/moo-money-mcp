<img src="assets/moo-money.png" width="80" height="80" alt="Moo Money">

# Moo Money MCP

Compare spending, check your budget, see upcoming bills and review investments with Moo Money. Choose what your AI tool can read and disconnect anytime.

This repository contains the [Gemini CLI extension](gemini-extension.json) and [Grok Build plugin](.cursor-plugin/plugin.json). Moo Money hosts the MCP server.

## Connect

Open **Settings** in Moo Money and select **AI Connections**. Choose your tool and follow its setup instructions. You’ll need an active Moo Money trial or subscription.

### Gemini CLI

Review the extension when prompted during installation.

```sh
gemini extensions install https://github.com/moo-money/moo-money-mcp
```

Restart Gemini CLI and enter `/mcp auth moo-money`.

### Grok Build

If you installed the plugin, select the **moo-money** server. For manual setup, open **Customize**, select **MCP** and add an HTTP server named `moo-money` with this URL.

```text
https://api.moomoney.net/mcp
```

Save and connect with OAuth.

### Approve access

Sign in to Moo Money, confirm the assistant and household, select what to share and choose **Allow access**. Only approve a request you started. Never paste a password, API token or sign-in link into chat.

## Try asking

“How much did I spend last month?”

“How much of my budget have I used this month?”

“Which bills are due this month?”

“Show my last five investment transactions.”

## Privacy and control

Access is read-only, so your AI tool can’t edit records, move money or place trades. Open **AI Connections** to review recent activity, remove permissions or disconnect. Your AI provider may keep data it already received.

For help with your account, [contact Moo Money](https://moomoney.net/contact). Keep financial details and sign-in information out of public issues.

Learn more about [Moo Money MCP](https://moomoney.net/mcp), read our [privacy policy](https://moomoney.net/privacy) or review the [terms of service](https://moomoney.net/terms).
