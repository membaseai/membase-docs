---
title: "Test and debug"
description: "Try a write and a search without code, check that two memories are separate, read the request log, and find out why a search is empty or a call failed."
---

Try a write and a search without code, check that two memories are separate, read the request log, and find out why a search is empty or a call failed.

:::note[Preview]
Organizations and projects are in preview, and the API on these pages can change. The preview
is on by default. You can turn it off for your account in **Settings › Labs**.
:::

You use two pages of a project. **Memories** shows one memory and lets you try calls by hand.
**Requests** lists the calls your project keys made.

## Try it without code

Open **Memories**. Select **Create test memory**, or open a memory your server created. A test
memory is a normal memory whose ID starts with `test_`. It uses the same data and billing.

- **Entries** lists the entries, newest first. Select one to see its entry ID and times. **Add
  entry** writes a new one.
- **Search** runs a search on this memory. Below the results you see:
  - the status and the server time, such as `200 · 41 ms`;
  - **Show the raw response**: the JSON your server would get from `POST /v1/search`;
  - **Show the code**: the same request as curl, Python or TypeScript.

**Add entry** also has **Show the code**. Paste the code into a terminal where your project
key is set, and you make the same call from outside the app.

A search or a write here costs the same as any other.

## Check that memories are separate

Do this before real users arrive. Do it again when you change how your server picks `memory`.

1. Create two test memories, `test_a` and `test_b`.
2. Add an entry to `test_a` with a word that appears nowhere else.
3. Search `test_b` for that word. You should get no results.
4. Sign in to **your own product** as the second user and ask for it. If it comes back, your
   server is sending the wrong `memory`. See
   [Your server chooses the memory](/projects/memory-isolation/#your-server-chooses-the-memory).

Step 3 tests Membase. Step 4 tests your server, and that is where real bugs are found.

## Read the request log

**Requests** lists the latest calls your project keys made, newest first. Each row shows the
time, the key, the route (such as `POST /v1/memories/add`), the memory, the status and the
duration.

- **Filter** by key, call, status (**Succeeded** or **Failed**) or the start of a memory ID.
- **Open a row** to see what the call cost. For a failed call you see the reason and what to
  do, with links to the memory and the key.
- Calls made in the app, such as a search on the **Search** tab, are hidden. Choose
  **Include this page's own calls** to show them.

The log keeps the latest 500 requests of a project. Use it for debugging. If you need history
or an audit trail, keep your own records.

## A search returns nothing

A `200` with `items: []` means nothing in that memory matches. Check these in order.

| Check | How |
|---|---|
| Did the write succeed? | In **Requests**, filter by this memory ID. Look for `POST /v1/memories/add` with `200`. A `402` or `404` there is the cause |
| Is it the same memory? | `user_4821` and `user-4821` are two memories. Compare the memory of the write with the memory of the search |
| Is it the same project? | A staging project key and a production project key are in different projects. They share no data |
| Does the entry exist? | Look in **Memories › the memory › Entries** |
| Was it removed? | A forgotten entry or a deleted memory is never returned |
| Does the question match? | Try it on the **Search** tab. A search finds text with the same meaning or the same words. It cannot find what the entry does not say |

## A call fails

Open the row in **Requests**. It shows the reason and what to do. Every status is explained in
the [API reference](/projects/api-reference/#errors).

## Expected behavior that can look like a bug

- **One entry appears twice in a search.** A long entry is split into passages. Each result is
  a different passage.
- **A long entry reads back with extra blank lines.** Its passages are joined with blank lines.
- **An old entry appears next to a new one.** Nothing is replaced automatically. Forget the old
  entry, or tell your model to prefer the later `occurred_at`.
- **A score looks low.** A score only ranks the results of one search. It is not a percentage
  and there is no threshold.
- **Two writes return `200` with the same entry ID.** The second write used the same
  `idempotency_key`. It wrote nothing and cost nothing.
