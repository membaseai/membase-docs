---
title: "Obsidian"
description: "Bring an Obsidian vault into a Memory: zip the vault, upload it, see what was read and what was left out, and update it later."
---

Bring an Obsidian vault into a Memory: zip the vault, upload it, see what was read and what was left out, and update it later.

An Obsidian vault is a folder of Markdown notes on your computer. Zip it, upload the zip to a
Memory, and the Memory learns your notes. Membase unpacks the zip into a folder in your
[Files](/use/bring-your-material-in/files/) with the vault's own folders inside it.

You need a Memory and the vault's folder on your computer.

## Zip the vault

1. Find the vault's folder. In Obsidian, right-click any note and choose **Reveal in Finder**
   (macOS) or **Show in system explorer** (Windows, Linux), then go up to the vault's top folder.
2. Compress it. On macOS, right-click the folder and choose **Compress**. On Windows,
   right-click it and choose **Compress to** › **ZIP File** (on Windows 10, **Send to** ›
   **Compressed (zipped) folder**).

Zip the whole vault as it is. You do not need to remove Obsidian's own folders first; see
[what is left out](#what-is-read-and-what-is-left-out).

To bring in part of a vault, zip only the folders you want.

## Upload it to a Memory

1. Open the Memory. Under **Add to this memory**, press **Upload** on **Upload files**.
2. Drop the zip and press **Upload**. When it finishes, its row says how many files were
   unpacked and where, for example *Unpacked 212 files into …*, followed by anything skipped.
3. Close the dialog. The folder is now a source of this Memory and learning starts on its own:
   *Source added. Learning now.*

When learning finishes, inspect **Your memory** or ask about your notes. A new Memory is **Fast** unless
you chose **Full** when you made it ([Fast and Full](/use/manage-your-memory/memory/#fast-and-full)). A Fast one keeps your notes' own text and is ready in under
a minute; a Full one has AI read each note, a few seconds apiece: allow around ten minutes for a
hundred notes.

The vault lands in the Memory's uploads folder, in a folder named after the zip. To keep it
somewhere else, upload the zip on the Files page instead, then open the Memory and press
**Choose** on **Your Files** to add that folder as a source.

## What is read and what is left out

| In the vault | What happens |
|---|---|
| Notes (`.md`) and text files (`.txt`, `.csv`, `.json`, `.yaml`) | Read, in the folders they were in. |
| Links between notes (`[[Note]]`), tags and properties | Stay in the note as you wrote them. The Memory reads them as text. |
| Images and PDFs | Read when your account has a model that can read them (see [AI Setup](/use/account-and-models/ai-setup/)). Otherwise skipped, and counted as *need a model*. A Memory marked **Fast** keeps the text of your notes and does not read images. |
| Canvases (`.canvas`), Bases (`.base`), SVG drawings (`.svg`), audio and other file types | Skipped, and counted as *unsupported*. |
| Videos | Skipped, and counted as *could not be placed*. Only a Photos & videos Memory reads video. |
| `.obsidian/`: settings, themes, and every plugin's files and saved keys | Left out. Never uploaded into your Files. |
| `.trash/`: notes you deleted in Obsidian | Left out. |
| Any other file or folder whose name starts with a dot | Left out. |

Two kinds of note are read that you may not want in a Memory. Leave their folders out of the
zip:

- **Templates.** A template is a note like any other, so it is read with its placeholders
  (`{{date}}`, empty properties) and can turn up in answers.
- **Excalidraw drawings.** They are saved as `.md` files, so they are read as notes.

## Limits

| | Limit |
|---|---|
| The zip file | 32 MB |
| Entries in the zip (files and folders, including the hidden ones that are left out) | 2,000 |
| One file inside it | 32 MB |
| Everything unpacked | 256 MB |

A vault over a limit is refused whole, with the reason. Zip its top-level folders separately
and upload them one by one, or leave large attachments out.

## Keep it up to date

Membase does not watch your vault. To bring in new and changed notes, zip the vault again
under the same file name and upload it to the same Memory. The dialog says the name is already
there: choose **Replace**. Each note replaces the one of the same name, and the Memory learns
again.

A note you deleted or renamed in Obsidian is not removed by a new upload; the old one stays
in Files. Delete it there. To remove what the Memory already learned from it, use the
[Memory's editing and deletion controls](/use/manage-your-memory/memory/).

**Keep both** unpacks into a second folder beside the first, so the Memory would read every
note twice.

## If something looks wrong

| What you see | What to do |
|---|---|
| The upload is refused for size or for the number of entries | See [Limits](#limits): zip folders separately, or leave attachments out. |
| *skipped … need a model* | Images and PDFs need a model. Set one up in [AI Setup](/use/account-and-models/ai-setup/), then upload again and choose **Replace**. |
| *skipped … unsupported* | Those file types are not read. Notes are not affected. |
| *skipped … could not be placed* | Videos, and any file the folder refused. Notes are not affected. |
| A note titled in Chinese, Japanese or Korean is listed as `untitled` in the source | The note is there, and Files shows its real title. Only its address in the list is shortened. |
| Notes arrived but answers have not changed | Wait for learning to finish, or press **Learn now** on the Memory. |
| Fewer files than you expected | Hidden files and folders are left out by design. Check the skipped count on the upload's row for the rest. |
