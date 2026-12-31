---
title: "Memory flows"
description: "Studio's Memory flows tab: make a memory flow, run it, read its runs, and pause or delete it."
---

Studio's Memory flows tab: make a memory flow, run it, read its runs, and pause or delete it.

A **memory flow** draws what a memory learns from: its sources, filters and schedule. Every memory
is in exactly one. The **Memory flows** tab in **Studio** lists them, each with the sources it
reads and when it last ran. Your assistant is not listed
here; its settings are on Home. To give Claude or another AI app access to memory, use
[Connect](/use/manage-your-memory/connect/) instead.

![Memory flows](/images/shots/agents-page.png)

Search by name or memory, or filter the list: **All** or **Scheduled**.

## Make and edit a memory flow

1. Open **Studio**, stay on **Memory flows**, and press **New flow**. A canvas opens; nothing is
   created until its first **Save**.
2. Add its blocks and link them, ending at a **Memory** block. [Studio](/use/advanced/studio/)
   explains each block. A memory you pick here moves into this flow.
3. Press **Save**. Back on **Memory flows**, open its row to see its runs.

To change a memory flow later, open its row and press **Open canvas**.

## Run it and read the result

1. Hover or focus the row and press **Run now**, or press **Run now** on its page. It does what
   **Learn now** does on the memory's page, for every memory in the flow.
2. Its page lists each run with its status (*Queued*, *Running*, *Done*, *Failed*, *Refused* or
   *Canceled*) and when it ran. A failed or refused run shows why it stopped, with **Retry this
   run**.
3. Read a failed run's error before trying again. [Activity](/use/automate-and-troubleshoot/activity/)
   helps you find it and tell a refused run from a failed one.

## Pause or delete

On the memory flow's page, **Pause schedule** stops the scheduled learning and **Resume schedule**
starts it again. **Run now** and **Learn now** still work while it is paused.

A flow with one memory goes when you delete the memory. A flow that feeds several has **Delete** on
its row: the memories stay, each in a flow of its own again.

## If something looks wrong

| What you see | What to do |
|---|---|
| *No memory flows yet.* *Select New flow to get started.* | Press **New flow**. |
| *No memory flows match.* | Clear the search or the filter. |
| *Unable to load memory flows.* | Press **Retry**. |
| A run is still in progress | Open its **Runs** tab; do not start the same work again. |
| A run failed | Read the run's error, fix the model or source, then run again. |
| An AI app is missing | Manage AI apps on [Connect](/use/manage-your-memory/connect/). |
