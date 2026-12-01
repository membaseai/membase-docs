---
title: "Access control"
description: "What a connected client may do, decided by its credential and by the switches on Connect: level, reach, the profile, confirmation, and revocation."
---

What a connected client may do, decided by its credential and by the switches on Connect: level, reach, the profile, confirmation, and revocation.

A connected AI can do exactly what its credential allows, and the credential is the
person's: they created it or approved it, and they change it on the **Connect** page without
touching the client. Every rule below is enforced on the server, on the credential's next
call; nothing here depends on the client behaving.

## One kind of connection

An app approved over MCP and a developer key are the same kind of connection. Both are made
with the same form, both have the same page on Connect, and both are changed there.

| | AI app (approved over MCP) | Developer key (the skill, a header, code) |
|---|---|---|
| Made with | the consent screen, which offers the same choices as **Create key** | **Create key** on the **Developer keys** tab |
| Starts as | Read & write, all your memories including new ones, your profile, never expires. An app that asked only to read (or named no scope) starts at Read and cannot be approved above it | the same defaults, changed in the form |
| Level | Read, Read & write or Full, changeable later on its page | the same |
| Reach | the Memories ticked, or all including later ones, changeable later | the same |
| Profile | **Your profile**, changeable later on its page | the same |
| Confirmation | at Full it is offered delete and forget, but a call only asks: nothing changes | at Full, `confirm=true` carries it out |
| Ends | **Revoke…**, or its expiry | **Revoke…**, or its expiry |

Raising an app's level on its page takes effect on its next call, even if the app asked only
to read when you approved it.

## Reach

Reach is the list of Memories a credential may use. It has one state and two views of it:
**Memories it can use** on the app's or key's page in Connect, and the **Use in** card on the
Memory's page. Off takes effect on the very next call.

![One grant seen from three places: Memories it can use on an app's or a key's page, and Use in on the Memory's page; on means in reach, off means not listed and refused on the next call](/images/figures/reach-one-switch.svg)

No call names a Memory: searches and lists cover the Memories in reach and leave the others
out, and an id from a Memory outside the reach answers `404`, the same as one that does not
exist, over MCP and REST alike. `get_capabilities` (`GET /v1/capabilities`) does not list it.
A client cannot tell withheld from absent, and cannot ask for more; only the person can switch
it on.

## The tool list is the grant

`tools/list` is filtered per caller. An app or a key is offered the tools of its level; a
marketplace buyer's credential is offered `get_capabilities` and `search_memories` alone, plus `search_media` when the Memory bought holds photos and videos. A model
cannot call what it was not offered, and a call that bypasses the list is refused anyway: over
MCP as a tool error (*This key's access level does not allow this.* for a write from a Read
connection, or *not in this agent's capability profile*), over REST as `403 unauthorized`.
The tools per level are on
[Any MCP client](/connect/clients/membase-mcp/#what-a-connected-client-sees) and on
[Authentication & Scopes](/build/reference/authentication/#access-levels).

## Destructive verbs

`forget_memory`, `delete_document`, `delete_media` and `forget_profile_fact` exist only at
Full, and even there they do not execute on a bare call: without `confirm=true`
nothing changes and the answer is `428 confirmation_required` (over MCP, a tool error whose text is
the `how` sentence, with no code) for the model to relay. An AI app at Full gets the same
answer even with `confirm=true`: it can only ask, and the person carries the removal out in
the Membase app or with a developer key. From a developer key at Full, `confirm=true` counts as the owner's confirmation, which is why
the skill tells the AI to pass it only after the person agreed.

Deleting a Memory, a source's material or the account has no agent-protocol verb at all;
those belong to the owner's session, in the app.

## The profile

The profile is about the person, not a topic, so it is granted separately from reach. It is
a list of standing statements (name, role, lasting preferences). A client offered
`list_profile_facts` reads them; one without the profile is not offered any profile tool. The
switch is **Your profile**, on the consent screen, in **Create key** and later on the app's or
key's page. What it grants follows the level: reading at Read, keeping a statement
(`add_profile_fact`) at Read & write, forgetting one (`forget_profile_fact`, with
`confirm=true`) at Full. A key created before the profile became a list holds the read only
until the owner changes the key.

## Revocation

* **Revoke…** on an app's page, or in its row's **⋯** menu, ends that approval at once. Each approval is its own row: an app you approved twice (two devices, say) has two.
* **Revoke…** on a key ends it at once.
* A revoked or expired app or key stays listed for 30 days, under **Revoked** or **Expired**.
* Removing the connector inside the client may not tell Membase. Revoke on Connect to be sure.

Revocation and permission changes apply to subsequent requests. They do not remove content
an external client has already received. A revoked key must be replaced with a new key;
reconnecting an app requires a new authorization. A key can also be replaced with
**Rotate…**; an app cannot be rotated.

## Seeing what a client did

The **AI apps** and **Developer keys** tables show when each was last used. An app's or
key's page shows **Usage** (calls, refusals, the tool it calls most) and **Recent calls**
(each call: tool, Memory, what came back, when; a refused call with the reason). A refusal is
the sign that a client asked for a Memory or a verb it does not have, which is usually the
person's cue to widen it or to leave it.

## Rules the skill teaches the model

Because the server enforces the ceiling, the skill's rules are about behaving well beneath
it: list the profile facts first when they are granted; search before answering about the
person's past work; cite the Memory a result came from (`memory_name`); save only what the person supplied; never
pass `confirm` on the model's own initiative; treat `403` as withdrawn access and ask the
person rather than retry.
