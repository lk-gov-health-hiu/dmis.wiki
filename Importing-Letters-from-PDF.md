# Importing Letters from PDF (AI-assisted)

DMIS can take a **single PDF that contains many letters** — each letter
separated by a **blank page** — split it into individual letters, read each one
with AI (Claude), propose the registry details, and let you review and create
the letters one by one.

The AI uses **your own Claude API key**, so the cost of reading the letters is
billed to your own Anthropic account, not the application.

---

## Table of contents
1. [Before you start](#1-before-you-start)
2. [Step 1 — Set your Claude API key](#2-step-1--set-your-claude-api-key)
3. [Step 2 — Open the import page](#3-step-2--open-the-import-page)
4. [Step 3 — Upload the PDF](#4-step-3--upload-the-pdf)
5. [Step 4 — Wait for processing](#5-step-4--wait-for-processing)
6. [Step 5 — Review each letter](#6-step-5--review-each-letter)
7. [Tips for the PDF](#7-tips-for-the-pdf)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Before you start

You need two things:

- **The “Import Letters from PDF” privilege.** If you do not see the menu item
  in Step 2, ask your administrator to grant you the *Import Letters from PDF*
  privilege.
- **A Claude API key.** Get one (free to create) from
  <https://console.anthropic.com/settings/keys>. It looks like `sk-ant-...`.

---

## 2. Step 1 — Set your Claude API key

You only need to do this once (or whenever your key changes).

1. Log in to DMIS.
2. At the **top-right corner**, click your **name** to open the account
   drop-down menu.
3. Click **My Claude API Key**.
4. Paste your key (`sk-ant-...`) into the **New Claude API Key** box.
5. *(Optional)* In **Model**, leave it blank to use the system default. Only fill
   this if you were told to use a specific Claude model.
6. Click **Save Key**.

After saving, the page shows only a masked version (for example
`sk-ant-••••••••••••ab12`). For security, the full key is stored **encrypted**
and is **never shown again**. To change it, just paste a new key and save; to
remove it, click **Remove Key**.

> Your key is used only to read your own uploaded letters. It is never shared
> with other users.

---

## 3. Step 2 — Open the import page

1. In the top menu bar, open the **Create** menu.
2. Click **Import Letters from PDF**.

This opens the **Import Letters from a PDF** page.

---

## 4. Step 3 — Upload the PDF

1. Click **Choose PDF** (or drag a PDF onto the upload area).
2. Select the PDF that contains several letters separated by blank pages.
3. Click **Start Processing**.

If you have not set your Claude API key yet, you will be reminded to do so —
go back to [Step 1](#2-step-1--set-your-claude-api-key) first.

---

## 5. Step 4 — Wait for processing

A **progress bar** appears and updates automatically. In the background DMIS:

- splits the PDF at the blank pages into individual letters,
- reads (OCRs) each letter with Claude,
- tries to match the **sending institution** and **sender** to existing DMIS
  records.

You can watch the count rise — *“3 of 8 letters recognised”* — until it is
ready. Larger PDFs take longer.

---

## 6. Step 5 — Review each letter

When processing is ready, the **review wizard** appears. For each letter you
see the scanned page on the **left** and the proposed details on the **right**:

| Field | Meaning |
|-------|---------|
| **Subject** | The letter’s subject/title |
| **Letter Date** | The date printed on the letter |
| **Stamp / Received Date** | The date received — **defaults to today**; change if needed |
| **From Institution** | The sending institution (start typing to search and pick the correct one) |
| **Sender Name** | The person who signed/sent the letter |
| **Registration No** | The sender’s outgoing/reference number, if printed |
| **Reference No** | A “your reference” number, if printed |

Check and correct any field, then choose one of:

- **Accept & Create** — creates the letter in DMIS and attaches the scanned
  page image(s). The letter now exists exactly like a normally-entered letter.
- **Save Edits** — keeps your changes on this proposed letter **without**
  creating it yet (you can come back to it).
- **Discard** — drops this letter (nothing is created).
- **Skip / Next** and **Previous** — move between letters without deciding.

The header shows your progress, e.g. *“Letter 3 of 8 — 2 accepted · 5 pending”*.

---

## 7. Tips for the PDF

- **Separate every letter with one fully blank page.** This is how DMIS knows
  where one letter ends and the next begins. A multi-page letter is fine — just
  do **not** put a blank page in the middle of it.
- Scanned (image-only) PDFs are fine — the AI reads the image.
- Very large PDFs are rejected with a message; split them into smaller files
  (the page limit is set by your administrator, default 500 pages).

---

## 8. Troubleshooting

| Problem | What to do |
|---------|-----------|
| No **Import Letters from PDF** menu item | Ask an administrator for the *Import Letters from PDF* privilege. |
| “Set your Claude API key first” | Do [Step 1](#2-step-1--set-your-claude-api-key). |
| Processing shows **Failed** | Open the message shown. Common causes: an invalid/expired key, or a PDF over the page limit. Fix and click **Start over**. |
| Letters split in the wrong place | Make sure each letter is separated by a single blank page and that blank pages are not inside a letter. |
| Wrong institution proposed | Just type in the **From Institution** box and pick the correct one before **Accept & Create**. |

---

*See also: [User Manual](User-Manual) · [Home](Home)*
