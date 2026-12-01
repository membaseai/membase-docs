---
title: "Troubleshooting"
description: "Every word and status a connected client, the Connect page or the API can show, and what to do about it."
---

Every word and status a connected client, the Connect page or the API can show, and what to do about it.

Look up the word on screen, or the status in the answer.

## On the Connect page

| It says | What it means | Do |
|---|---|---|
| *Set up* on a card | this app is not connected | pick the card and follow the steps |
| *Waiting for …* in the setup guide | the approval has not reached Membase yet | finish the sign-in in the browser and press **Approve access**; *Not connecting?* in the guide has tips |
| *… connected, but can read no memory yet* in the setup guide, or *No memories* in the app's row | approved with no Memory switched on | **Choose memories**, or switch one on under **Memories it can use** on the app's page |
| the app cannot see a Memory | its switch is off | **Memories it can use** on the app's page, or Memory page › **Use in** |
| I removed the app in Claude or ChatGPT but it is still listed under **Active** | the app did not revoke its token with Membase | **Revoke…** on the app's page |
| *The MCP address is unavailable. Reload to try again.* | the page could not ask the server for it | reload; the address is `https://api.app.membase.com/mcp-http` |
| my AI installed the skill but says it has no access | the skill needs a developer key | **Developer keys** › **Use a key** › **Skill** › **Create key**, and paste the sentence |
| an app or key is listed under **Expired** | its expiry date has passed; the MCP endpoint now answers it `401 invalid_token` | an app: add Membase again from the app itself and approve (an expired app has no setup card on Connect); a key: **⋯** › **Create a similar key** |
| ChatGPT and Codex are listed separately | both register under the name Codex; Membase tells them apart by where they return after sign-in | nothing |

## In the client

| It says | What it means | Do |
|---|---|---|
| the server never authorizes | the URL has a typo or a wrong path (`/mcp`, a bare domain), or the consent tab was closed | paste `https://api.app.membase.com/mcp-http` exactly; run the login again |
| *List my available Membase Memories.* answers none | connected, no Memory switched on | **Memories it can use** on the client's page, or **Use in** on the Memory |
| the client cannot connect, or says it needs authentication, with a key in its header | the key is unknown, expired or revoked: the MCP endpoint answers `401 invalid_token` to every request, `initialize` and `tools/list` included, so no tools load | create a new key and update the client's configuration |
| a write is refused (a tool error, *This key's access level does not allow this.*) | the app or key is at Read | raise it to **Read & write** under **Access** on its page |
| a write is refused (REST `422 write_target_required`; over MCP the text *… none is set to receive writes — its owner picks one under Writes go to on Connect*) | the connection reaches no text Memory, or several and none is picked for writes | pick one under **Writes go to** on its page |
| the model says a Memory "could not answer yet" | the memory was asleep; the first search after a quiet spell wakes it | ask again in a moment |
| the model answers from nothing about the person | **Your profile** is off | switch **Your profile** on under **Memories it can use** on the app's or key's page |
| the model asks me to confirm a delete | a Full connection called delete or forget and got its `how` sentence | decide; only a developer key at Full can pass `confirm=true`, and an AI app can only ask |
| the model says a write was saved but not learned yet (`credits_used_up`) | the account's AI credits are used up: the write is kept, learning is paused, and search still answers from what is already learned | the account owner chooses a plan, adds a model key, or connects a Claude or ChatGPT account in Membase |
| a tool the model names is missing (`list_containers`, `get_profile`, `memory_rules`…) | the client cached the tool list of the protocol before this one | restart the client to refresh `tools/list`; the current names are on [Any MCP client](/connect/clients/membase-mcp/#what-a-connected-client-sees) |

## In the API answer

| Answer | Meaning | Do |
|---|---|---|
| `401 · unauthenticated` | REST: no bearer at all | send `Authorization: Bearer …` |
| `401 · unauthorized` on the MCP URL | no bearer: the OAuth discovery challenge, normal before consent | complete the client's login |
| `401 · invalid_token` on the MCP URL | an unknown, expired or revoked token; the MCP endpoint answers every request this way, `initialize` and `tools/list` included | create a new key, or authorize the app again; do not retry with this one |
| `403 · unauthorized` | REST: a malformed key (*Malformed developer key.*), a revoked or unknown one (*This key or AI app has been revoked or is unknown.*), an expired one (*Developer key expired.*), an app's token that is no longer valid (*invalid token*), or a suspended account (*account suspended*) | create a new key, or authorize the app again; do not retry with this one |
| `404 · not_found` | an id outside the key's reach, deleted, or not one of ours; a Memory switched off also drops out of searches and lists | switch the Memory on under **Memories it can use**; `GET /v1/capabilities` names the Memories in reach |
| `403 · unauthorized · This key's access level does not allow this.` | a Read app or key called a tool that writes; over MCP the same text comes back as a tool error | raise it to **Read & write** under **Access** on its page |
| `403 · unauthorized · not in this agent's capability profile` | the tool is above this credential's level; over MCP the same text comes back as a tool error | raise its level under **Access** on its page |
| `403 · unauthorized` on `ask_memory` | a developer key or a marketplace credential (neither holds it) | search instead |
| `403 · unauthorized` on a search with a marketplace credential | the purchase is not active, or the listing is suspended | renew |
| `429 · quota_exceeded` on a search with a marketplace credential | the period's searches are used up (`details.calls_limit`, `details.period_end`) | wait for the next period |
| `428 · confirmation_required` | a destructive verb without `confirm=true`, or from an AI app (which can only ask); nothing changed; over MCP a tool error whose text is the `how` sentence, with no code | from a developer key at Full, pass `confirm=true` after the person agreed |
| `400 · validation` | an empty `q`, both or neither of `content` and `url`, a list `limit` outside 1–1000 | fix the request |
| `422 · validation` | a missing, mistyped or unknown body field, or a search `limit` outside 1–50 | fix the request |
| `503 · provider_unavailable` | the account's memory is not ready yet, for example a write while it is still starting | try again in a moment |
| `422 · validation` | a required field is missing or has the wrong type, or a field the API does not know (a `container`, a `model` on ask); `details.fields` names it | fix the request |
| `422 · write_target_required` | a write from a key or app that reaches several text Memories with none picked for writes; nothing was written | pick one under **Writes go to** on its page |
| `422 · capability_unavailable` | the account's memory could not be reached, or did not answer in time | retry in a moment; if it persists, contact support with the error and trace ID |
| `422 · reason: dormant` | the account's paid plan has ended, so its memory is asleep; nothing is lost | the account owner renews the plan or chooses another ([pricing](https://membase.com/pricing)) |
| `202` with `learning.reason: credits_used_up` | the write was kept, but the account's AI credits are used up, so it is not learned yet; search still answers from what is already learned | the account owner chooses a plan, adds a model key, or connects a Claude or ChatGPT account in Membase |
| `429 · rate_limited` | the account's concurrent-turn budget | retry later; the SDK retries twice with backoff |
| `202` with `id: null` | the folder sync had not written the row yet | list the documents in a moment |
| a search takes a minute | the memory was asleep | allow time for startup; check for errors if the request times out |
| `405 · method_not_allowed` on the MCP URL | the URL misses the MCP path: `https://api.app.membase.com` alone or with `/mcp` answers a client's `POST` with `405`, and `app.membase.com` is the web app, which answers with the app page | use `https://api.app.membase.com/mcp-http` exactly; a trailing slash is fine |
| `invalid_target` when the client authorizes | a path below the endpoint, e.g. `/mcp-http/v1`: it answers `401` like the right URL, then the authorization refuses it | use `https://api.app.membase.com/mcp-http` exactly |

## On the extension

| It says | What it means | Do |
|---|---|---|
| **Install** never becomes **Use here** | the page cannot see the extension; it can only tell by what reached your account | sign the extension in to the same account, have a conversation, reload |
| *Reading* but the Memory learns nothing | nothing uploaded yet, or the Memory has not run | check the extension's log, then select **Learn now** on the Memory |
| the Memory reads like a log | the instruction is a topic | rewrite it as a filter on the chats |

## Reporting a problem

Every error envelope carries a `trace_id`. Quote it, with the key's hint (never the token),
the tool, and the time.
