---
title: "Browser extension"
description: "The Membase browser extension, which captures the person's conversations with other assistants and hands them to a Memory as a source."
---

The Membase browser extension, which captures the person's conversations with other assistants and hands them to a Memory as a source.

**Membase extension** is a browser extension. It captures the person's conversations with other
AI assistants as they happen and hands them to Membase, where a Memory reads them as a
source. Use this to bring conversations into memory. To let an AI app read existing memory, follow
[Connect your AI](/connect/).

* Chrome Web Store: [Membase](https://chromewebstore.google.com/detail/edmncknbiihfoakimejbepnaeemaaamf)

## What it captures

Conversations the person has with assistants in the browser. The capture is encrypted with
the person's own key before it leaves the browser, and only that key can read it back, so the
platform sees nothing it was not handed. Which
assistants are captured is the extension's own setting.

## Connecting it to a Memory

In the app, on a Memory's page, the Add card has a door for it:

1. Press **Connect** on *Membase extension*. A **Connect Membase extension** dialog opens. If the
   extension is not installed yet, use the dialog's **Get the extension** link and sign the
   extension in to the same Membase account as the app.
2. Press **Connect extension** and confirm the request if asked (if you signed in with Google, email
   or X, there is nothing to confirm). If the extension has not saved any conversations for this account
   yet, the dialog says so and lists what to do; press **Check again** once it has. Otherwise the
   source is added to this Memory at once and learning starts: the door says *Added* and the
   source appears in the Add card.
3. Syncing continues in the background; you can close the dialog. When the sync finishes, a
   toast says *Sync complete*; press **Learn now** to learn the conversations it brought in.

If the account already has this connection, for example because another Memory uses it, the door
says **Add** instead of **Connect**; pressing it adds the same source to this Memory.

From then on the captured conversations reach the source; the Memory reads them on its next
run (**Learn now** or its schedule). The source's own page
shows a status word (*Syncing…*, *Sync failed*, *Needs reauthorization*) and **Sync now** (**Retry**
after a failed sync), **Reauthorize** or **Reconnect** when they apply, plus **Manage…**, and
**Delete…** in its **⋯** menu; see [Bring your material in](/use/bring-your-material-in/bring-material-in/).

## Writing the instruction

A Memory over conversations keeps memory about *the person*: what they asked, decided,
adopted. It does not restate what an assistant explained. Its instruction is a **filter on
the chats, not a subject**: *acme* keeps what the chats say that bears on Acme, not a
description of Acme. An instruction written as a topic produces a log; written as a
filter it produces the standing facts the person would want any other assistant to know.

## If something looks wrong

| It says | What it means | Do |
|---|---|---|
| the dialog says “The extension hasn't saved any conversations for this account yet.” | the extension is not installed, not signed in to this account, or has captured nothing | follow the steps the dialog lists, then press **Check again** |
| *Added*, but the dialog says “No conversations have synced yet. Check that the extension is signed in to this account…” | nothing has been uploaded for this account yet | make sure the extension is signed in to the same account as the app and has captured conversations, then press **Sync now** |
| *Added* but the Memory learns nothing | no conversation has been uploaded yet, or the Memory has not run since the sync | check the extension's own log; press **Learn now** |
| the Memory reads like a log of what assistants said | the instruction is a topic | rewrite it as a filter on the chats |
| *Needs reauthorization* | the extension's credential expired | **Reauthorize** on the source page |
