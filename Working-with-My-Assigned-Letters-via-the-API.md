# Working with My Assigned Letters via the API

This guide shows how to use the DMIS REST API to work through the letters that
have been **assigned to you personally** — list them, accept (take
responsibility for) each one, record the actions you take, and pass it on to
someone else.

It is written so it can be used two ways:

- **As a how-to** for anyone scripting against the API (curl, PowerShell,
  Python, …).
- **As a starting prompt** you can paste to an AI assistant (e.g. Claude) so it
  can drive the workflow for you. See [Section 8](#8-ready-to-use-starting-prompt).

> **Personal vs institutional.** This guide is about letters **assigned to you
> as an individual** (the *My Letters → Accept Assigned Letters* queue). That is
> different from letters **forwarded/sent to your institution** (the
> *Receive Letters → Accept Letters* queue). The two use different endpoints —
> see [Section 7](#7-the-two-inboxes-dont-mix-them-up).

---

## Table of contents
1. [Before you start](#1-before-you-start)
2. [Step 1 — Get an API token](#2-step-1--get-an-api-token)
3. [Who "me" is — the acting user](#3-who-me-is--the-acting-user)
4. [Step 2 — List the letters assigned to me](#4-step-2--list-the-letters-assigned-to-me)
5. [Step 3 — Take one letter: accept → action → reassign](#5-step-3--take-one-letter-accept--action--reassign)
6. [Endpoint reference](#6-endpoint-reference)
7. [The two inboxes — don't mix them up](#7-the-two-inboxes-dont-mix-them-up)
8. [Ready-to-use starting prompt](#8-ready-to-use-starting-prompt)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Before you start

You need:

- **A DMIS user account** (the same username and password you log in with).
- The **base URL** of the API. On the national server this is:

  ```
  https://nchis.health.gov.lk/dmis/api
  ```

  Your installation may differ — use the URL your administrator gives you.

> **Always use `https://`.** The server redirects `http://` to `https://`, and
> that redirect quietly turns a `POST` into a `GET` and drops your request body —
> so writes appear to "succeed" but nothing happens. Point every call at
> `https://` directly.

All requests and responses are JSON. Every response is wrapped in a standard
envelope:

```json
{ "status": "success", "code": 200, "data": { /* ... */ } }
```

The useful payload is always under `data`.

---

## 2. Step 1 — Get an API token

Exchange your username and password for an **API key** once; reuse it on every
later call as the `Api-Key` header.

**Request**

```
POST https://nchis.health.gov.lk/dmis/api/auth/token
Content-Type: application/json

{ "username": "YOUR_USERNAME", "password": "YOUR_PASSWORD" }
```

**Response**

```json
{ "status": "success", "code": 200,
  "data": { "apiKey": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", "username": "YOUR_USERNAME" } }
```

Copy `data.apiKey`. From here on, send it as a header on every request:

```
Api-Key: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

> Treat the API key like a password. It acts as *you*. If it leaks, get a new
> one by calling `auth/token` again.

**PowerShell example**

```powershell
$base = 'https://nchis.health.gov.lk/dmis/api'
$auth = Invoke-RestMethod -Method Post -Uri "$base/auth/token" -ContentType 'application/json' `
        -Body (@{ username='YOUR_USERNAME'; password='YOUR_PASSWORD' } | ConvertTo-Json)
$headers = @{ 'Api-Key' = $auth.data.apiKey }
```

---

## 3. Who "me" is — the acting user

Every action you take is attributed to an **acting user** — that is who becomes
the new owner, who is recorded in the letter's history, and whose queue is read.
DMIS works it out in this order:

1. The **`X-Acting-User-Id`** header, if you send one (and it resolves to an
   active user).
2. Otherwise, **the user the API key was created for** — i.e. *you*.

Because your token was minted from your own login, you normally do **not** need
the `X-Acting-User-Id` header at all — "me" is automatically you. Only send it
if you are deliberately acting on behalf of another user (and are authorised to).

---

## 4. Step 2 — List the letters assigned to me

```
GET https://nchis.health.gov.lk/dmis/api/letters/inbox/assigned-to-me
Api-Key: <your key>
```

This returns the letters **assigned to you that you have not yet accepted** —
your personal "to accept" queue. Each entry is an assignment record with the
letter nested inside it, so you get the letter `id` and its details in one call.

**Response (trimmed)**

```json
{ "status": "success", "code": 200, "data": [
  { "historyId": 50231,
    "historyType": "Letter_Assigned",
    "comments": "Please handle",
    "fromUser": { "id": 101, "name": "Registry Admin" },
    "toUser":   { "id": 305, "name": "You" },
    "completed": false,
    "letter": {
      "id": 88123,
      "documentName": "Request for staff transfer",
      "documentNumber": "DMS/2026/417",
      "documentDate": "2026-06-18",
      "currentOwner": { "id": 305, "name": "You" }
    } } ] }
```

The number you act on in the next step is **`letter.id`** (here `88123`), not
`historyId`.

Optional: add `?size=50` to fetch more rows (default 20, max 100).

**PowerShell example**

```powershell
$inbox = Invoke-RestMethod -Uri "$base/letters/inbox/assigned-to-me?size=50" -Headers $headers
$inbox.data | ForEach-Object {
    [pscustomobject]@{ LetterId=$_.letter.id; Subject=$_.letter.documentName; From=$_.fromUser.name }
} | Format-Table -AutoSize
```

---

## 5. Step 3 — Take one letter: accept → action → reassign

Work one letter at a time. Use the `letter.id` from the previous step (call it
`<ID>`).

### 5a. Accept it (mark as received)

Accepting tells DMIS you have taken responsibility for the assignment. It is the
API equivalent of the **Accept** button in *My Letters → Accept Assigned
Letters*.

```
POST https://nchis.health.gov.lk/dmis/api/letters/<ID>/receive
Api-Key: <your key>
Content-Type: application/json

{ "comments": "Accepted for action" }
```

The `comments` field is optional. On success the assignment is marked accepted
and a *Letter_Received* entry is written to the letter's history. Once accepted,
the letter leaves your "to accept" queue.

### 5b. Record an action taken *(optional, repeatable)*

Log what you did — replied, escalated, filed, called, etc. You can record as
many actions as you like.

```
POST https://nchis.health.gov.lk/dmis/api/letters/<ID>/actions
Api-Key: <your key>
Content-Type: application/json

{ "comments": "Replied to the sender requesting clarification" }
```

`comments` is **required** here.

### 5c. Assign it to someone else

Hand the letter to another user for the next step. They will see it in *their*
"assigned to me" queue.

```
POST https://nchis.health.gov.lk/dmis/api/letters/<ID>/assign
Api-Key: <your key>
Content-Type: application/json

{ "toWebUserId": 412, "comments": "Over to you for final approval" }
```

- `toWebUserId` is **required** — the numeric id of the person you are assigning
  to. Find it with `GET /api/users?username=<their-username>` (or `?name=`) and
  read `data[].id`.
- `comments` is optional but recommended (it becomes the minute/note).

That completes one letter. Go back to [Step 2](#4-step-2--list-the-letters-assigned-to-me)
and pick the next.

> **Changed your mind before reassigning?** `POST /letters/<ID>/unassign`
> retires the latest assignment and returns the letter to its previous owner.

**PowerShell — one full cycle**

```powershell
$ID = 88123
# accept
Invoke-RestMethod -Method Post -Uri "$base/letters/$ID/receive" -Headers $headers `
  -ContentType 'application/json' -Body (@{ comments='Accepted for action' } | ConvertTo-Json)
# record an action
Invoke-RestMethod -Method Post -Uri "$base/letters/$ID/actions" -Headers $headers `
  -ContentType 'application/json' -Body (@{ comments='Replied to sender' } | ConvertTo-Json)
# reassign
Invoke-RestMethod -Method Post -Uri "$base/letters/$ID/assign" -Headers $headers `
  -ContentType 'application/json' -Body (@{ toWebUserId=412; comments='Over to you' } | ConvertTo-Json)
```

---

## 6. Endpoint reference

All paths are relative to the base URL. Every call needs the `Api-Key` header.

| Purpose | Method & path | Body / query |
|---|---|---|
| Get a token | `POST /auth/token` | `{username, password}` |
| **My assigned letters (to accept)** | `GET /letters/inbox/assigned-to-me` | `?size=` |
| Accept / receive a letter | `POST /letters/{id}/receive` | `{comments?}` |
| Record an action | `POST /letters/{id}/actions` | `{comments, itemId?}` |
| Assign to another user | `POST /letters/{id}/assign` | `{toWebUserId, comments?, minuteItemId?}` |
| Undo last assignment | `POST /letters/{id}/unassign` | `{comments?}` |
| View one letter | `GET /letters/{id}` | — |
| Search letters | `GET /letters` | many filters, e.g. `?currentOwner=<myId>` |
| Find a user's id | `GET /users?username=` / `?name=` | — |
| Forwarded to me (personal) | `GET /letters/inbox/forwarded-to-me` | `?size=` |
| Awaiting my institution | `GET /letters/inbox/awaiting-institution` | `?institutionId=&size=` |
| Everything I must receive | `GET /letters/inbox/to-receive` | `?size=` |

---

## 7. The two inboxes — don't mix them up

DMIS keeps **personal** and **institutional** queues separate, and so does the
API:

| You want… | Endpoint | UI equivalent |
|---|---|---|
| Letters assigned **to me personally** | `GET /letters/inbox/assigned-to-me` | My Letters → Accept Assigned Letters |
| Letters forwarded/sent **to my institution** | `GET /letters/inbox/awaiting-institution` | Receive Letters → Accept Letters |
| Letters copy/forwarded **to me personally** | `GET /letters/inbox/forwarded-to-me` | My Letters → Receive Copy/Forwarded Letters |

This guide is about the **first** row. If a letter you expect is missing, it may
be in the institutional queue instead — check `awaiting-institution`.

> **`assigned-to-me` vs "letters I own."** `assigned-to-me` lists only
> assignments you have **not yet accepted**. To list everything you currently
> hold (accepted or not), search instead: `GET /letters?currentOwner=<myId>`.

---

## 8. Ready-to-use starting prompt

Paste the block below to an AI assistant that can make HTTP requests. Fill in the
three values at the top. It will walk you through your assigned letters one at a
time.

```text
You are helping me process the letters assigned to me in DMIS via its REST API.

Base URL: https://nchis.health.gov.lk/dmis/api
My DMIS username: <USERNAME>
My DMIS password: <PASSWORD>

Rules:
- Always use the https base URL exactly as given (never http).
- First, POST {username,password} to /auth/token and keep data.apiKey.
  Send it as the header "Api-Key: <key>" on every other call.
- Responses are wrapped as { status, code, data }; the payload is under data.

Do this:
1. GET /letters/inbox/assigned-to-me?size=50 and show me a numbered list of the
   letters: for each, show letter.id, letter.documentNumber, letter.documentName,
   and fromUser.name. These are letters assigned to ME personally (not my
   institution). If the list is empty, tell me so and stop.
2. Then take ONE letter at a time, starting with the first. For each letter:
   a. Show me its details and ask whether to accept it.
   b. If I say yes, POST /letters/{id}/receive with an optional {comments}.
   c. Ask me what action I took; if I give one, POST /letters/{id}/actions with
      {comments}.
   d. Ask who to assign it to next. Resolve their user id via
      GET /users?username=<name> (or ?name=) and confirm the match with me before
      assigning. Then POST /letters/{id}/assign with {toWebUserId, comments}.
   e. Move to the next letter.
3. Never assign, accept, or record an action without confirming with me first.
   Show me the API response after each write so I can verify it worked.
```

---

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| `401 Invalid or missing Api-Key` | Your token is missing/expired. Call `POST /auth/token` again and use the new key. |
| `400 Cannot resolve acting user` | The key has no associated user. Re-issue the token from your own login, or send a valid `X-Acting-User-Id` header. |
| Write seems to "work" but nothing changes; response is a big list | You hit the `http→https` redirect. Use the `https://` base URL directly. |
| `409 No outstanding assignment…` on receive | The letter was already accepted, or it is not actually assigned to you — re-check `inbox/assigned-to-me`. |
| `400 Unknown toWebUserId` | The user id is wrong or the user is retired. Look it up via `GET /users?username=`. |
| A letter you expect is not in `assigned-to-me` | It may be in the institutional queue — check `GET /letters/inbox/awaiting-institution`. |

---

*See also: [User Manual](User-Manual) · [Importing Letters from PDF](Importing-Letters-from-PDF) · [Home](Home)*
