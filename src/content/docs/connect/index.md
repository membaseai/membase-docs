---
title: "Connect your AI"
description: "Connect an AI app over MCP and approve it in the browser, or give an AI that runs commands a developer key and the skill. Then follow your client\u2019s setup guide."
---

Connect an AI app over MCP and approve it in the browser, or give an AI that runs commands a developer key and the skill. Then follow your client’s setup guide.

Connect an AI you already use to your Membase memory. You need a Memory with material it
has learned; start with the [app quickstart](/use/getting-started/quickstart/)
if you have not made one yet.

Choose a connection method, follow your client's guide, then ask a question about a known
fact in your Memory to verify the result.

## Two ways in

![An AI app connects over MCP and is given an access level on the consent screen; an AI that runs commands, or your code, uses a developer key at the key's level; both are changed on Connect](/images/figures/two-ways-in.svg)

| | For | How it authenticates | What it gets |
|---|---|---|---|
| **MCP with consent** | an AI app the person uses: Claude, ChatGPT, Cursor, Codex, Grok, Kimi Code, VS Code, Devin Desktop (formerly Windsurf)… | the app discovers OAuth, the browser opens Membase's consent screen, and the person picks the access level, the Memories, the profile and the expiry | the tools of the level approved: Read, Read & write or Full. An app that asked only to read can be approved at Read only |
| **Skill with a developer key** | an AI that reads pages and runs commands: Claude Code, Codex, Cursor's agent, Kimi Code | a developer key the person created | the key's access level, up to Full |

Both are the same kind of connection. The account owner can change or revoke either one
from the **Connect** page, and the change applies on the credential's next call.
[Access control](/connect/manage-access/access-control/) has the rules.

### MCP server address

Paste this into your client’s remote MCP setup:

```text
https://api.app.membase.com/mcp-http
```

The transport is Streamable HTTP. Supported clients open a browser for consent; the
[client guides](#the-pages) show their setup steps. Some clients also accept a developer
key in an Authorization header, with the permissions of that key. When your account has
exactly one Memory, Connect shows the address with that Memory's id added to the end; it
works the same way.

### The skill, in one sentence

Tell the AI:

> Install Membase from https://app.membase.com/skill using key mbk_…

That address is the skill's `SKILL.md` with an install preamble. The AI fetches the folder,
keeps the key as `MEMBASE_API_KEY` and calls the REST API with it. On Connect's
**Developer keys** tab, **Use a key** › **Skill** › **Create key** writes the sentence for
you, key included. An AI that already has Membase MCP tools uses those and keeps the skill
for its rules.

## The pages

Every client page has the same shape: before you start, set up, with a developer key, what it
can do, which Memories it uses, remove it, and what to do when something looks wrong.

| Page | For |
|---|---|
| [ChatGPT](/connect/clients/chatgpt/) | ChatGPT Plugins (account and workspace policies apply), then Membase from the tools menu in a new conversation |
| [Claude](/connect/clients/claude/) | the custom connector on claude.ai and the desktop app |
| [Claude Code](/connect/clients/claude-code/) | `claude mcp add`, a key in the header, the skill |
| [Cursor](/connect/clients/cursor/) | **Add to Cursor**, or `mcp.json`, project or global |
| [Codex](/connect/clients/codex/) | `codex mcp add`, `config.toml`, the ChatGPT desktop app, the IDE extension |
| [Grok](/connect/clients/grok/) | a custom connector on grok.com; no setup card of its own, listed under **AI apps** after consent |
| [Kimi Code](/connect/clients/kimi-code/) | `mcp.json` and `/mcp-config`; no setup card of its own, listed under **AI apps** after consent |
| [Any MCP client](/connect/clients/membase-mcp/) | the server itself: discovery, the header alternative, what `tools/list` shows, the ready-made config files, VS Code, Windsurf, Devin and every client without a page |
| [Access control](/connect/manage-access/access-control/) | levels, reach, the profile switch, confirmation, revocation |
| [Troubleshooting](/connect/manage-access/troubleshooting/) | every word and status a client can show, and what to do |

## What connecting looks like

1. On Connect's **AI apps** tab, the person picks the app's card. A step-by-step guide opens with the address and the command or settings page to use. Or they paste the URL into the app, or run the app's `mcp add` command.
2. The app answers with a browser window: Membase's consent screen, *"… wants to connect"*. It offers the same choices as **Create key**: **Access**, **Memory access** (with **All your memories, including new ones** and **Your profile**), **Writes go to** when it may write to more than one Memory, and **Expires**; **Deny** refuses.
3. The person presses **Approve access**. The open guide turns green: *"… connected"*, with what it can read and its level. The app is listed in the **AI apps** table on Connect, and its name opens its page. An app without a setup card (Grok, Kimi Code, any other MCP client) is listed there too, under the name it registered.
4. In a chat, the person asks *"List my available Membase Memories."* Check that it names the Memory you granted. Then ask about a specific fact from its
   material and check the answer. An empty list means no Memory is switched on for this connection yet.

Connecting is the account's, once. Which Memories an app uses can change at any time: the
switch under **Memories it can use** on the app's page and the switch on the Memory's
**Use in** card are the same switch.
The Connect page itself, tab by tab, is on [Connect](/use/manage-your-memory/connect/) in
the user guide.

## Related tasks

- To import conversations into memory, use the [browser extension](/use/bring-your-material-in/browser-extension/).
- To talk to your Membase assistant from Telegram, with your own bot, see [Telegram](/use/use-your-assistant/telegram/).
- To build your own integration, use the [API quickstart](/build/getting-started/api-quickstart/).
