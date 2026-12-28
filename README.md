<img src="assets/logo.png" alt="Rodinia" width="72" height="72">

# Rodinia for Cursor

Ask about your ads, store sales, email and profit from Cursor. This plugin connects to [Rodinia](https://getrodinia.com)'s hosted [Model Context Protocol](https://modelcontextprotocol.io/) server, which reads the business apps you've connected.

Rodinia can also suggest ad changes, like pausing a campaign or changing a budget. A suggestion never touches your live account until you approve it.

## Before you start

You need:

- A Rodinia account with an active plan or trial. See [pricing](https://getrodinia.com/#pricing-plans).
- At least one app connected in Rodinia, such as Google Ads, Google Analytics, Search Console, Meta Ads, Shopify, Klaviyo or QuickBooks. Which apps you can connect depends on your plan.

## Install

1. In Cursor, open **Customize**, search for **Rodinia** and install it.
2. In Rodinia, open **Connect AI** and make a connector link. Copy it right away, because it's shown once.
3. Your link looks like `https://getrodinia.com/mcp/rdn_...`. Copy only the part after `/mcp/`. That's your connector key.
4. In Cursor's plugin settings, open **Configure** for Rodinia and paste the key into **Rodinia connector key**. On a team plan, an admin may need to do this.

Then ask: **"What's connected to my Rodinia workspace?"**

### Set it up by hand

If you can't set plugin variables, skip the plugin's server and add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rodinia": {
      "url": "https://getrodinia.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:RODINIA_CONNECTOR_KEY}"
      }
    }
  }
}
```

Set `RODINIA_CONNECTOR_KEY` as an environment variable on your computer, then restart Cursor. Never commit your key.

## Things to ask

- "How did my ads do last week compared with the week before?"
- "Compare Google and Meta spend with my Shopify sales this month."
- "Which search terms wasted the most money in the last 30 days?"
- "What was my net profit last month?"
- "Suggest a new budget for my best campaign and show me before anything changes."

## What it can do

| Area | What you get |
| --- | --- |
| Status | Connected apps, accounts in use and changes waiting for approval |
| Ads | Campaign results, search terms and channel comparisons |
| Website | Google Analytics reports and Search Console searches |
| Store and email | Shopify sales and top products, Klaviyo campaign and flow reports |
| Accounting | QuickBooks profit and loss and balance sheet, read-only |
| Changes | Suggested budget, pause and restart changes, and Google Ads negative keywords. All need approval |
| Lab | Tests that measure whether a change helped |

You only see tools for the apps you've connected and your plan includes. The server is the source of truth for tool names.

## What's in this plugin

| File | Purpose |
| --- | --- |
| `.cursor-plugin/plugin.json` | Plugin details and the one setting it needs |
| `mcp.json` | The address of Rodinia's server. Contains no key |
| `skills/rodinia-performance-report` | How to report numbers without double counting sales |
| `skills/rodinia-safe-changes` | How to suggest a change and wait for approval |

The plugin runs no code on your computer. It has no scripts, hooks or binaries.

## Security and privacy

- **Your key works like a password.** Anyone who has it can read that brand's connected data and suggest changes. If your brand allows approval in chat, they could approve changes too. Keep it out of code, screenshots and chat.
- **One key covers one brand.** It can't open your other brands.
- **To cut off access,** delete the link in **Connect AI**. You can also pause all AI access from your Rodinia dashboard.
- **Where data goes:** when you ask a question, the results go from Rodinia to Cursor and the AI model you picked there.
- **Approvals:** new brands approve changes in Rodinia's Approvals tab, outside the chat.

Read the [Privacy Policy](https://getrodinia.com/privacy/) and [Terms](https://getrodinia.com/terms/).

## Fixing problems

| What you see | What to do |
| --- | --- |
| "Missing or revoked connector link" (401) | Check that you pasted only the part starting with `rdn_`, with no spaces. If the link was deleted, make a new one |
| "Doesn't have an active plan" | Start a plan or trial in Rodinia |
| "AI access to this workspace is paused" | Turn AI access back on in your Rodinia dashboard |
| An app's tools are missing | Connect the app in Rodinia, then restart the server in Cursor |
| "Reconnect this platform" | The app's sign-in expired. Reconnect it in Rodinia under **Apps** |

## Help

Email [support@getrodinia.com](mailto:support@getrodinia.com) or visit the [help center](https://getrodinia.com/help/).

## License

The files in this repository are under the [MIT License](LICENSE). The Rodinia name, logo and hosted service aren't covered by it.
