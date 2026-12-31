---
title: "Access and team"
description: "A project key's access controls what your server can call. A person's role controls what they can do in the app. How to create, rotate and revoke project keys, invite people, and what to do when someone leaves."
---

A project key's access controls what your server can call. A person's role controls what they can do in the app. How to create, rotate and revoke project keys, invite people, and what to do when someone leaves.

:::note[Preview]
Organizations and projects are in preview, and the API on these pages can change. The preview
is on by default. You can turn it off for your account in **Settings › Labs**.
:::

**Access** and **role** are two separate permission systems. On this page, "key" always means
a project key.

| | Access (of a project key) | Role (of a person) |
|---|---|---|
| For | your server | a person on your team, signed in to the app |
| Controls | which API calls the key can make | what the person can do in the app |
| Applies to | one project | the whole organization and all its projects |
| Set by | the person who creates the key | the owner or an admin |

The two are independent. A member can create a Full key. A key cannot sign in to the app.

## Keys

A key belongs to one project. Create it under **API keys**.

| Access | The key can |
|---|---|
| **Read** | search, list and read |
| **Read & write** | the same, and create memories and write entries |
| **Full** | the same, and forget entries and delete memories |

Give each service the lowest access it needs. A service that only answers questions needs
**Read**. A service that also saves needs **Read & write**. Use **Full** only for the job that
deletes memories.

- **A key is shown once**, when you create it. After that the page shows its name, a short
  hint (`mbp_361a68d2…`), its access, its creation date and when it was last used.
- **A key's access cannot be changed.** Create a new key instead.
- **A key works for every memory in its project.** Keep it secret. See
  [Keep the token out of the open](/build/reference/authentication/#keep-the-token-out-of-the-open).
- A project can have 50 active keys.

### Rotate or revoke a key

A project key does not expire. To rotate one:

1. Open the key and select **Rotate…**. This creates a new key with the same name and access.
   The old key still works.
2. Deploy the new key.
3. Wait until the old key's **Last used** time stops changing.
4. Revoke the old key.

**Revoke** stops a key at once. Its next call returns `401`. Data it wrote is kept. You cannot
undo a revoke.

## Team roles

The person who creates an organization is its **owner**. Everyone else joins by invitation.

| | Member | Admin | Owner |
|---|---|---|---|
| Use keys, memories, requests and usage in every project | yes | yes | yes |
| View the balance and payments | yes | yes | yes |
| Add funds, set a project's cap | | yes | yes |
| Create, rename and delete projects; rename the organization | | yes | yes |
| Invite and remove members | | yes | yes |
| Invite an admin, make a member an admin, remove an admin | | | yes |
| Delete the organization | | | yes |

- A role applies to the whole organization. There are no roles for a single project. If a
  person should see only one product, put that product in its own organization.
- An organization has one owner. Ownership cannot be transferred.

### Invite someone

1. Open **Members** and create an invitation.
2. Choose **Member** or **Admin**. Only the owner can invite an admin.
3. Copy the link and send it yourself. Membase does not send email.

The person opens the link, signs in with their own Membase account and selects **Join
organization**. Their personal memories stay private.

- **Anyone with the link can join.** The link is not tied to an email address. Send it as
  carefully as a password.
- The link works **once** and for **seven days**. You can revoke an unused invitation under
  **Members**.
- An organization can have 20 people, including open invitations.

### Change a role or remove someone

- The owner can make a member an admin, and an admin a member.
- An admin or the owner can remove a member. Only the owner can remove an admin.
- Anyone except the owner can leave.

A change applies from that person's next request.

## Delete a project or an organization

Neither can be undone. You type the name to confirm.

- **Deleting a project** stops its keys and deletes every memory in it. The organization's
  balance is not touched. An organization always keeps one project, so the last one goes only
  with the organization.
- **Deleting an organization** deletes every project in it. **Its remaining balance is not paid
  back.** Only the owner can do this.
- If you own an organization, delete it before you delete your account data. Until then,
  **Delete everything** in Settings is refused.

## When someone leaves

Removing a person stops their access to the app. It does **not** revoke keys. A key belongs to
the project, and your services may be using it.

1. Remove the person under **Members**.
2. Work out which keys they could have. The app does not record who created a key. If you are
   not sure, include every key that existed while they were on the team.
3. Rotate those keys in each project.
4. Revoke any open invitation they created.
