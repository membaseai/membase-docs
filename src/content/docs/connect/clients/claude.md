---
title: "Claude"
description: "Membase in Claude on the web and the desktop app, as a custom connector, with OAuth consent in the browser or a developer key in a request header."
---

Membase in Claude on the web and the desktop app, as a custom connector, with OAuth consent in the browser or a developer key in a request header.

Claude (claude.ai and the desktop app) takes Membase as a **custom connector** and reads the
Memories you switch on for it. For Claude Code, the command-line agent, see
[Claude Code](/connect/clients/claude-code/).

## Before you start

* A Claude plan with custom connectors: Free, Pro, Max, Ultra, Team or Enterprise. A Free account can add one custom connector. On Team and Enterprise an Owner or Primary Owner (on Enterprise, also a custom role with Manage access to Libraries) first adds Membase under **Organization settings → Connectors → Add → Custom → Web** using the MCP address; members then open **Customize → Connectors**, find Membase and select **Connect** to authorize their own account.
* A Membase account with at least one Memory that has learned some material.

## Set up

On Membase's Connect page, the **Claude** card on the **AI apps** tab (there until Claude is connected) opens these steps with
the address ready to copy.

1. Open **Customize → Connectors** (`claude.ai/customize/connectors`), press **+ Add** and choose **Add custom connector**.
2. Name it Membase, paste the address, `https://api.app.membase.com/mcp-http`, and select **Continue**. Keep the sign-in settings Claude marks **Detected**: for **OAuth client** that is **Register automatically**. Membase does not support **Use Claude's published identity**, and **Use your own OAuth client** is not needed. Select **Add**. (If the dialog shows everything on one screen, these settings are under **Advanced**.)
3. Select **Connect**, sign in, and choose which memories Claude may read. On Membase's consent screen you also choose the access level and whether Claude may read **Your profile**; press **Approve access**. If Claude asked only to read, Read is the only level offered. The last page you should see is Claude's own; if you end up on Membase instead, Claude did not receive the code: retry the connection from Claude.
4. In a Claude chat, open **+ → Connectors** and switch Membase on, then ask *"List my available Membase Memories."*

## With a developer key

Request-header authentication is a beta that Claude offers to a limited set of organizations;
if the custom connector form shows no **Request headers** section, use the consent path above.
Where it is offered, choose **No sign-in** for authentication (a header named `Authorization`
cannot be set on an OAuth connection), then add `Authorization` with the value `Bearer mbk_…`.
A valid key passes without the consent screen, and the key's level and reach apply, up to
Full. The authentication settings cannot be edited after the connector is added: to change
the key, remove the connector and add it again.

## What it can do

What its access level allows, the same with consent or a key in **Request headers**: Read,
Read & write or Full. The tools per level are on
[Any MCP client](/connect/clients/membase-mcp/#what-a-connected-client-sees); a tool above the
level is not in its tool list. The level and **Your profile** can be changed later on Claude's
page in Connect (with a key, on the key's page), without adding the connector again.

## Which Memories it uses

An empty list of memories means no Memory is switched on for this connection. Switch one on
under **Memories it can use** on Claude's page in Connect (with a key: on the key's page), or
under **Use in** on the Memory. Off takes effect on Claude's next question.

## Remove it

Remove the connector on the same Connectors page, and **Revoke…** Claude's connection, or the
key, on its page in Membase's Connect too: the client may not tell the server.

## If something looks wrong

| It says | What it means | Do |
|---|---|---|
| the connector never finishes authorizing | the URL has a typo or misses the path, or the consent tab was closed | paste the URL exactly; add the connector again |
| *List my available Membase Memories.* answers none | connected, no Memory switched on | **Memories it can use** on Claude's page in Connect |
| the last step lands on the Membase app | Claude did not receive the authorization code | retry the connection from Claude |
| the model says a Memory "could not answer yet" | the memory was asleep; the first search wakes it | ask again in a moment |
| the connector with a key in **Request headers** cannot connect | the key is unknown, expired or revoked: the server answers `401 invalid_token` to every request | create a new key, remove the connector and add it again with the new key |
| the model answers from nothing about you | **Your profile** is off for Claude | switch **Your profile** on under **Memories it can use** on Claude's page in Connect |
