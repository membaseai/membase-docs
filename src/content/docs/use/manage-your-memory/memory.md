---
title: "Memory"
description: "The Memory page as one drive: tiles, a memory's page, the status line, Settings, a source's page, and what each word means."
---

The Memory page as one drive: tiles, a memory's page, the status line, Settings, a source's page, and what each word means.

The Memory page is one drive. Its root shows your memories as tiles; each memory opens as a page
with the same anatomy.

## The home page

![Memory home](/images/shots/memory-home.png)

1. **A memory tile.** Glyph, name, and a state word only when there is one: *Add a source*
   (reads nothing yet), *Listed*, *Subscribed*.
2. **Create memory.** Opens the Create memory dialog, where a **Notes & documents** memory is
   made **Fast** or **Full** ([Fast and Full](#fast-and-full)). **Marketplace** beside it opens
   memories other people sell.

The **Assistant** tile, your assistant's own memory, is always first. The home page lists the Memories before reading their contents.

## Fast and Full

A **Notes & documents** memory is **Fast** or **Full**. You choose under **Mode** in the Create
memory dialog. A new memory is Fast unless you pick Full, and the mode cannot be changed after
the memory is made. A **Photos & videos** memory has no mode.

| | Fast | Full |
|---|---|---|
| What it keeps | your files' own text, split into passages | what AI wrote after reading your files: memory entries and memory files |
| When you can search it | seconds after it starts learning a file | once AI has read each file, a few seconds apiece |
| AI credits for learning | none | used when learning runs on the Membase model; none on your own AI |
| What it reads | text files and PDFs that contain text | the same, plus images and scanned PDFs when your AI can read them |
| Choose it when | you want your material searchable right away, in its own words | you want AI to read and organize it, for deeper answers |

A chip beside the status line says which one a memory is.

In a Fast memory:

- **Your memory** lists the passages it learned. Each one shows the file it came from and has
  **Forget…**. A forgotten passage stays forgotten when its file is read again.
- Learning uses no AI credits, so it does not pause when they are used up. Chat with your
  assistant is counted as before.
- Something a connected app saves to it can be searched at once.
- Images, videos and scanned PDFs are not read.

Memories made before 21 December 2026 are Full and stay Full. To get the other mode, create a new
memory and add the same sources to it.

## A memory's page

![Anatomy of a memory's page](/images/shots/memory-page-anatomy.png)

1. **Name.** Click to rename in place.
2. **Learn now.** Learn from the memory's sources now; while it runs it says **Learning…**. The
   button is disabled until the memory has a source and its status has loaded, and while AI
   credits are used up.
3. **Settings.** Configure the name, instructions, schedule, who can read it and selling in one dialog.
4. **Delete…** Says first the one irreversible thing (everything the memory learned goes with it),
   then who loses access and what depends on it, and asks you to type the memory's name. A
   listed memory stops serving its subscribers at once.
5. **Add to this memory.** Choose **Membase extension**, **Notion** where available, **Upload
   files** (or **Try a sample**), or **Your Files**. Adding a source starts learning right away.
   Sources you added are listed below with a **Remove** per row; what the memory already
   learned from it stays.
   [Sources](/use/bring-your-material-in/bring-material-in/) explains each option.

Under the Add card:

- **Your memory.** What this memory currently knows: search, a kind filter when it holds more than one kind, and the list. Once
  the memory has memory files, the list splits into two lanes, **Memory entries** and **Memory
  files**. Click an item to read it in the right column.
- **Use in.** One switch per app or developer key you have connected; one that is on shows its
  access level, and *Writes here* where its writes land. Memory flows that read this memory are
  listed too (*Memory flow · reads it*). **Connect another AI app →** adds one; with none yet,
  the card offers **Connect an AI app**.

![Your memory with one item opened](/images/shots/memory-entry.png)

1. **An item.** One thing the memory keeps, with its kind and when it was last updated. The
   list contains what the Memory learned and any corrections you made through **Edit**.
2. **The right column.** The item's full text, where it came from, and **Edit** / **Forget…**
   for that one item. An item learned from a document changes with the document, so it has no
   **Edit** or **Forget…**.

### The status line

The line under the name is the memory's state and nothing else:

| It says | Meaning |
|---|---|
| *Not learned yet* | it has never learned |
| *Checking…* | the page is reading the state |
| *Starting · 0s*, then *Learning · 3 files left · 20s* | learning is starting or running, with the time since it started; survives a reload |
| *Learned 3 hours ago · Report* | the last run finished; **Report** opens what it did |
| *Learning failed* | the last run failed; open the report, fix, learn again |
| *Learning refused* | the last run was refused before it did any work; **Report** says why |
| *Learning canceled* | the last run was canceled |
| *Learning paused · AI credits used up* | your AI credits ran out; the memory stays readable, and it can learn again once you have credits. A Fast memory never shows this |
| *Starting memory…* | the memory's store is waking up |
| *Unable to check this memory.* | the page could not read the state |

When only a few AI credits are left, a chip says how many, such as *8 AI credits left*.

"Unread" is decided by versions, not clocks. A sync that changed nothing, or a run on another
memory, cannot make this memory look up to date.

## Settings

![Settings dialog](/images/shots/memory-settings.png)

**Memory settings** saves the **Name** and **Instructions** when you leave the field; the
schedule and the listing have their own **Save**. It starts with the **Name**.

1. **Instructions.** What the memory keeps. For a memory over your conversations, the
   instructions filter what the chats say, they are not a subject to write about.
2. **Schedule.** *Manual — learns when you press Learn now* until you **Add schedule**; then
   **Change** opens the editor, with **Save**, **Pause** or **Resume**. Cadences are picked, not typed: **Every hour**,
   **Every day**, **Every week**, **Every month**, or **Custom cron**. Times are UTC.

Sources are managed on the memory's own page, not here.

Below: **Who can read it** (apps as switches), **Used by** (the memory flows, the assistant's included, that depend on
it), **List on Marketplace** (once listed, *Listed on Marketplace* with **Edit**, where **Delete listing…** is) and
**Advanced** (model, skills, its memory flow, **Open in Studio**). **Delete memory…** is at the
bottom.

## A source's page

![A folder source](/images/shots/source-page.png)

Each source has its own page, opened from its row under the Add card.

1. **Hero.** The source and its path. A folder in your Files is read in place, so there is
   nothing to sync: the hero has **New folder** and **Upload**, and **Disconnect…** under **⋯**. A connector source (Notion,
   Membase extension) shows a status word here instead, with **Sync now** (**Retry** after a
   failed sync), **Reauthorize** or **Reconnect** when they apply, plus **Manage…**, and
   **Delete…** under **⋯**.
2. **Read by.** Which memories learn from this source.

A folder source lists its files below, as an in-place workbench: open, rename, move, upload.
A conversation source lists its transcripts.

## If something looks wrong

Look up the word on screen.

### On the memory

| It says | What it means | Do |
|---|---|---|
| **Learn now** is disabled | the memory has no source yet, its state is still loading, or AI credits are used up | add a source; wait for *Checking…* to finish; see [Settings › Plan & usage](/use/account-and-models/settings/#plan--usage) |
| *Learning failed* | the last run did not finish | open **Report**; usually the model source is off or a source needs reauthorization |
| *Not learned yet* | it has never learned | select **Learn now** |
| *Learning refused* | the run was refused before it started | open **Report**; usually no model source |
| *Learning paused · AI credits used up* | your AI credits ran out | upgrade your plan (a paid plan's credits renew each month; the Starter plan's 50 are one-off), [add balance](/use/account-and-models/settings/#balance), add a model key, or connect a Claude or ChatGPT account. Learning carries on by itself once you have credits |
| *Add a source* on the tile | reads nothing yet | Add card |

### On a source

| It says | What it means | Do |
|---|---|---|
| *Queued* / *Syncing…* | fetching raw material | wait; the memory learns it the next time it learns |
| *Sync failed* | the last fetch failed | **Retry**; if it repeats, the source may have moved |
| *Needs reauthorization* | the source's own credential expired | **Reauthorize** |
| *Access revoked* / *Disconnected* | the source no longer grants access | **Reconnect** or remove it |

