---
title: "Memory isolation and lifecycle"
description: "A project key works for every memory in its project, so your server must pick the memory for each call. How to do that, choose memory IDs, split environments, correct an entry and delete a memory."
---

A project key works for every memory in its project, so your server must pick the memory for each call. How to do that, choose memory IDs, split environments, correct an entry and delete a memory.

:::note[Preview]
Organizations and projects are in preview, and the API on these pages can change. The preview
is on by default. You can turn it off for your account in **Settings › Labs**.
:::

## Your server chooses the memory

Membase keeps projects separate. A project key works only in its own project. An ID from
another project returns `404`.

Inside a project, Membase does not decide which memory a caller may use:

- A project key can read and write **every** memory in the project.
- Every call names one memory with `memory`. Membase uses the value you send. It does not
  know who is signed in.

So set `memory` on your server, from your own session. Never take it from a request body a
client sent. Never take it from text a model wrote.

```python
# Wrong: the caller picks the memory.
hits = search(memory=request.json["user_id"], q=request.json["question"])

# Right: the session picks the memory. The caller only sends the question.
hits = search(memory=session.user_id, q=request.json["question"])
```

The same applies when a model calls your tools. Give the model `search_memory(question)`, not
`search_memory(user_id, question)`. Add the memory on your server.

This covers every call, including the two that take an entry ID. Reading or forgetting an
entry also needs `memory`, and an entry in another memory returns `404`. So an entry ID from
outside your server (a "forget this" button, a link, a model's tool call) cannot reach another
memory, as long as your server sets `memory`.

## Choose memory IDs

You choose the memory ID. It cannot be changed later. It is 1 to 128 characters: letters,
digits and `_ . : -`. It starts with a letter or a digit.

- **Use an id that never changes**, such as your own primary key for the user. Do not use an
  email address or a display name. If the user changes their email, the memory stays under the
  old one.
- **Put nothing private in it.** The memory ID is shown in the request log and in the app.
- **Use a prefix to group memories.** For example, `acme:4821` is user 4821 of your customer
  `acme`. `GET /v1/project/memories?prefix=acme:` then lists that customer's memories.
- **Use more than one memory if you need to delete parts separately.** A memory is deleted as
  a whole. If one user has two kinds of data, give each its own memory (`4821:support`,
  `4821:coach`).

Create the memory when you create the user, or just before the first write. Creating is free.
If the memory exists, the call returns `created: false` and changes nothing.

## Use one project per environment

Project keys in one project share its data. Two keys are not two environments: a search with
one key finds test entries written with the other.

Create one project for each environment, such as production and staging, in the same
organization. They share the balance and the team. They share no data. Give staging a monthly
cap so that a test loop cannot spend the money production needs.

## What to write

Nothing reads an entry, summarises it or compares it with older entries. This means two
things.

**Write the fact, not the conversation.** `Moved to Singapore in March` is found by the
question "where does the user live". If you write forty chat turns as one entry, a search
returns passages of it, and a passage may not contain the fact.

**A new entry does not replace an old one.** If the user moves again and you write
`Moved to Tokyo in June`, a search returns both entries. To correct a memory:

1. Search for what is now wrong.
2. Forget those entries.
3. Write the new entry.

Set `occurred_at` to when the event happened, not when you wrote it. Every result includes it,
so your model can tell which entry is newer.

## Forget an entry, delete a memory

There are two ways to remove data. They use two words on purpose.

| | Removes | Call |
|---|---|---|
| **Forget** | one entry | `POST /v1/memories/{entry_id}/forget?confirm=true&memory=…` |
| **Delete** | one memory and all its entries | `POST /v1/project/memories/{memory_id}/delete` |

- Both need a project key with Full access.
- After the call returns, no search, list or read returns the removed data.
- Both are permanent. There is no undo, and Membase keeps no copy. If you need a copy, save it
  yourself first.
- After a delete, a write to that memory ID returns `404` again. You can create the memory
  again. It starts empty.

When a user leaves your product, delete their memory.

These calls do not remove data on your side: your database, your logs, and anything your model
provider kept from prompts.

## Checklist

- [ ] Every call takes `memory` from the server session. No route or tool lets a caller set
  it.
- [ ] The project key is only on servers. It is not in client code, a repository or a prompt.
- [ ] Production and staging are separate projects.
- [ ] Deleting a user in your product also deletes their memory.
- [ ] Two test memories are separate. Write an entry to one, search the other, expect no
  results.
