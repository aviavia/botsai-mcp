# BotsAI MCP Server

Build AI chatbots for any business straight from Claude, ChatGPT, Cursor or any MCP client. Give it a website or some facts; it returns a working chatbot for the business's website (one line of code), WhatsApp and Telegram. Signed in, it also writes the bot a website on the owner's own domain and sends every lead to their CRM.

Guide with example prompts: https://botsai.app/build-with-ai/

**Endpoint:** `https://botsai.app/mcp` (remote, Streamable HTTP, no install, no API key)

**Nothing to install, no code runs on your machine.** What the server can reach, and how tokens, leads and webhooks are protected: [SECURITY.md](SECURITY.md).

**Sign-in is optional.** Building a bot needs no account: each bot gets an edit key. Sign in to BotsAI (OAuth, when your app asks) to manage all your bots without edit keys.

## Connect

**Claude Code**
```bash
claude mcp add --transport http botsai https://botsai.app/mcp
```

**Cursor:** [one-click install](https://cursor.com/en/install-mcp?name=botsai&config=eyJ1cmwiOiJodHRwczovL2JvdHNhaS5hcHAvbWNwIn0%3D), or the Cursor plugin in this repo (`.cursor-plugin/`, with a skill that guides the agent).

**Windsurf / VS Code / other clients** (`mcp.json`):
```json
{
  "mcpServers": {
    "botsai": { "url": "https://botsai.app/mcp" }
  }
}
```

**Claude.ai / Claude Desktop:** Settings → Connectors → Add custom connector → `https://botsai.app/mcp`

## Tools (27)

| Tool | What it does |
|---|---|
| `create_bot` | Creates a chatbot for a business. If given a website, it reads it and answers from it. Returns the bot id, edit key, website code and a link to try it. |
| `add_knowledge` | Adds more knowledge: another web page, or text (prices, FAQ, policies). |
| `replace_knowledge` | Replaces one knowledge source with new text or a page, or re-reads a website that changed. |
| `remove_knowledge` | Removes one knowledge source. |
| `update_bot` | Changes name, welcome message, buttons, color, instructions, language. |
| `chat_with_bot` | Sends a test message to the bot and returns its answer. |
| `get_bot` | Shows the bot's settings and what it knows. |
| `list_conversations` | Reads recent visitor conversations and the leads (phones/emails) collected. |
| `get_install_instructions` | Install steps for WordPress, Wix, Shopify, GoHighLevel, Webflow, Squarespace or plain HTML. |
| `connect_telegram` | Connects the bot to a Telegram bot (token from @BotFather). |
| `connect_whatsapp` | Connects the bot to the owner's own WhatsApp line from Whapi.Cloud (paid plans). |
| `disconnect_telegram` / `disconnect_whatsapp` | Stops the bot answering on that channel. |
| `create_website` | Makes a one-page website for the bot, written from what it knows, with its chat built in (signed in). |
| `update_website` / `list_websites` | Changes the website's texts, template, colors or address / lists your websites. |
| `publish_website` | Puts it online; if the $5/month add-on isn't paid, returns a payment link for the owner. |
| `connect_domain` / `check_domain` / `disconnect_domain` | Puts the website on the owner's own domain (returns the DNS records). |
| `add_webhook` / `test_webhook` / `list_webhooks` / `remove_webhook` | Sends every new lead to a CRM, Zapier, Make or n8n (paid plans). |
| `get_plans` | Plans and prices. |
| `list_my_bots` | Your bots and their usage (signed in). |
| `delete_bot` | Deletes a bot for good, after the user confirms. |

## Try it

> "Build a chatbot for danasbakery.com that collects phone numbers for cake orders, and give me the code for WordPress."

## Plans

Free: 2 bots, 100 replies/month each. Paid from $19/month. See https://botsai.app/pricing/

## Links

- Website: https://botsai.app
- For AI agents: https://botsai.app/llms.txt
- Terms: https://botsai.app/terms.html · Privacy: https://botsai.app/privacy.html
- Support: support@botsai.app

## License

The files in this repository are MIT licensed (see `LICENSE`). Using the BotsAI service at botsai.app is subject to its [Terms of Use](https://botsai.app/terms.html).
