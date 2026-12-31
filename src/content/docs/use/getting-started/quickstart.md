---
title: "Your first Memory"
description: "Create a Memory, add your notes, let it learn, and verify what it learned before connecting another AI."
---

Create a Memory, add your notes, let it learn, and verify what it learned before connecting another AI.

By the end of this page you will have a Memory that has learned from your own notes, and
you will know how to use it in an AI.

You need a Membase account and a small Markdown or text file with a fact you can check, such
as “The Lumen launch is on 15 October.” Learning in a Full memory uses your AI
credits, on the Membase model or on your own AI; a Fast memory uses none. If the memory says
*Learning paused · AI credits used up*, choose a plan or
[add balance](/use/account-and-models/settings/#balance). If a run reports that no model is
available, follow [AI Setup](/use/account-and-models/ai-setup/).
Connecting Claude at the end is optional and requires a Claude account.

## 1. Create a memory

On a new account the [Setup guide](/use/getting-started/first-run-guide/) opens by itself and walks
the same path; follow it, or close it with × and follow the steps below.

1. Open **Memory** in the left rail. A new account already has the **Assistant** tile and an
   empty memory called *My memory*. You can use that one, or make a new one for this test.
2. Press **Create memory** ①.

![Memory page on a new account](/images/shots/memory-home-empty.png)

3. Give it a name ①. Leave **Keeps** on **Notes & documents** and **Mode** on **Fast**
   ([Fast and Full](/use/manage-your-memory/memory/#fast-and-full)). Under *What should it keep?*, leave
   **Anything useful** or pick another. Press
   **Continue** ②. The next step asks where the memory should learn from; press **Skip for now**
   to add from the memory's page, as below.

![New memory dialog](/images/shots/new-memory-dialog.png)

You are on the memory's page. Its hero shows the name, a **Learn now** button that is still disabled,
**Settings** and **Delete…**.

## 2. Add something to it

The **Add to this memory** card ③ includes **Membase extension**, **Upload files** and
**Your Files**. Where available, **Notion** is another option; this walkthrough uses a file.

![A memory's page](/images/shots/memory-page.png)

1. Press **Choose** on *Your Files*. The **Choose from Files** browser opens.
2. Tick the folder that holds your project files and confirm in the footer. If your files are
   not in Files yet, press **Upload** on *Upload files* instead; they land in a folder named
   “<memory name> uploads” (listed as a source by its path, such as
   `acme-pilot-uploads`). No file at hand? Press **Try a sample**.
3. The Add card now lists the folder, and a toast says *Source added. Learning now.*
4. The status line under the name says *Starting · 0s*, then *Learning · 12s* (with *N files left* when
   several are queued), and finally *Learned just now · Report*.

> Adding a source starts learning right away. Material that arrives later, such as new files
> in the folder, is learned on the next run: press **Learn now** ① in the hero, or set a
> schedule in **Settings**.

## 3. Use it in your AI

First, check **Your memory** below the Add card. Open a result and confirm it reflects your
notes. On **Home**, ask the assistant a specific question, such as “When is the Lumen launch?”
If that Memory is not available to the assistant, select it in the assistant’s settings on Home
(the **Assistant settings** button beside **Telegram**, at the foot of the conversation rail).
Check the answer against your file. If the run failed, open **Report** and resolve that error
before connecting an external app.

### Optional: use it in Claude

For other clients, use [Connect your AI](/connect/).

1. Open **Connect** in the left rail. Apps you have not connected say **Set up** on their tiles.

![Connect page](/images/shots/connect-page.png)

2. Pick **Claude**. A **Set up Claude** dialog opens with the connector address and numbered steps.

![Claude's connector URL and steps](/images/shots/connect-claude-steps.png)

3. Follow those steps in Claude. The third one sends you back to Membase to approve access.
   *All your memories, including new ones* is on by default. Leave it on, or switch it off and
   tick only the memory you just made. Press **Approve access**.
4. Back in Claude, open **+ → Connectors** in a chat and switch Membase on.
5. Ask a question about your project. Claude reaches for your memory on its own.

After approval, the dialog's live step says *Claude connected*, and Claude moves from the tiles
to the **AI apps** list on Connect. Authorization confirms permission; the answer from your
notes confirms that the integration works. The app’s page shows what it reads under
**Memories it can use**; switch off *All your memories, including new ones* there to choose
memories one by one, at any time.

The same memory answers on Home, too. Ask your assistant and it says which memory the answer came from:

![The assistant answering from the memory](/images/shots/home-conversation.png)

## What next

- [Keep it up to date on a schedule](/use/manage-your-memory/memory/#settings)
- [Use it in ChatGPT, Cursor or another app](/use/manage-your-memory/connect/)
- [Bring in more: uploads, Notion, your chats with other assistants](/use/bring-your-material-in/bring-material-in/)
- [Reach your assistant on Telegram](/use/use-your-assistant/home/#telegram)
