---
title: "Activity"
description: "Find a run, inspect its status and error, and decide what to fix before trying again."
---

Find a run, inspect its status and error, and decide what to fix before trying again.

Activity shows what ran in your account and how it ended: your memory flows (including each
memory's learning), your assistant and your sources' syncs. Use it when a memory did not learn,
a memory flow failed, or a schedule did not produce the expected result.

![Activity](/images/shots/activity-page.png)

## Find a run

1. Open **Activity**. **Overview** summarizes runs over its **Time range**: **Past 24 hours**,
   **Past 7 days**, **Past 30 days** (the default) or **All time**.
2. Choose **Runs**. Narrow by **Status**, **Kind** or
   **Run source**, or search for the run you need. **Kind** is *Agent run* (a memory's
   learning or another agent's run), *Memory flow run* (a canvas run) or *Source sync*.
3. Select a row to open its **Run details**. Check the status, timing, **Trigger** and the
   result or error.
4. **Export** downloads, as CSV, the runs in Overview's **Time range**; the filters on **Runs**
   do not narrow it.

A memory's **Report** and a memory flow's **Runs** tab also help you locate their runs.
A developer key's own request history is on [the key's page](/use/manage-your-memory/connect/#a-keys-page).

## Read the status

| Status | What to do |
|---|---|
| *Queued* | The run has not started yet; wait and check again. |
| *Running* | Work is in progress. Check again before starting a duplicate. |
| *Done* | Open the result and check that it did the work you expected. |
| *Failed* | Read the error, fix its cause, then try again from the memory or memory flow. |
| *Refused* | It was stopped before it did any work. Check the reason — a model, AI credits, a limit or access — before retrying. |
| *Canceled* | Someone or something stopped it. |

A successful source sync means material arrived. It does not mean a memory learned it;
return to the [memory](/use/manage-your-memory/memory/) and press **Learn now** if needed.

## Troubleshoot learning that failed

- If the error names the model, check [AI Setup](/use/account-and-models/ai-setup/) and the memory's model setting.
- If it names a source or its authorization, open that source and restore access, then sync it.
- If a scheduled run never appeared, check that the [schedule](/use/automate-and-troubleshoot/schedules/) is not
  paused and that you are reading its UTC time correctly.
- If the list is empty, widen the time range and clear the filters before concluding no run exists.

A scheduled run can finish even if its Telegram delivery fails. Inspect the run first, then
check the connected chat using the [Telegram guide](/use/use-your-assistant/telegram/).
