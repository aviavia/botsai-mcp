---
name: botsai
description: Build, test, install and manage an AI customer-service chatbot for a business with BotsAI. Use this skill when a user asks for a chatbot, a website chat, a support or lead-collecting bot, a Telegram bot for their business, or wants to see their bot's conversations and leads.
---

# BotsAI

BotsAI builds a chatbot that answers a business's customers from the business's own website and documents. Use the BotsAI MCP tools; never write chatbot code by hand.

## Build a bot

1. Ask for the business website (or the key facts if there is none), what the bot should do (answer questions, collect leads, send people to booking, recommend products, support customers) and the owner's email.
2. Before sending the email, show the Terms of Use (https://botsai.app/terms.html) and Privacy Policy (https://botsai.app/privacy.html) and get the user's agreement; then call `create_bot` with `accept_terms: true`. The email unlocks 100 free replies a month and sends the owner the website code.
3. Try the bot with `chat_with_bot`, using two or three questions a real customer would ask. If an answer is missing, add it with `add_knowledge` and try again. If an answer is outdated, `get_bot` lists the knowledge: fix it with `replace_knowledge`, or drop it with `remove_knowledge`.
4. Call `get_install_instructions` for the user's website platform and show the one line of code with the steps.

If the user is not signed in, `create_bot` returns an `edit_key`: give it to the user, tell them to keep it private, and pass it to later tools.

## A website and leads to a CRM (signed in)

1. `create_website` for the bot: a one-page site written from what the bot knows, with its chat built in. Show the owner the texts and change anything with `update_website` (texts, template, colors, address).
2. `publish_website`. If it isn't paid yet ($5/month per website), you get a PayPal link: give it to the owner to open themselves, never pay for them, then call `publish_website` again.
3. Own domain: `connect_domain` returns the DNS record(s) the owner adds where they bought the domain; `check_domain` shows when it's connected.
4. Leads to their CRM (paid plans): `add_webhook` with the CRM's inbound webhook address (GoHighLevel, a Zapier/Make/n8n hook, or their own system), then `test_webhook`. Show the signing secret once and keep it out of summaries.

## Manage bots

- `list_my_bots` (signed in) or `get_bot` to see a bot.
- `update_bot` to change its goals, tone, language, facts, welcome message or colours.
- `list_conversations` to show what customers asked and the leads they left.
- `connect_telegram` with the token from @BotFather; `connect_whatsapp` explains the WhatsApp setup; `disconnect_telegram` / `disconnect_whatsapp` stop a channel.
- `get_plans` for prices; `delete_bot` only when the user clearly asks to delete.

## Rules

- Bots answer only from the business's own content. Don't promise answers the content doesn't support; add the facts instead.
- Install code goes on the user's own website. Never place a bot on a site the user doesn't own or manage.
- Keep edit keys, Telegram and WhatsApp tokens and webhook secrets out of summaries and shared text.
- Only write reviews on a website that the owner gave you; never invent them.
