---
title: "Billing and limits"
description: "What a project pays for, how the balance works, what happens when it is too low, how to cap one project's spending, and the storage and rate limits."
---

What a project pays for, how the balance works, what happens when it is too low, how to cap one project's spending, and the storage and rate limits.

:::note[Preview]
Organizations and projects are in preview, and the API on these pages can change. The preview
is on by default. You can turn it off for your account in **Settings › Labs**.
:::

Three words are used for money. The **balance** is the money the organization has left. You
**add funds** to raise it. A **monthly cap** limits what one project can spend.

## What costs money

| Call | Charged |
|---|---|
| A search (`POST /v1/search`) | yes |
| A write (`POST /v1/memories/add`) | yes |
| A write repeated with the same `idempotency_key` | no |
| Creating, listing, reading and deleting memories | no |
| Listing, reading and forgetting entries | no |
| A call that failed | no |

The prices of a search and a write are on the organization's **Billing** page. They are also
shown next to **Search** and **Add entry** in the app. A search or a write you make in the app
costs the same as one from your server.

There is no free usage and no subscription. A project spends what the organization has paid.

## The balance

The **organization** has one balance. All its projects spend from it.

- **Add funds** on **Billing**: $5 to $1,000 at a time, by card or with USDC. The owner and
  admins can add funds. Members can view the page.
- **Billing** shows the balance, this month's spending, each project's spending, and past
  payments.
- **Usage**, in a project, shows that project's searches, writes and failed calls by day, with
  the reasons for the failures.

## When the balance is too low

Membase checks the balance **before** a search or a write runs. If it cannot pay for the
call, the call returns `402 payment_required` with `details.reason: "credits"`. Nothing is
searched, written or charged. (`credits` here means the balance. There is no separate credit
system.)

- Free calls still work. Your server can still list and read.
- Your data is not changed or removed.
- Calls work again as soon as you add funds.

When your server gets a `402`, answer the user without memory. Monitor for `402` yourself.
Membase does not email you when the balance is low.

## Cap one project's spending

A project can have a monthly cap: the most it can spend in a calendar month. Set it on **Billing**, in whole dollars. Leave it empty for
no cap.

- When a project reaches its monthly cap, its searches and writes return `402 payment_required` with
  `details.reason: "project_cap"`. This happens even if the balance is not empty.
- Other projects are not affected.
- The month starts on the first day, UTC. The count resets then.
- A new cap applies from the next call.

Use a cap on staging and on experiments, so that a bug cannot spend the money production
needs.

## Storage

Each project has a storage limit. It counts the bytes of the entries' text. **Usage** shows
the amount used and the limit.

A write that would go over the limit returns `402 storage_full`. `details` has `used_bytes`
and `quota_bytes`. To free space, forget entries or delete memories. The limit goes up as the
organization's total payments go up.

## Rate limit

Requests are limited per minute. The limit is for the whole **organization**: all project keys
in all projects share it. **Usage** shows the limit. It goes up as the organization's total payments
go up.

Over the limit, a call returns `429 rate_limited` with `details.retry_after_seconds`. Wait
that long, then retry. A batch job and your live traffic share the limit if they are in the
same organization, so slow the batch job down.

## Other limits

| | Limit |
|---|---|
| An entry | 20,000 characters |
| A search question | 2,000 characters |
| Results of one search | 50 |
| Active project keys in a project | 50 |
| Projects in an organization | 10 |
| Organizations one person owns | 3 |
| People in an organization, including open invitations | 20 |
| Requests kept in a project's log | the latest 500 |
