---
title: "Grok"
description: "Membase in Grok on grok.com, as a custom connector with OAuth consent in the browser."
---

Membase in Grok on grok.com, as a custom connector with OAuth consent in the browser.

Grok takes custom MCP servers as **connectors**, added at `grok.com/connectors`. The menus are the
vendor's own and move with its releases; the Membase side, the URL, the consent screen and
the app's page on Connect, is the same as for every other client. Grok has no setup card of
its own on Connect: once you approve, it is listed on the **AI apps** tab under the name it
registered.

## Before you start

* A Grok account: connectors are available to every Grok user. On a Business or Enterprise plan a team admin first provisions the connector in the xAI cloud console (**+ Add Connector → Other**, then the server URL).
* A Membase account with at least one Memory that has learned some material.

## Set up

1. Open `grok.com/connectors`.
2. **New Connector → Custom**.
3. Enter the server URL, `https://api.app.membase.com/mcp-http`, and complete the authentication: the browser opens Membase's consent screen. Choose the access level, the Memories Grok may use and whether it may read **Your profile**; press **Approve access**. If Grok asked only to read, Read is the only level offered. If Membase does not recognise the address Grok returns to, the consent screen shows a red notice, *Membase cannot confirm who runs …*; approve only if you started the connection from Grok yourself.
4. Grok discovers the tools the server exposes for that approval. Ask *"List my available Membase Memories."*

## With a developer key

Grok's connector setup asks only for the server URL and then runs the server's own sign-in, so
a person's Grok connects by consent. Grok's **API** also takes remote MCP servers as tools on a
request (`"type": "mcp"`, with `server_url`, `server_label` and an `authorization` token that
xAI sends in the `Authorization` header); that is a developer integration rather than a
plugin, and it works with a developer key as the `authorization` value, the way [MCP frameworks](/build/integrations/mcp-frameworks/) describes.

## What it can do

What its access level allows: Read, Read & write or Full. The tools per level are on
[Any MCP client](/connect/clients/membase-mcp/#what-a-connected-client-sees).

## Which Memories it uses

An empty list of memories means no Memory is switched on for this connection. Switch one on
under **Memories it can use** on Grok's page in Connect, or under **Use in** on the Memory.
Grok's page exists on the **AI apps** tab once you approve, whatever Grok's own screen says;
like every other app's page it has **Access**, **Memories it can use** and **Revoke…**. Each
approval is its own row.

## Remove it

Remove the connector in Grok's connector settings, and **Revoke…** on Grok's page in Membase's
Connect; the client may not tell the server.

## If something looks wrong

| It says | What it means | Do |
|---|---|---|
| the connector never authorizes | the URL has a typo or misses the path, or the consent tab was closed | paste the URL exactly; add it again |
| it can use no memories | connected, no Memory switched on | **Memories it can use** on Grok's page in Connect |
| no **New Connector** on a team plan | connectors are provisioned by the admin | ask the admin to add the URL |
