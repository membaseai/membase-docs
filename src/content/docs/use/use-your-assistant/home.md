---
title: "Home"
description: "Your conversation with the Assistant: the rail, the entry cards, the composer, and the Telegram chat."
---

Your conversation with the Assistant: the rail, the entry cards, the composer, and the Telegram chat.

Home is your conversation with the Assistant. Everything else in the product feeds this page.

![Home](/images/shots/home-anatomy.png)

1. **Navigation.** The left rail. Flat items first, then a *Build & connect* group. The
   switcher above it changes between **Personal** and your [organizations](/projects/).
2. **New conversation.** Starts a draft row at the top of the conversation list. The first
   message turns it into the real conversation.
3. **Entry cards.** **Create memory**, **Marketplace**, **Connect AI** and **View agents**
   open their pages. **Your memories** below them shows your most recently updated memories,
   with **View all**.
4. **The composer.** The conversation box; its placeholder reads *Message your assistant…* and
   `@` mentions a memory or file. Enter sends, Shift+Enter breaks a line.
5. **Setup guide.** The compass button replays the first-run guide.

## The conversation rail

**Conversations** lists your conversations grouped by day: Today, Yesterday, Previous 7 days,
then by month. **Search conversations** filters them by title. Each row's menu offers
**Rename**, **Branch**, **Archive** and **Delete conversation**. Archived conversations fold
away under **Archived** at the bottom; they stay readable, and sending a message to one
continues it. Their menu offers **Unarchive** and **Delete conversation**, which asks for
confirmation.

At the foot of the rail, **Telegram** holds the assistant's Telegram chat. **Connect Telegram**
opens the connection steps; once connected, the row reads *Telegram · @yourbot* and opens a
read-only view of that chat. See [Telegram](#telegram) below.

## The box

The three things you change mid-conversation sit along the bottom edge of the box: the model
source, the memories to consult, and the skills. Send is at the right.

| Key | Does |
|---|---|
| Enter | send |
| Shift+Enter | new line |
| ↑ | recall your last question |
| Esc | stop the current reply |
| ⌘⇧O | new conversation |

## The transcript

![A conversation](/images/shots/home-conversation.png)

1. **Your message.** In a bubble on the right.
2. **The answer.** Rendered under the assistant's mark and name, and it says which memory it
   comes from. When the turn was counted reading a memory, *Searched* under it names that memory.

When the assistant ran tools during the turn, a folded **activity** line under the answer lists
them. A turn that only read your memory, which the assistant does before it answers, has none.

A day separator heads each day; answers also show their time beside the assistant's name. Hovering a message shows **Copy**, **Retry**,
**Edit & resend** and **Branch**. Under an answer you may also see memory traces such as
*Saved to memory* or *Recalled an earlier conversation*. A *New reply* pill appears when an
answer lands while you have scrolled up.

## Assistant settings

The **Assistant settings** button (the sliders icon) beside **Telegram**, at the foot of the conversation rail,
opens its settings as a dialog over the conversation (`/?settings=assistant` opens it too). One
scroll, no tabs, every field saved as it changes: the model card (which source answers and
which model), name, instructions, memories, skills, and its Telegram chat.

## Telegram

Use the **Telegram** row below the conversation list to open a connected Telegram chat or
connect a new one. It shares the assistant's memory but keeps a separate conversation.
The [Telegram guide](/use/use-your-assistant/telegram/) covers setup, scheduled results and disconnection.

## Three verbs

| Verb | Effect | Reversible |
|---|---|---|
| **New conversation** | opens a conversation | – |
| **Archive** | moves it under **Archived**; still readable, and sending to it continues it | yes, **Unarchive** |
| **Delete conversation** | deletes the transcript; previously saved memory is retained | **no** |

## If something looks wrong

Look up the word on screen.

| It says | What it means | Do |
|---|---|---|
| *AI is unavailable* | no model source | press **Open AI Setup**, then **Connect** a model key or a Claude or ChatGPT account |
| *AI credits used up* | your AI credits are spent, whichever AI you use (a paid plan's for this month, and the notice says when they are back; the Starter plan's 50 are one-off) | **Use balance** or **Add balance** ([Balance](/use/account-and-models/settings/#balance)), or **Upgrade** |
| the reply spins | first reply after a quiet period wakes the assistant | wait; if it does not land, **Retry** |
| *New reply* pill | an answer landed while you scrolled up | click it |

