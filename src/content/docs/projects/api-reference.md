---
title: "Project API reference"
description: "Every call a project key can make: the request, the response, the access it needs, the rules for retries and paging, every error and the limits."
sidebar:
  label: "API reference"
---

Every call a project key can make: the request, the response, the access it needs, the rules for retries and paging, every error and the limits.

:::note[Preview]
Organizations and projects are in preview, and the API on these pages can change. The preview
is on by default. You can turn it off for your account in **Settings › Labs**.
:::

This page is for a project key (`mbp_`). For a developer key, see the
[Memory API reference](/build/reference/api-reference/). The two share five routes, but the
fields, responses and errors are different.

Send every request to `https://api.app.membase.com` with the project key:

```
Authorization: Bearer mbp_…
Content-Type: application/json
```

A read is a `GET`. Every other call is a `POST`, and the last part of the path is the action.
A body with an unknown field is rejected.

## The calls

| Call | Request | Needs | Charged |
|---|---|---|---|
| [Get the key's project](#get-v1projectme) | `GET /v1/project/me` | Read | no |
| [Create a memory](#post-v1projectmemoriescreate) | `POST /v1/project/memories/create` | Read & write | no |
| [List memories](#get-v1projectmemories) | `GET /v1/project/memories` | Read | no |
| [Get a memory](#get-v1projectmemoriesmemory_id) | `GET /v1/project/memories/{memory_id}` | Read | no |
| [Delete a memory](#post-v1projectmemoriesmemory_iddelete) | `POST /v1/project/memories/{memory_id}/delete` | Full | no |
| [Write an entry](#post-v1memoriesadd) | `POST /v1/memories/add` | Read & write | yes |
| [Search a memory](#post-v1search) | `POST /v1/search` | Read | yes |
| [List entries](#get-v1memories) | `GET /v1/memories` | Read | no |
| [Get an entry](#get-v1memoriesentry_id) | `GET /v1/memories/{entry_id}` | Read | no |
| [Forget an entry](#post-v1memoriesentry_idforget) | `POST /v1/memories/{entry_id}/forget` | Full | no |

A developer key uses the last five routes too. Their paths say `memories` and a result has
`type: "memory"`. In those names "memory" means an entry. With a project key all five need
`memory`, the memory ID, and respond as described on this page. The other developer-key routes (`ask`, documents, profile
facts, media, capabilities) return `403` for a project key.

## Memories

### `GET /v1/project/me`

Returns the key's project and access.

```json
{ "project": { "id": "proj-e3bf6be6bef1cb2364dc", "name": "Default project" }, "key_id": "pk-361a68d2", "access": "read_write" }
```

`key_id` identifies the project key. It is not the secret. `access` is `read`, `read_write` or
`full`.

### `POST /v1/project/memories/create`

Creates a memory. If it exists, returns it.

| Field | | |
|---|---|---|
| `id` | string, required | the memory ID you choose. 1–128 characters: letters, digits and `_ . : -`, starting with a letter or digit. It cannot be changed |

```json
{ "id": "user_4821", "created_at": "2026-12-23T01:42:20Z", "created": true }
```

`created` is `false` if the memory already existed. Nothing is changed in that case.

### `GET /v1/project/memories`

Lists the project's memories, sorted by memory ID.

| Query | | |
|---|---|---|
| `prefix` | optional | only memory IDs that start with it |
| `limit` | optional | 1–200, default 50 |
| `cursor` | optional | a `next_cursor` from the previous page |

```json
{ "items": [ { "id": "user_4821", "created_at": "2026-12-23T01:42:20Z", "entries": 3 } ], "next_cursor": null }
```

### `GET /v1/project/memories/{memory_id}`

```json
{ "id": "user_4821", "created_at": "2026-12-23T01:42:20Z", "entries": 3, "bytes": 95 }
```

`bytes` is the size of the entries' text. This is what counts toward storage.

### `POST /v1/project/memories/{memory_id}/delete`

Deletes a memory and all its entries. No body.

```json
{ "id": "user_4821", "deleted": true }
```

After the call returns, no call returns the memory or its entries. This cannot be undone. You
can create a memory with the same ID again later. It starts empty.

## Entries

### `POST /v1/memories/add`

Writes one entry to an existing memory.

| Field | | |
|---|---|---|
| `memory` | string, required | the memory ID |
| `content` | string, required | up to 20,000 characters; leading and trailing whitespace is removed |
| `occurred_at` | string, optional | when the event happened, ISO 8601 (`2026-03-14T09:30:00Z`). Default: now. A time without a zone is read as UTC |
| `idempotency_key` | string, optional | up to 128 characters. See [Retries](#retries) |

```json
{ "id": "ent_3748cee98f6f84e17cea81cbbd4d49be", "memory": "user_4821", "status": "stored", "occurred_at": "2026-03-14T09:30:00Z" }
```

Returns `200` and a receipt, without the text. `memory` is the memory ID. `stored` means a
search can find the entry now.
Text over 20,000 characters is rejected. Split it into several entries.

### `POST /v1/search`

Searches one memory.

| Field | | |
|---|---|---|
| `memory` | string, required | the memory ID |
| `q` | string, required | the question, in natural language, up to 2,000 characters |
| `limit` | integer, optional | 1–50, default 10 |

```json
{
  "items": [
    {
      "type": "memory",
      "memory_name": "user_4821",
      "id": "ent_3748cee98f6f84e17cea81cbbd4d49be",
      "content": "Moved to Singapore in March",
      "score": 0.090909,
      "occurred_at": "2026-03-14T09:30:00Z"
    }
  ],
  "partial": []
}
```

- Results are sorted best first.
- `id` is the entry ID. `content` is the passage that matched. `memory_name` is the memory ID.
- A long entry is split into passages, so one entry can appear more than once.
- `score` only ranks the results of one search. Do not compare scores between searches or
  against a threshold.
- No match returns `200` with empty `items`.
- Do not send `mode`. `mode: "full"` is rejected.

### `GET /v1/memories`

Lists a memory's entries, newest first by write time.

| Query | | |
|---|---|---|
| `memory` | required | the memory ID |
| `limit` | optional | 1–50, default 20 |
| `cursor` | optional | a `next_cursor` from the previous page |

```json
{
  "items": [
    { "id": "ent_3748…", "content": "Moved to Singapore in March", "occurred_at": "2026-03-14T09:30:00Z", "created_at": "2026-12-23T01:42:21.374602Z", "bytes": 27, "memory_name": "user_4821" }
  ],
  "has_more": false,
  "next_cursor": null,
  "partial": []
}
```

Here `content` is the whole entry. A long entry is returned with its passages joined by blank
lines.

### `GET /v1/memories/{entry_id}`

Returns one entry.

| Query | | |
|---|---|---|
| `memory` | required | the memory ID the entry is in |

```json
{ "id": "ent_3748…", "content": "Moved to Singapore in March", "occurred_at": "2026-03-14T09:30:00Z", "created_at": "2026-12-23T01:42:21.374602Z", "bytes": 27, "memory_name": "user_4821" }
```

An entry in another memory returns `404`, the same as an entry that does not exist. A
forgotten entry also returns `404`.

### `POST /v1/memories/{entry_id}/forget`

Removes one entry. No body.

| Query | | |
|---|---|---|
| `memory` | required | the memory ID the entry is in |
| `confirm` | required | `true` |

```json
{ "id": "ent_3748…", "status": "forgotten" }
```

- Without `confirm=true` the call returns `428` and changes nothing.
- An entry in another memory returns `404`.
- A forgotten entry is never returned by a search, a list or a read. This cannot be undone.
- A `503` means the entry is already hidden, but its text is not yet removed. Call again to
  finish.

## Rules

### Time

Times are UTC, in ISO 8601.

- `occurred_at` is when the event happened. You set it.
- `created_at` is when the entry was written.

Lists are sorted by `created_at`. Search results include `occurred_at`, so your model can tell
which fact is newer.

### Retries

Retry after a timeout, a connection error, `429`, `500`, `502`, `503` or `504`. Do not retry
`400`, `401`, `402`, `403`, `404`, `409` or `428`. The same request gets the same error.

A write that timed out may have been stored. Send an `idempotency_key` with every write, and
send the same key when you retry.

- Same idempotency key, same content, same memory: you get the first write's receipt. Nothing
  is written or charged twice.
- Same idempotency key, different content: `409 conflict`. `details.id` is the entry ID that
  has it.
- If the entry was forgotten, sending its idempotency key again does not bring it back.

An idempotency key applies to one memory. The same one in another memory is a different entry.
Without one, two identical writes create two entries.

### Paging

A list returns `next_cursor`. Send it as `cursor` to get the next page. Stop when it is
`null`. Do not build a cursor yourself. Entries written while you page do not change the
pages you have not read yet.

### Deletion

Forgetting an entry and deleting a memory apply as soon as the call returns. After that, no
search, list or read returns the removed data. Neither can be undone. Both need a project key
with Full access.

## Errors

An error is a JSON body:

```json
{
  "error": {
    "code": "payment_required",
    "message": "No credit is left: add funds to the organization.",
    "details": { "reason": "credits" }
  }
}
```

Use `code` and `details` in your code. `message` is for developers. Do not show it to end users.

### `400 validation`

A field is missing or invalid (for example `memory` on a call that needs it), or it is a
developer-key field (`title`, `mode: "full"`).
`message` names the field. Fix the request. Do not retry. A body with an unknown field or a
wrong type returns `422`.

### `401 unauthenticated`

The project key is unknown, invalid or revoked. Create a new one under **API keys**.

### `402 payment_required`

The call did not run and nothing was charged. `details.reason` gives the cause:

- `credits`: the balance is too low. Add funds on **Billing**.
- `project_cap`: the project reached its monthly cap. Raise the cap on **Billing**, or wait
  for the next month (UTC).

### `402 storage_full`

The write would go over the project's storage limit. `details` has `used_bytes` and
`quota_bytes`. Forget entries or delete memories. The limit goes up as the organization's
total payments go up.

### `403 unauthorized`

The project key's access is too low (`details.access`, `details.needs`), or a project key
cannot use this route. Use a project key with the access in `details.needs`.

### `404 not_found`

No memory has that memory ID, or the memory has no entry with that entry ID. For a write or a
search, create the memory first. A memory or an entry in another project also returns `404`.

### `409 conflict`

The `idempotency_key` was already used in this memory with different content. `details.id`
is the entry ID that has it. Send a new idempotency key.

### `428 confirmation_required`

A forget was sent without `confirm=true`. Nothing changed. Send it again with `confirm=true`.

### `429 rate_limited`

Too many requests in the last minute. Wait `details.retry_after_seconds` seconds, then retry.

### `503 provider_unavailable`

The storage service is not available. Retry. For a write, use the same `idempotency_key`.

## Limits

| | Limit |
|---|---|
| A memory ID | 1–128 characters |
| An entry | 20,000 characters |
| A search question | 2,000 characters |
| `idempotency_key` | 128 characters |
| Search results | 50 a call |
| Requests per minute | shared by all project keys in all projects of the organization. See **Usage** for the number |
| Storage | per project, in bytes of entry text. See **Usage** for the number |
| Active project keys in a project | 50 |
| Projects in an organization | 10 |
| Organizations one person owns | 3 |
| Requests kept in a project's log | the latest 500 |
