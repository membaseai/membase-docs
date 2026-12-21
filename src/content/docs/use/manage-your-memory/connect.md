---
title: "Connect"
description: "Connect an AI app or your own code to your memories: the MCP address, each app's setup guide, developer keys and the skill."
---

Connect an AI app or your own code to your memories: the MCP address, each app's setup guide, developer keys and the skill.

Connect is where an AI app or your own code gets permission to use your memories. An app you
approve and a developer key you create are the same kind of connection: they share one form,
one table and one page. The page has a tab for each.

![Connect](/images/shots/connect-page.png)

1. **The tabs.** **AI apps** is for an app such as Claude, ChatGPT or Cursor that connects
   over MCP; **Developer keys** is for your own scripts, servers, SDKs and the skill.
2. **The address** (AI apps tab). Copy the **MCP address** into the app's connector or MCP
   settings; the app opens your browser and you approve it on the consent card. The card says
   *<app> wants to connect* and where approving sends you: *redirects to* a web address, or
   *a program on this computer*. An app that uses a known product's name from another address
   is shown as *Unverified app*, with a red warning naming that address; an app Membase cannot
   confirm gets a warning too. Approve only a connection you started yourself.
3. **The apps, by purpose.** *Chat assistants* and *Coding tools*. A tile says *Set up* and
   opens that app's setup guide. Once an app is connected it leaves the tiles and becomes a row
   in the table above them, with its **Access**, **Memories**, **Expires** and **Last used**.
   Any other MCP client uses the same address, and appears in the table once you have approved it.

## The consent card

Approving an app uses the same form as **Create key**, with the same starting values:

- **Access** starts at **Read & write**. If the app asked only to read (or named no scope), **Read** is the only
  level offered and the others say *Not requested*.
- **Memory access** starts with **All your memories, including new ones** and **Your profile**
  ticked. Untick what the app should not use. If the app was given the address of one memory, that memory is named in the list as
  well. When your account has exactly one memory, Connect hands out that memory's own address
  (`…/mcp-http/<memory id>`), which is the address in the screenshot above.
- **Writes go to** appears when the app may write and reaches more than one memory.
- **Expires** starts at **Never**.

Press **Approve access**, or **Deny**. With nothing ticked the button says **Approve without a
memory**: the app connects but answers that it has no memories. You can change all of this
later under Connect.

## Set an app up

Picking a tile that says *Set up* opens the app's setup guide:

![Claude's steps](/images/shots/connect-claude-steps.png)

1. **The steps.** Written for that app's own menus, with the button, value or command each step
   needs. A step ticks when you open its link or copy its value.
2. **The live step.** The step that waits for your approval says *Waiting for <app>…* and
   updates as soon as you approve. It then says *<app> connected* with what the app can read and
   its level, and **Open** goes to the app's page. If the app can read no memory yet, it says so
   and offers **Choose memories**.
3. **Help.** **Not connecting?** lists common fixes; some apps also have **Team or Enterprise
   workspace** and **Official setup guide**.

For any other app, **Any other AI app — manual MCP configuration** at the bottom of the tab has
**Copy mcp.json**, the VS Code and Codex files, and the Claude Code command.

## An app's page

An app's name in the table opens its page, the same page a key has: the name (click it to
rename), its status (*Active*, or when it stopped), when it was created and when it expires,
and **Revoke…**. Below are **Access**, **Memories it can use**, **Usage** and **Recent calls**,
the same as on [a key's page](#a-keys-page).

> Connecting is the account's, once. Which memories an app uses is the memory's, and the switch on
> the app's page and the switch on the memory's *Use in* card are the same switch.

## What the app can do

A connected app gets the tools of its access level, the same as a developer key at that level
(see [Create a key](#create-a-key)). It cannot see memories you have not switched on for it,
and it cannot tell that they exist. Turning a switch off takes effect on the app's very next
question. If **Your profile** is on, it also gets your profile — the standing facts your
assistant keeps about you. You can switch the profile, the memories and the level on the app's
page at any time, without approving again.

## Developer keys

![Developer keys](/images/shots/connect-developer-keys.png)

A **developer key** is your own credential for a script, a server, an SDK or an AI that runs
commands. It reaches your memory the way a connected app does, over the memories you choose,
at an access level you pick, for as long as you say. Connected apps do not need one; they
approve on the consent card.

The **Developer keys** tab lists your keys. Every key is one row: name and hint, **Used for**, **Access**,
**Memories**, **Expires**, **Last used**. Once you have a key, **Active**, **Expired** and **Revoked** filter the
list; a key that has stopped working stays listed for 30 days so you can see what it was.
**Create key** makes one and **API reference** opens the API docs; the name opens the key's
page; **⋯** at the end of a row holds **Open**, **Rotate…** and **Revoke…**.

### Use a key

Under the table, **Use a key** shows how to use one: **Skill**, **API**, **Python**,
**TypeScript** or **MCP**. **Skill** has its steps, **Create key**, **Download skill** and **Setup guide**; the others each
have a snippet with `mbk_…` where your key goes.

The **Skill** way is for coding assistants such as Claude Code, Codex and Cursor that can read
pages and run commands:

1. Press **Create key**. The **Create a developer key** dialog starts with name *my AI* and
   the usual starting values. Change what you need and press **Create key**.
2. Copy the instruction on the next screen. It includes the key, which is shown only once.
3. Paste it to your AI. It installs the Membase skill, stores the key, and reports which
   memories it can use.

**Download skill** gets the complete folder for a manual installation. **Setup guide** opens
the detailed instructions. The API is documented on the developer docs'
[API reference](/build/reference/api-reference/).

### Create a key

![Create a developer key](/images/shots/developer-key-create.png)

1. **Name** (1) it after what will hold it, for example *nightly-notes script*, so a revocation stops one thing.
   Under the name, pick what the key is **Used for**:
   - **My own tools** (*Uses your plan*) — your own scripts and AI tools. It starts here.
   - **My app** (*Your plan, then your balance*) — a product you build on the API. When your plan's AI credits are used up, its calls draw on your [balance](/use/account-and-models/settings/#balance).
2. Pick the **Access** (2). It starts at **Read & write**:
   - **Read** — search and list. It cannot change anything.
   - **Read & write** — also adds entries and documents.
   - **Full** — also deletes documents and forgets entries. Each of those calls must still say so explicitly; a key never removes anything on its own.
3. Pick the **Memory access** (3). **All your memories, including new ones** and **Your profile** start ticked. Untick *All* to tick single memories instead. **Your profile** is the standing facts your assistant keeps about you. If the key may write and reaches more than one memory, **Writes go to** asks where its writes land.
4. Pick when it **Expires** (4): **Never** (the default), **30 days**, **90 days** or **1 year**.
5. Press **Create key** (5).

![The token, once](/images/shots/developer-key-token.png)

The token (1) appears once, in full, with **Copy key**. Store it now: afterwards the app shows
only its hint, such as `mbk_7f3a92d1…c91e`, which is enough to tell your keys apart and never
enough to use one. The same screen gives the token in six shapes (2): **Tell your AI** (the
skill instruction), `curl`, **Python**, **TypeScript**, **Claude Code**, and **Cursor / VS
Code**. A key created from the Skill way shows only the instruction to paste to your AI, and a
key's page shows no snippets afterwards. **Send a test call** (3) makes one real call with the
new key from your browser and reports *Verified*, and how many actions the key was allowed.

Using the key from a script or an SDK is the developer [Quickstart](/build/getting-started/api-quickstart/);
using it in Claude Code, Codex, Cursor or Kimi Code is on each client's page under
[Connect your AI](/connect/).

### Request limits

Requests from developer keys and connected AI apps are limited per minute, REST and MCP
together. The Membase app itself is not counted.

| Used for | Requests a minute |
|---|---|
| **My own tools**, and connected AI apps | 30 on Starter, 120 on Standard, 300 on Pro |
| **My app** | 30 before any payment; 300 once you have paid $5 in all, 1,000 from $50, 3,000 from $500. Plan payments and balance top-ups both count |

A request over the limit is refused with `429 · rate_limited`; wait a minute and send it again.
With a **My app** key, the **Developer keys** tab also shows **API usage**: what those keys
used this month.

### A key's page

![A key's page](/images/shots/developer-key-page.png)

- **The head** — the name (click it to rename), the hint, its status, when it was created and when it expires, **Rotate…** and **Revoke…**. The expiry cannot be extended; to change it, rotate.
- **Used for** — switch between **My own tools** and **My app**. The token stays the same.
- **Access** — change the level with the segmented control; the tools it now holds are listed under it. The token stays the same, and the new level applies on the key's next call, whether you raise or lower it.
- **Memories it can use** — a switch for *All your memories, including new ones*, one per memory, and one for *Your profile*. *Writes here* marks where its writes go. Off takes effect on the key's next call.
- **Usage** — calls in the last 30 days (press *Last 30 days* to switch to 7), how many were **refused** (the key asked for a memory or a tool it does not have), the tool it calls most, and what its calls cost.
- **Recent calls** — the last calls one by one: tool, memory, what came back, when. A refused call is red and says why.

Which memories a key reaches can also be switched on the memory's own page under **Use in**,
where keys are listed with the apps.

### Rotate and revoke

**Rotate…** makes a new key with the same access, memory access and expiry, and asks what to
do with the current one. By default (**Keep the current key until I revoke it**) it keeps
working, so you can swap the value in your environment first; or choose **Revoke the current
key now**. **Create the new key** then opens the form with the old key's settings filled in.

**Revoke…** ends a key at once: every script holding the token fails on its next call. The
dialog shows the key's hint and warns when the key was used in the last week. A revoked key
stays listed under **Revoked** for 30 days. Revoking an app works the same way: it loses
access on its next request, and connecting it again takes a new approval.

Removing the connector inside Claude or ChatGPT may not tell Membase. To be sure access has
stopped, open the app's page here and **Revoke…**.

## If something looks wrong

Look up the word on screen.

| It says | What it means | Do |
|---|---|---|
| *Set up* | this app is not connected | pick the tile and follow the steps |
| *No memories* in an app's or key's row | connected, but no memory switched on | open it and turn a switch on under **Memories it can use** |
| the app cannot see a memory | its switch is off | memory page › **Use in** |
| I removed the app in Claude but it still shows under *Active* | the app did not tell Membase | **Revoke…** on the app's page |
| *The MCP address is unavailable* | the page could not ask the server for it | reload |
| my AI installed the skill but says it has no access | the key reaches no memory | the key's page › **Memories it can use** |
| a key's row says *Expired* | its token has lapsed | **⋯ › Create a similar key** on the Developer keys tab |
| *In 6 days* on a key's row (amber) | the key expires within a week | **Rotate…** and swap the value |
| *Refused* in a key's Recent calls | the key asked for something it does not have | the row says why; adjust **Memories it can use** or **Access** |
| I already have a key | you can reuse it | **Use a key** shows where it goes; replace `mbk_…` with your key |
