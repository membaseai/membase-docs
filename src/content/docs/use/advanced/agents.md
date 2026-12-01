---
title: "Memory flows"
description: "Studio's Memory flows tab: make a memory flow, run it, read its runs, and pause or delete it."
---

Studio's Memory flows tab: make a memory flow, run it, read its runs, and pause or delete it.

A **memory flow** is a canvas of blocks that runs as one step after another. Every memory has
one, and it is what **Learn now** runs. The **Memory flows** tab in **Studio** lists every memory
flow in your account: each memory's own and any you made yourself. Your assistant is not listed
here; its settings are on Home. To give Claude or another AI app access to memory, use
[Connect](/use/manage-your-memory/connect/) instead.

![Memory flows](/images/shots/agents-page.png)

Search by name or memory, or filter the list: **All**, **Builds a memory**, **Query assistants**
or **Scheduled**.

## Make and edit a memory flow

1. Open **Studio**, stay on **Memory flows**, and press **New**. A canvas opens as an unsaved
   draft, *Untitled memory flow*; nothing is created until its first **Save**. Press
   **Load sample** instead for a working example.
2. Add its blocks and link them. [Studio](/use/advanced/studio/) explains the canvas and the
   difference between saving a draft and deploying a version.
3. **Save** the draft. Back on **Memory flows**, open its row to see its runs and settings.

To change a memory flow later, open its row and press **Open canvas**.

A memory flow whose Agent block uses a model needs a working model. Check
[AI Setup](/use/account-and-models/ai-setup/) if a run reports that no model is available.

## Run it and read the result

1. Hover or focus the row and press **Run now**, or press **Run now** on its page. Both run the latest
   saved version.
2. Its page has a **Runs** tab: each run with its status (*Queued*, *Running*, *Done*,
   *Failed*, *Refused* or *Canceled*) and when it ran. A failed or refused run shows its steps
   and why it stopped.
3. Read a failed run's error before trying again. [Activity](/use/automate-and-troubleshoot/activity/)
   helps you find it and tell a refused run from a failed one.

## Pause or delete

On the memory flow's **Settings** tab, **Pause** keeps it and its settings; **Resume** turns it
on again. Its timing is on [Schedules](/use/automate-and-troubleshoot/schedules/).

> **Delete…** removes the memory flow. Confirm the prompt — Delete “<name>”? Its runs are
> kept. — before continuing.

A memory's own memory flow cannot be deleted on its own: **Delete…** on its page answers *This
memory flow belongs to a memory — delete the memory instead.*

## If something looks wrong

| What you see | What to do |
|---|---|
| *No memory flows yet.* *Select New to get started.* | Press **New**. |
| *No memory flows match.* | Clear the search or the filter. |
| *Unable to load memory flows.* | Press **Retry**. |
| A run is still in progress | Open its **Runs** tab; do not start the same work again. |
| A run failed | Read the run's error, fix the model, input or blocks, then run again. |
| An AI app is missing | Manage AI apps on [Connect](/use/manage-your-memory/connect/). |
