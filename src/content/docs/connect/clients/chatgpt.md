---
title: "ChatGPT"
description: "Membase as a ChatGPT plugin, through the Plugins dialog, with OAuth consent in the browser."
---

Membase as a ChatGPT plugin, through the Plugins dialog, with OAuth consent in the browser.

ChatGPT connects to Membase as a custom MCP server and reads the Memories you switch on for it.

## Before you start

* A ChatGPT account that may add custom MCP servers: account and workspace policies apply to adding and using them.
* A Membase account with at least one Memory that has learned some material.

## Set up

On Membase's Connect page, the **ChatGPT** card on the **AI apps** tab (there until ChatGPT is connected) opens these steps with
the address ready to copy.

1. Open ChatGPT Plugins (`https://chatgpt.com/plugins`) and press **+**. If ChatGPT asks you to enable Developer mode, follow the on-screen instructions.
2. Enter Membase as the name, choose the **public MCP server** connection and paste the complete address, path included: `https://api.app.membase.com/mcp-http`.
3. Choose **OAuth**, accept the trust notice and select **Create**. Leave Client ID and Client Secret empty: ChatGPT registers itself with Membase.
4. The browser opens Membase's consent screen. Choose the access level, the Memories ChatGPT may read and whether it may read **Your profile**, then press **Approve access**. If ChatGPT asked only to read, Read is the only level offered. The last page you should see is ChatGPT's own; if you end up on Membase instead, ChatGPT did not receive the code: retry the connection from ChatGPT.
5. Start a new conversation and add Membase from the tools menu.

Then ask *"List my available Membase Memories."* The plugin's details page lists the tools
ChatGPT discovered; if the list looks stale later, use **Refresh** there and start a new
conversation.

## What it can do

What its access level allows: at Read, search and read (`get_capabilities`,
`search_memories`, `list_memories`, `get_memory`, the document and media reads, and
`list_profile_facts` with **Your profile** on); at Read & write, also add entries and
documents. The full list per level is on
[Any MCP client](/connect/clients/membase-mcp/#what-a-connected-client-sees). It cannot see a
Memory that is not switched on for it, and a tool above its level is not in its tool list.
ChatGPT has no way to send a developer key, so the consent path is the only one.

## Which Memories it uses

An empty list of memories means no Memory is switched on for this connection yet. Switch one on
under **Memories it can use** on ChatGPT's page in Connect, or under **Use in** on the Memory;
the two are the same switch, and off takes effect on the next question.

Two things worth knowing:

* ChatGPT registers itself under the same client name as the Codex CLI. Membase tells them apart and lists them as two apps on Connect; do not be surprised to see both after setting up both.
* The access level and **Your profile** can be changed later on ChatGPT's page in Connect, without setting the plugin up again.

## Remove it

Remove the plugin in ChatGPT, and **Revoke…** on ChatGPT's page in Membase's Connect. ChatGPT may not tell the server when a plugin is removed.

## If something looks wrong

| It says | What it means | Do |
|---|---|---|
| ChatGPT does not let you add a custom MCP server | your account or workspace policy does not allow custom MCP servers, or Developer mode is off | follow ChatGPT's on-screen instructions, or ask your workspace admin |
| the plugin is created but never appears in a chat | it is not added to this conversation | start a new conversation and add Membase from the tools menu |
| *No memories* on ChatGPT's row in Connect | approved, no Memory switched on | switch one on under **Memories it can use** on its page |
| the consent screen never opens | the URL has a typo, or misses the path (a bare domain, `/mcp`) | paste `https://api.app.membase.com/mcp-http` exactly |
| the model answers from nothing about you | **Your profile** is off for ChatGPT | switch **Your profile** on under **Memories it can use** on ChatGPT's page in Connect |
