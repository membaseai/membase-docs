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
your sign-in identity, and show and copy your **Account ID** (your wallet address on a wallet account, otherwise the
account's own id) when contacting support.
**Sign out** ends your current session.

## Appearance

Pick **Light**, **Dark** or **Match system**.

## Plan & usage

Review your plan, your **Storage** used against its quota, and your **AI credits** used (a paid plan's
renew each period; the Free plan's 50 are a one-off allowance). A chat message on the Membase model uses 1 credit; learning uses 1 per file it reads,
up to 10 a run; your own model key or Claude or ChatGPT account uses none. When credits run
out, your memory stays readable, but learning and chat that use the Membase model pause until
you have credits again.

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

A paid plan can be paid by card or in USDC; **Upgrade** offers both.

- **By card**: a monthly or yearly charge on Stripe's checkout page, with any tax that applies added at
  checkout. It renews on the same card until you cancel. **Manage billing** updates the card
  and shows invoices.
- **In USDC**: on Base, or on another network when the payment dialog offers one. Your wallet signs one payment, which is kept as a deposit and drawn one
  month at a time. The plan renews by itself while the deposit lasts. You can add months to it
  at any time. If you turn auto-renewal off, the part of the deposit never drawn goes back to
  your wallet when the month ends. On Base you only sign, with no gas to pay; on BSC the first
  payment needs a one-time approval, which costs a little BNB for gas.

Plans and prices are on [membase.com/pricing](https://membase.com/pricing).

## Transactions

Review payments sent and received, each with its receipt, including plan payments and
marketplace purchases.

## Data & export

Select **Download** beside **Export account data** to download a ZIP archive of your account:
sources, files, memories and their entries, your assistant and memory flows.

Check the result message. If it says *Export downloaded without your files and memory
entries*, the archive is incomplete: wait briefly and export again to include them. Check the
archive contains the data you need before using it as a backup.

If export is unavailable or fails, resolve the error before deleting data you want to retain.

## Delete everything

**Delete everything…** at the bottom of Settings opens a two-step confirmation. It removes
your memories and their entries, your assistant and your memory flows, all files including
Trash, sources and their credentials, and connected AI apps and their access. The dialog also
says how many marketplace subscribers lose access. Your sign-in identity is retained.

1. Review the consequences and select **Download** to save an export. An export missing your
   files and memory entries is not marked as a completed backup in this flow. Export again to include them,
   or explicitly choose **Continue without downloading** if you do not need a backup.
2. Continue to the final confirmation, type `delete everything`, then select **Delete everything**.

> Account-data deletion cannot be undone. Keep and verify any export you need before confirming.
