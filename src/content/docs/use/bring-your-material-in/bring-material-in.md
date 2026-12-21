---
title: "Bring your material in"
description: "Choose how to bring in files, Notion pages or captured conversations, and learn when a Memory reads them."
---

Choose how to bring in files, Notion pages or captured conversations, and learn when a Memory reads them.

Choose the source that fits your material. Files, uploads, Notion and captured conversations
feed a Memory through its Add card. Adding a folder, an upload, a Notion workspace or the extension starts
learning right away; material that arrives later is learned on the next run. Talking to your assistant
follows a different path: it can save what matters during the conversation.

![Material arrives when a source is added or synced; the Memory learns it on a run; then it is in memory](/images/figures/sync-then-learn.svg)

| Way in | Good for | Where |
|---|---|---|
| A folder in your Files | a project, a vault, anything already on disk | memory page › Add card › **Your Files › Choose** |
| Upload | a handful of files | memory page › Add card › **Upload files › Upload** |
| [Notion](/use/bring-your-material-in/notion/) | pages and databases | memory page › Add card › **Notion** (where available) |
| [Obsidian](/use/bring-your-material-in/obsidian/) | a vault of Markdown notes, as a zip | memory page › Add card › **Upload files › Upload** |
| [Browser extension](/use/bring-your-material-in/browser-extension/) | your chats with other assistants | memory page › Add card › **Membase extension** |
| Talking to your assistant | what you tell it, decide with it, ask it | Home, or Telegram |

## A folder in your Files

Press **Choose** on *Your Files*. The Files browser opens inside the dialog: browse, tick one or
more folders, and confirm in the footer. The memory starts learning the folder at once. The
folder is read in place, so anything you later add to it is picked up on the memory's next run.
A folder the memory already reads says *reading*.

If the files are not in your Files yet, put them there first from the Files page, or upload.

## Upload

Press **Upload** on *Upload files* and drop the files. They land in a folder named
“<memory name> uploads” (“… uploads (2)” if that name is taken) at the top of your Files, which
is connected as a source on the spot; the memory starts learning them as soon as they are
added. Accepted: text formats (`.md`, `.markdown`, `.mdown`,
`.txt`, `.csv`, `.json`, `.jsonl`, `.yaml`, `.yml`); PDFs and images, which need a model (if
none is available, the dialog sends you to [AI Setup](/use/account-and-models/ai-setup/)); and `.zip` archives, which are unpacked into a
folder. Office files (`.docx`, `.xlsx`, `.pptx` …) are refused: convert them to PDF or Markdown
first. Each file can be up to 32 MiB. The dialog tells you before sending if a file is not accepted.

## Notion

Connect a workspace, select the pages or databases the Memory should read, and add them.
A sync fetches those pages; once they have arrived, select **Learn now** on the Memory. Follow the
[Notion guide](/use/bring-your-material-in/notion/) for authorization, page selection, updates and disconnection.

## Membase extension

The Membase browser extension captures your conversations with other assistants and
hands them to a memory as a source.

1. Press **Connect** on *Membase extension*. A **Connect Membase extension** dialog opens; if the
   extension is not installed yet, use its **Get the extension** link and sign the extension in
   to the same Membase account.
2. Press **Connect extension** and confirm the request if asked. The door says *Added*, the
   source appears in the Add card and learning starts; syncing continues in the background.
3. When the sync finishes, select **Learn now** to learn the conversations it brought in.

If your account already has this connection (another memory uses it, say), the door says
**Add**; press it to add the same source to this memory.

A memory over your conversations keeps memory about *you*: what you asked, decided, adopted. It
does not restate what an assistant explained. Its instruction is a filter on the chats, not a
subject: *acme* keeps what the chats say that bears on Acme, not a description of Acme.

## Talking to your assistant

Your assistant can retain relevant information from conversations on Home or Telegram.
A *Saved to memory* indication shows when information has been saved. Review the assistant's
memory on the Memory page; do not assume every message has been stored as a memory entry.

The [browser extension guide](/use/bring-your-material-in/browser-extension/) covers setup and missing conversations.

## Then learn

Adding a source starts learning. For material that arrives later, select **Learn now** on the
Memory page or set a schedule in **Settings**. See [Memory](/use/manage-your-memory/memory/).
