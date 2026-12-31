---
title: "What's new"
description: "New features and significant updates for Membase users and developers."
---

New features and significant product changes, newest first.

## December 2026

**Organizations and projects, in preview (28 Dec).** Build memory into your own product: create an
organization, then give each of your users a separate memory from your server, with one project
key (`mbp_…`). Invite teammates as members or admins, share one balance across projects, and set
a monthly cap for each project. Your personal account and its memories stay separate. The preview
is on by default; turn it off in **Settings › Labs**.
[Organizations and projects](/projects/).

**Your own AI also uses AI credits (28 Dec).** Assistant replies and learning in Full memories now
use AI credits when they run on your own model key or Claude or ChatGPT account, too. Your own AI
pays for the model; the credits pay for the computing. When credits run out, choose a plan or add
balance: connecting your own AI no longer resumes chat or learning. Memories stay readable, and
Fast memories keep learning. [Settings](/use/account-and-models/settings/#plan--usage).

**AI credits for every plan, and for more than chat (21 Dec).** Starter has 50 AI credits once,
Standard 500 a month and Pro 1,500 a month. One credit is about one chat message; learning,
full search and the API use them too when they run on the Membase model. Your own model key or
Claude or ChatGPT account used none until 28 December. When credits run out, learning stops between two files and
carries on by itself once you have credits. [Settings](/use/account-and-models/settings/#plan--usage).

**Balance (21 Dec).** Add a balance by card or in USDC to keep working after your plan's
credits are used up. The app spends it only after you turn that on, the API by default, and a
monthly limit caps it. [Settings](/use/account-and-models/settings/#balance).

**Developer keys for your own tools or for your app (21 Dec).** Each key is made for
**My own tools** or **My app**, and you can change it on the key's page, which also shows what
the key's calls cost. Requests from keys and connected apps now have a per-minute limit that
depends on your plan. [Connect](/use/manage-your-memory/connect/#request-limits).

**Fast and Full memories (21 Dec).** A new memory is **Fast** or **Full**, chosen when you create
it. A Fast memory keeps your files' own text: it can be searched seconds after a file arrives,
and its learning uses no AI credits. A Full memory has AI read and organize your files, for
deeper answers. New memories are Fast unless you pick Full; memories you already had are Full
and stay as they are. [Memory](/use/manage-your-memory/memory/#fast-and-full).

**Conversations can always be continued (1 Dec).** A conversation on Home no longer ends.
**Archive** moves it out of the list; it stays readable, and sending to it continues it.
**Unarchive** brings it back. [Home](/use/use-your-assistant/home/).

**Storage counts your memories and data (1 Dec).** Storage now counts only two things: your
memories (**Memory**) and your files and conversations (**Data**), and **Plan & usage** shows that
same figure. Deleting files frees space
at once. [Settings](/use/account-and-models/settings/).

## November 2026

**AI credits, and learning pauses when they run out (30 Nov).** Your plan's allowance is now
called AI credits. When they are used up, your memories stay readable, but learning pauses and
the memory's status reads *Learning paused · AI credits used up*. Choose a plan to
continue. For developers, a write accepted in that state
returns `learning.reason: "credits_used_up"`.
[Settings](/use/account-and-models/settings/).

**Learning follows your AI (30 Nov).** Memories now learn on the same AI your assistant uses: your
Claude account, your ChatGPT account or your own model key. In **AI Setup**, **Memory learning**
lets you choose **Your AI** or the **Membase model**, which uses your AI credits.
[AI Setup](/use/account-and-models/ai-setup/).

**Adding a source starts learning (30 Nov).** When you add a source to a memory, it starts
learning right away (*Source added. Learning now.*). The memory's button is now **Learn now**.
[Memory](/use/manage-your-memory/memory/).

**One kind of connection for AI apps and developer keys (30 Nov).** **Connect** has two tabs,
**AI apps** and **Developer keys**. Approving an AI app uses the same form as creating a key: you
choose its memories and its level, and a connected app can now save memories at **Read & write**.
Apps and keys share one detail page, where a change of level applies at once.
[Connect](/use/manage-your-memory/connect/).

**A four-step setup guide (30 Nov).** The setup guide now has four steps: *Add something*,
*Watch it learn*, *Ask it here* and *Ask in your AI app*. Until you finish it, the sidebar keeps
the less-used pages under **More**. [Setup guide](/use/getting-started/first-run-guide/).

**A new look, and Studio holds your memory flows (30 Nov).** The app has a redrawn sidebar,
account menu and sign-in page. The former Agents and Schedules pages are now Studio's
**Memory flows** and **Schedules** tabs. [Memory flows](/use/advanced/agents/).

**Photos & videos memories for everyone (30 Nov).** Any account can make a memory that learns
the photos and videos in its sources.

**Paying for a plan (30 Nov).** Pay for a plan by card, turn renewal off with
**Turn off auto-renewal** in Settings, and receive billing emails.
[Settings](/use/account-and-models/settings/).

**One name for each thing (30 Nov).** The app now uses the same words everywhere: *AI credits*,
*plan* for your Membase plan, *Claude account* or *ChatGPT account* for a provider sign-in, and
*memory flow* for a canvas in Studio.

**The old protocol is gone (30 Nov, developers).** The routes `/v1/containers`, `/v1/profile`
and `/v1/rules` and the retired `memory_*` MCP tools have been removed; use the memory API.
Retired tool names are no longer listed or callable; a key created under an old name keeps
the current tool it stands for.
[API reference](/build/reference/api-reference/).

**Annual plans (26 Nov).** Each paid plan can also be billed yearly, for ten months' price.
See [membase.com/pricing](https://membase.com/pricing).

**The Python packages are `membase-ai` and `membase-core` (22 Nov).** Install
`pip install membase-ai` (and `'membase-ai[local]'` for the local engine). The import is still
`import membase`, and the command is still `membase`. The packages under the former names
stay at their last release and get no further updates.

**The npm packages moved to the `@membaseai` scope (21 Nov).** Install
`@membaseai/membase` and `@membaseai/membase-cli`; the packages under the former scope are
deprecated and point here. Same code, same 0.4.0 — only the name changed.

## October 2026

**SDK packages renamed (11 Oct).** The Python and TypeScript SDKs were published under new
names from 0.3.0; today they are `membase-ai` on PyPI and `@membaseai/membase` on npm (see
November). The Python package includes the `membase` command line; `@membaseai/membase-cli`
provides the same command for the hosted API without Python. `pip install 'membase-ai[local]'` adds an MCP server (`membase mcp`)
and, on Python 3.12 or 3.13, runs the memory engine on your machine: `Membase(local=True)` in
Python, or `membase --local serve` for the same API over local HTTP.
[SDKs](/build/reference/sdk-quickstart/).

## September 2026

**Python and TypeScript SDKs (28 Sep).** Integrate Membase into your application with the
Python or TypeScript SDK, now on PyPI and npm. Add documents, search memories and retrieve a
profile with a developer key, or ask an agent with a subscription credential.
[Get started with the SDKs](/build/reference/sdk-quickstart/).

**Notion sources (22 Sep).** Connect Notion and select the pages to use in a Memory. After
syncing your sources, select **Update now** to process their content.
[Connect Notion](/use/bring-your-material-in/notion/).

**AI options after the free allowance (22 Sep).** Your memories remain available when your
free chat turns are used. To continue running your assistant, connect your own model in
**AI Setup** or choose a paid plan.

**Developer keys and AI connections (17 Sep).** Create keys with specific permissions,
memory access and expiry dates. Manage or revoke access at any time. In **Connect**, use the
**MCP** tab for supported AI apps or the **Skills** tab for agents that can run commands.
[Connect your AI](/connect/).

**Memory access through MCP and REST (17 Sep).** Apps connected through MCP can list and
search the Memories you approved, and read your profile when you tick **Profile access**.
Developer keys add document reading at **Read**, adding content at **Read & write**, and
removing documents or memory entries at **Full access**, where each removal needs explicit
confirmation. [API reference](/build/reference/api-reference/).

**Invitations (16 Sep).** Share your invitation link to invite others to Membase.

**Separate Home and Telegram conversations (8 Sep).** Use the same assistant memory in
Home and Telegram while keeping their conversation histories separate. Ending or deleting
one conversation does not remove the other.
