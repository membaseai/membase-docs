---
title: "FAQ"
description: "Answers about memories, connected apps, models, exports and deleting data."
---

Answers about memories, connected apps, models, exports and deleting data.

## What is a Memory?

A Memory organizes information about a topic, such as project decisions, reading notes or
customers. Choose its sources, describe what it should keep, and let it learn: it learns when
you add a source, when you press **Learn now**, or on a schedule. You control which apps and keys can access it.
[Concepts](/concepts/).

## I added a folder. Why does my AI not know about it yet?

Adding a source starts learning right away, and learning takes a few minutes. Watch the status
line under the Memory's name: *Starting · 0s*, then *Learning · 12s*, then *Learned just now*. Files that arrive later,
such as new files in the folder, wait for the next run: select **Learn now** on the Memory
page, or let its schedule run. If the status says *Learning failed*, open **Report**. If it says
*Learning paused · AI credits used up*, see the model question below. [Bring your material in](/use/bring-your-material-in/bring-material-in/).

## Why can the first search take longer?

A search after a period of inactivity may take longer to start. Search also uses a model to
find relevant information. If the request fails, check the model configuration and the error
before assuming the Memory is empty. [Search behavior](/build/concepts/how-membase-works/#a-search-is-a-turn).

## Where can I manage and export my data?

Manage your material in **Files**, review learned content in **Memory**, and choose which apps
can access it in **Connect**. Download an export from **Settings › Data & export**. If it says *Export downloaded without your files and memory entries*, export again shortly
before relying on it as a backup. [Export and deletion](/use/account-and-models/settings/).

## What can a connected app do?

An app you approve on the consent screen gets the Memories and access level chosen there. By
default that is all your memories, **Read & write** (it can also add entries and documents) and
the profile; an app that asked only to read gets **Read**. You can change any of it later on
the app's page in **Connect**, and the change applies to the app straight away. Deleting
documents and forgetting entries needs the **Full** level. [Access control](/connect/manage-access/access-control/).

## How do I stop an app accessing my memory?

Switch off a Memory under **Use in**, or use **Revoke…** on the app's page in **Connect**
to revoke its approval. These changes apply to subsequent requests. They do not remove
content the external app has already received. Removing a connector only inside that app
does not revoke its Membase authorization.

## Which model does it use? Do I need my own key?

Not to start. The Starter plan includes 50 AI credits, used by the assistant and by learning
([pricing](https://membase.com/pricing)). When they are used up, your memories stay readable,
but learning pauses and the assistant stops answering. Choose a plan or
[add balance](/use/account-and-models/settings/#balance). You can use your own model key or
Claude or ChatGPT account in **AI Setup**: it pays for the model, and replies and learning still
use AI credits. A [Fast memory](/use/manage-your-memory/memory/#fast-and-full)
learns without AI credits.
[AI Setup](/use/account-and-models/ai-setup/).

## What is the profile?

The profile is a list of standing statements about you, such as your name, role and lasting
preferences. Each says where it came from: you stated it, it was imported, or the assistant
recorded it. You can grant access to it separately from access to individual Memories.

## What cannot be undone?

Deleting a Memory removes its stored content. Deleting a conversation removes its transcript;
information already saved to memory is retained. **Delete everything** in Settings removes
account data while retaining your sign-in identity. Review each confirmation and download
any data you want to keep before proceeding. [Deletion and access controls](/concepts/#stopping-and-undoing).

## Does my memory follow me between machines?

A hosted Memory is reached over the API, so every machine and every client talks to the same
one: there is nothing to sync and nothing to copy between setups. Two laptops and a server
running agents all read and write the same Memories, subject to what each key reaches.

A local Memory (`membase-ai[local]`) is the opposite by design — it lives on the machine
running it, and is not shared with anything else.

## How is this different from searching my files?

A Memory processes source material and retains information for later retrieval. Syncing a
source and learning from it are separate steps: adding a source learns from it at once, but
what a later sync brings in waits for the Memory's next run. The [benchmarks](/evaluation/benchmarks/)
measure the local memory engine (`membase-ai[local]`), not hosted Memories or the hosted API.

Questions about API status codes, metadata filters or serving multiple users are covered in
[API troubleshooting](/build/reference/troubleshooting/).
