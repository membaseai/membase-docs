---
title: "AI Setup"
description: "Where the account's model comes from: your own model key or a Claude or ChatGPT account, verified before use, and what memories learn on."
---

Where the account's model comes from: your own model key or a Claude or ChatGPT account, verified before use, and what memories learn on.

AI Setup is where the account's model comes from.

![AI Setup](/images/shots/ai-setup-page.png)

Once something is connected, a table lists it with its model and status. Below it are the two ways
in; a card opens a short setup guide:

- **Accounts.** Pick the **Claude account** or **ChatGPT account** card and sign in with your Claude Pro or Max plan, or your ChatGPT Plus or Pro plan. The model is
  then paid for by that account. Claude serves third-party apps from your *extra usage* balance, not your
  Claude plan's quota; the setup guide says so.
- **Model keys** for a provider (OpenAI, Anthropic (Claude), Google Gemini, DeepSeek, Moonshot (Kimi),
  Alibaba Qwen, OpenRouter, or OpenAI-compatible for any other endpoint). Pick the card,
  paste the key, pick a model from the list the key returns, and press **Save & verify**. A key
  that fails verification stays saved but is never used until it verifies: change the model and
  press **Save & verify**, or retry as is.

One connection is marked **Default**. **Set as default** in another row's **⋯** menu moves
it there. Which model *the assistant* runs on is the assistant's own field,
in its settings on Home; a memory's is in its Settings under **Advanced**.

## Memory learning

**Memory learning**, at the top of the page, chooses what your memories learn on: **Your AI**
(the model key or account you connected) or **Membase model**. The
line under it says what a run uses right now, for example *Memories learn on your Claude
account.* With no AI of your own connected, memories learn on the Membase model.

## Where the call goes

![A turn in the account's container asks the platform's inference service for a model; the service holds the model key or account login and makes the call; no model credential enters the container](/images/figures/model-proxy.svg)

Your agent never holds the key or the account login. It asks Membase for a turn, and Membase
makes the call to the provider under this page's settings. Without a model of your own here,
chat and learning use the Membase model.

## AI credits still apply

Replies, and learning in Full memories, use your AI credits whichever AI is set here. Your own
key or account pays for the model, and the credits pay for the computing around it. When no
credits are left, your memories stay readable, but connecting your own AI does not resume chat
or learning: choose a plan or [add balance](/use/account-and-models/settings/#balance).

## Verify

Each connection is verified with one short real request before it is used. A key that fails
verification is never used, and the row says why.

## If something looks wrong

Look up the word on screen.

| It says | What it means | Do |
|---|---|---|
| an account's card still says **Connect** | you have not signed in with that provider | pick the card and finish the provider's sign-in |
| *Test failed* on an account | the account's one test call did not answer | **Test** again; if it repeats, **Disconnect** and connect it again |
| *Verification failed* on a key | the one test request with that key did not succeed; the key is not used | check the key, then **Retry**, or change the model and **Save & verify** |
| everything works except the assistant | the account has a default, the assistant's own model source is not set | Home › **Assistant settings** (beside **Telegram** at the foot of the conversation rail) › model card |

