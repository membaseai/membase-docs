---
title: "Settings"
description: "Manage your account, appearance, plan, payments, exports and account-data deletion."
---

Manage your account, appearance, plan, payments, exports and account-data deletion.

Manage your account, plan and data. Settings opens from the account card at the bottom of the
sidebar.

![Settings](/images/shots/settings-page.png)

## Account

Set or edit your display name (**Set name** / **Edit name**), add or change your photo, check
your sign-in identity, and show and copy your **Account ID** when contacting support.
**Sign out** ends your current session.

## Appearance

Pick **Light**, **Dark** or **Match system**.

## Plan & usage

Review your plan, your **Storage** used against its quota, and your **AI credits** used.

| Plan | AI credits |
|---|---|
| Starter | 50, once |
| Standard | 500 a month |
| Pro | 1,500 a month |

One credit is about one chat message, on any AI. Learning in a Full memory, full search and
the API use credits too, by how much work they do. Your own AI (a model key, or your Claude or
ChatGPT account) pays for the model; credits pay for the computing behind each reply and each
learning run, so they are used either way. Learning in a
[Fast memory](/use/manage-your-memory/memory/#fast-and-full) uses none. The hint beside **AI credits**
says when they renew. Several months bought at once bring a month's credits each month.

When credits run out, your memory stays readable. Chat says *AI credits used up* and offers the
ways to continue. Learning stops between two files, keeps what it learned, and carries on by
itself when you have credits again. A full search answers as a fast one.

### Balance

A balance lets you keep working after your plan's AI credits are used up. **Add balance** adds
$10, $25, $50 or $100, paid by **Card** or in **USDC**, and what you add is valid for 12 months.
If a card payment is charged tax, your balance still gets the full amount you chose.

After your first payment, three settings appear under **Balance**:

- **Use balance for chat and learning** is off until you turn it on, so nothing in the app
  spends your balance unnoticed. Ticking **Use it when AI credits run out** in the Add balance
  dialog turns it on.
- **Use balance for API** is on from the start. It covers developer keys made for
  [*My app*](/use/manage-your-memory/connect/#create-a-key).
- **Monthly limit** is the most your balance gives in one month. **Change** sets it, up to your
  account's maximum.

The plan's credits are always used first; the balance is used only when they are gone.

Select **Upgrade** to view available plans and their terms, monthly or yearly. Check the
confirmation before making a payment or changing your plan.

- An upgrade applies after payment succeeds.
- A scheduled downgrade keeps the current plan until the date shown. **Keep current plan**
  cancels that scheduled change.
- **Turn off auto-renewal** stops the plan from renewing. You keep your plan until the period
  ends, with no refund for the rest of it. Until then, **Turn on auto-renewal** undoes it.
- **Add months** pays ahead on the plan you have.
- If usage exceeds the new storage quota, additional writes may be blocked. Files are not
  automatically compressed to fit. Export data you want to keep before removing files.

### Paying for a plan

A paid plan is paid by card at checkout.

- **By card**: a monthly or yearly charge on Stripe's checkout page, with any tax that applies added at
  checkout. It renews on the same card until you cancel. **Manage billing** updates the card
  and shows invoices.
- **Other payment methods**: if the payment dialog offers one, follow the steps shown there.

Plans and prices are on [membase.com/pricing](https://membase.com/pricing).

## Transactions

Review payments sent and received, each with its receipt, including plan payments, balance
top-ups and marketplace purchases.

## Labs

Features in preview, each with a switch. Turning one on or off affects your account only.
**Organizations and projects** is on by default. See
[Organizations and projects](/projects/).

## Data & export

Select **Download** beside **Export account data** to download a ZIP archive of your account:
sources, files, memories and their entries, your assistant and memory flows.

Check the result message. If it says *Export downloaded without your files and memory
entries*, the archive is incomplete: wait briefly and export again to include them. Check the
archive contains the data you need before using it as a backup.

If export is unavailable or fails, resolve the error before deleting data you want to retain.

## Delete everything

If you own an organization, [delete it first](/projects/access-and-team/#delete-a-project-or-an-organization).

**Delete everything…** at the bottom of Settings opens a two-step confirmation. It removes
your memories and their entries, your assistant and your memory flows, all files including
Trash, sources and their credentials, and connected AI apps and their access. The dialog also
says how many marketplace subscribers lose access. Your sign-in identity is retained.

1. Review the consequences and select **Download** to save an export. An export missing your
   files and memory entries is not marked as a completed backup in this flow. Export again to include them,
   or explicitly choose **Continue without downloading** if you do not need a backup.
2. Continue to the final confirmation, type `delete everything`, then select **Delete everything**.

> Account-data deletion cannot be undone. Keep and verify any export you need before confirming.
