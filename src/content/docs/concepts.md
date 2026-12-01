---
title: "Concepts"
description: "Understand Memories, sources, files, connected apps and memory flows, and manage access or deletion."
---

Understand Memories, sources, files, connected apps and memory flows, and manage access or deletion.

Membase turns your material into memory that your assistant and connected AI apps can use.

![Sources feed a Memory, the Memory learns on a run, and the assistant, connected apps and your code read the result](/images/figures/how-it-fits-together.svg)

**Assistant.** Your built-in assistant, available on Home and through a connected Telegram
chat. It can use the memories and skills selected in its settings.

**Memory.** A named collection of information about a topic, such as project decisions or
reading notes. Set what it should keep, add sources, and choose a schedule if needed.

**Source.** Material a Memory learns from: a folder in Files, uploaded documents, selected
Notion pages, or conversations imported through the Membase browser extension.

**Files.** Your file manager. Organize documents into folders and connect a folder to a
Memory. The system folders `generated`, `assets`, `sources` and `trash` have separate purposes and controls.

**Connect.** Manage access for external AI apps and developer keys. Choose the Memories each
connection can use and revoke access when it is no longer needed.

**Studio.** Where you build memory flows: steps that read from or write into your Memories.
Its **Memory flows** tab holds the flows, and **Schedules** lists what runs on a timetable.

**Marketplace.** Browse skills and memory listings. A memory listing sells a Memory as
search: a buyer's AI searches it and gets the passages that match, never the whole Memory or its
files. Check what a listing includes, listed beside its price, before purchasing.

## What runs when

Adding a source to a Memory starts learning from it right away. Material that arrives later,
such as a sync or new files in a connected folder, is learned on the next run: select
**Learn now** on the Memory page, or set a schedule in its **Settings**. The status line under
the Memory's name says how the last run went, and **Report** shows what it did.
A document added through the API with `add_document` starts learning on its own; poll the
document until its `learning` status reads `succeeded`.

## Stopping and undoing

Access controls, deletion and billing have different effects. Read the confirmation for the
selected action; plan and purchase dates are shown in the relevant plan or purchase details.

| Action | Effect | Recovery |
|---|---|---|
| Switch off a Memory under **Use in** | removes that connection's access to the Memory | switch it on again |
| **Revoke…** an app | revokes its Membase approval | authorize the app again |
| **Revoke…** a developer key | stops subsequent requests using that key | create a new key |
| **Remove** a source from a Memory | stops that Memory reading the source | add the source again |
| **Pause** a schedule | stops future scheduled runs | resume the schedule |
| **Archive** a conversation | moves it out of the list; it stays readable and you can keep writing to it | **Unarchive** |
| **Delete…** a Memory | permanently removes its stored content and affects dependent memory flows or listings | cannot restore from Trash |
| **Delete conversation** | removes the transcript; previously saved memory is retained | cannot undo |
| **Delete everything** in Settings | removes account data; retains the sign-in identity | cannot undo |

Changing access does not remove content an external app has already received. Removing a
source from a Memory does not by itself erase information previously learned from it.
Review and edit learned content on the Memory page when needed.

### Before deleting

Read the affected items in the confirmation, including connected apps, memory flows and
subscriber access. Download data you want to keep and check for export warnings before
continuing. Deleting a Memory asks you to type its name; the account-data deletion flow
requires typing `delete everything`.
[Export and account-data deletion](/use/account-and-models/settings/).
