---
title: "Marketplace"
description: "Browse skills and listed memories, manage your purchases and subscriptions, and list a memory."
---

Browse skills and listed memories, manage your purchases and subscriptions, and list a memory.

Browse skills and listed memories. Check the listing type, what it offers, its price and the
number of searches per 30 days before subscribing.

![Marketplace, Memory tab](/images/shots/marketplace-memory.png)

Marketplace has four tabs:

1. **Memory.** Search the listed memories and open one to review its details.
2. **Skills.** Browse skills, or see your own under **Your skills**.
3. **Your listings.** Manage the memories you list. **List a memory** creates a listing.
4. **Purchases.** What you have bought or subscribed to.

## Memory listings

A listing sells a **memory, as search**. The subscriber's AI searches it and gets the passages
that match, as it would search a memory of its own. It cannot list the memory out whole or open
its files and documents, never writes to it, and reaches no other memory of the seller's. Two
earlier kinds are no longer offered but still show for the people who bought them:

| Type | What you receive |
|---|---|
| Memory (search) | Access that may only search that one memory: `search_memories` (and `search_media` for photos and video) over MCP, `POST /v1/search` over REST. Matching passages, never the whole memory or its files. Valid 30 days per payment, with the number of searches per 30 days shown on the listing; renew to continue |
| Snapshot (no longer offered) | A frozen copy of the listed entries at purchase time; later seller edits do not change it |
| Live memory (no longer offered) | Read access to the seller's memory for the subscription period |

![The seller's memory stays in the seller's account and Membase searches it; the listing sells it as search; each subscriber searches with their own access and gets matching passages, never the whole memory; deleting the listing cuts every subscriber off at once](/images/figures/agent-endpoint.svg)

Every search checks the subscription: it must be active and unexpired, the listing not
suspended, and the period's searches not used up. If any of these fails, the search is refused.
When the searches are used up, it says *This subscription's N searches for the period are used
up; they renew when the next period starts.*

Open a listing to read what it offers, its samples and its price. The seller can revoke
access; a paid period does not guarantee access after the seller revokes it.

### Subscribing

Press **Subscribe** on the listing. Review the confirmation, including the search limit. Paid
listings open your wallet to sign a USDC payment; the subscription starts only after payment
succeeds. It lasts 30 days, and renewing takes another payment (**Renew**).

Once you subscribe, tick the memory on a developer key in **Connect**, and that key's searches
include it. Each search counts against the period. When the subscription ends, is canceled, or
the seller revokes it, the key stops reaching it at its next search; your own memories keep
answering.

![Purchases](/images/shots/marketplace-subscriptions.png)

Use **Purchases** to review status and access dates, and open snapshot entries.

A subscription also appears as a *Subscribed* tile on your Memory page:

![A subscribed memory](/images/shots/memory-subscribed.png)

Its page shows the seller and access period. **Read by** assigns it to one of your memory flows
(one at a time: turning on another moves it). **Read from an AI app** gives its MCP address
when available. **Search from your code** points you to your developer keys, where you tick it.
You cannot edit the seller's memory. Review the confirmation before **Unsubscribe…**: your
access ends at once, and the paid period is not refunded.

### Listing a memory

1. Select **List a memory**, or open a memory's **Settings**, open **List on Marketplace** and
   press **List**.
2. Select the memory and fill in the **Listing name**, **Description** and sample.
3. Set the price and the **Searches per 30 days**. A paid listing needs a wallet in **Paid to**.
4. Review the details, then press **List** to put it on Marketplace.

![Listing a memory](/images/shots/marketplace-list-dialog.png)

Manage listings under **Your listings**: **Edit**, **Subscribers** (where you can **Revoke** one),
**Hide** (it leaves Marketplace; current subscribers keep their access) and **Delete listing**
(every subscriber's access is revoked immediately; the memory itself is untouched). On the
memory's side, its **Settings** show the listing too. A new price or search limit applies to
subscriptions bought from then on. Deleting the memory itself also takes it off Marketplace:
every listing selling it goes, and every subscriber loses access at once.

## Skills

Under **Skills**, **Browse** lists skills on Marketplace and **Your skills** lists the skills
you installed or listed. Review a skill before installing it; once installed, your memory flows
can use it.
