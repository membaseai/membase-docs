---
title: "Use memory in your assistant"
description: "Use a memory with your own model: search before you answer, give the results to the model, and save only what is worth keeping."
---

Use a memory with your own model: search before you answer, give the results to the model, and save only what is worth keeping.

:::note[Preview]
Organizations and projects are in preview, and the API on these pages can change. The preview
is on by default. You can turn it off for your account in **Settings › Labs**.
:::

This page assumes one memory per user, with your user id as the memory ID.

A project stores and searches. It does not answer. Your model answers, using the results of a
search.

**One rule:** the model never picks the memory. Your server knows who is signed in and sets
`memory` itself. See
[Your server chooses the memory](/projects/memory-isolation/#your-server-chooses-the-memory).

## The steps

1. **Search** when the answer may depend on something the user said before.
2. **Answer** with the results and their dates in the prompt.
3. **Save** what is worth keeping, as short entries.

There are two ways to do step 1. Start with the first.

| | How | Use it when |
|---|---|---|
| **Search every turn** | Your server searches with the user's message, then adds the results to the prompt | You want the simplest setup. It costs one search per turn |
| **Let the model search** | The model gets a `search_memory` tool and decides when to call it and what to ask | The best query is often different from the user's words, or most turns need no memory |

## The two tools

The tool-calling loop is the standard one. For the full loop, see
[OpenAI API](/build/integrations/openai-api/#the-tool-calling-loop) and
[Claude API](/build/integrations/claude-api/#your-own-tools-over-the-sdk). Those pages use a
developer key. With a project, two things change:

- The tools have no parameter for the memory.
- Your server adds `memory` when it runs a tool.

```python
import hashlib, json, os, requests

API = "https://api.app.membase.com/v1"
H = {"Authorization": "Bearer " + os.environ["MEMBASE_PROJECT_KEY"]}

def membase(path, body):
    r = requests.post(API + path, headers=H, json=body, timeout=30)
    r.raise_for_status()
    return r.json()

# Neither tool has a parameter for the memory. The model cannot pick one.
TOOLS = [
    {"type": "function", "function": {
        "name": "search_memory",
        "description": "Search what this user told us before. Use it before answering anything "
                       "that may depend on their past, their preferences or their situation.",
        "parameters": {"type": "object", "properties": {"question": {"type": "string"}},
                       "required": ["question"]}}},
    {"type": "function", "function": {
        "name": "save_memory",
        "description": "Save one lasting fact the user stated about themselves, as one short "
                       "sentence. Not questions, not small talk, not your own answers.",
        "parameters": {"type": "object", "properties": {"fact": {"type": "string"}},
                       "required": ["fact"]}}},
]

def run_tool(user_id, name, args, turn_id):
    """Take user_id from your session. Never from the model or the request body."""
    if name == "search_memory":
        hits = membase("/search", {"memory": user_id, "q": args["question"], "limit": 5})
        return json.dumps([{"said": h["content"], "when": h["occurred_at"]} for h in hits["items"]])
    # Same turn and same fact give the same key, so a retry does not write twice.
    membase("/memories/add", {"memory": user_id, "content": args["fact"],
                              "idempotency_key": turn_id + ":" + hashlib.sha256(args["fact"].encode()).hexdigest()[:16]})
    return "saved"
```

Also:

- In the system prompt, tell the model that each result has a date and the later one is
  current.
- Create the memory when you create the user (`POST /v1/project/memories/create`).
  `run_tool` expects it to exist.
- Do not connect a project through MCP. The MCP endpoint is for a person's own account. It
  does not accept a project key.

## What to search for

- **Search with a question, not keywords.** `where does the user live` finds
  `Moved to Singapore in March`.
- **Ask for few results.** Five is usually enough. More results make the prompt longer.
- **Give the model the date.** Each result has `occurred_at`. Tell the model the later one is
  current. A project does not remove the older entry.
- **Accept an empty result.** `items: []` means nothing matches. Let the model say it does not
  know. Do not retry.

## What to save

A search can only find what you wrote. Nothing is extracted for you, so you decide what to
keep.

- **Save facts, not transcripts.** One fact per entry. If you save a whole conversation as
  one entry, a search returns passages of it, and a passage may miss the point.
- **Save what the user said about themselves**: where they live, what they prefer, what they
  decided. Do not save the model's answers. A later search would return them as if they were
  facts about the user.
- **Do not save every turn.** Most turns have nothing worth keeping, and every write costs
  money.
- **Set `occurred_at`** when the event happened earlier, for example when you import history.
- **When the user corrects something**, forget the old entry and write a new one. See
  [What to write](/projects/memory-isolation/#what-to-write).

## Handle errors

Your assistant should still answer when memory is not available.

| Error | Do |
|---|---|
| `402` | Answer without memory and alert your team. The balance is too low or the project reached its monthly cap. Do not retry |
| `429`, `5xx`, a timeout | Retry once or twice, then answer without memory |
| `404` on a search or a write | The memory does not exist. Create it, then repeat the call |

Never show a Membase error message to your end user. It is written for developers.
