# DMIS — Document Management Information System

---

## About DMIS

DMIS is a document and correspondence management system used by the Ministry of Health, Sri Lanka. It manages the receipt, routing, assignment, and tracking of official letters and files across health institutions nationwide.

**Technical note:** DMIS implements a [Multi-Word Substring AND Autocomplete](Multi-Word-Substring-AND-Autocomplete) algorithm for searching institutions and users — in production since 18 February 2022.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Logging In](#2-logging-in)
3. [Home — Dashboard](#3-home--dashboard)
4. [Files](#4-files)
   - [New File](#41-new-file)
   - [Search File](#42-search-file)
   - [File Ledger](#43-file-ledger)
   - [Receive Files](#44-receive-files)
5. [Search Letters](#5-search-letters)
6. [Receive Letters](#6-receive-letters)
   - [Record a New Received Letter](#61-record-a-new-received-letter)
   - [New Letter Registry](#62-new-letter-registry)
   - [To Receive Letters List](#63-to-receive-letters-list)
   - [Received Letter Registry](#64-received-letter-registry)
   - [Accept Letters](#65-accept-letters)
7. [Letter Actions](#7-letter-actions)
   - [Assign Letters](#71-assign-letters)
   - [Assigned Registry](#72-assigned-registry)
   - [Copy/Forward Registry](#73-copyforward-registry)
8. [Mail Branch](#8-mail-branch)
   - [New Letter](#81-new-letter)
   - [Mail Register](#82-mail-register)
9. [Create](#9-create)
   - [New Letter](#91-new-letter)
   - [New Internal Memo](#92-new-internal-memo)
   - [Letter Creation Registry](#93-letter-creation-registry)
   - [Import Letters from PDF (AI-assisted)](Importing-Letters-from-PDF)
10. [My Letters](#10-my-letters)
    - [Accept Assigned Letters](#101-accept-assigned-letters)
    - [My Assigned & Accepted Letter List](#102-my-assigned--accepted-letter-list)
    - [Receive Copy/Forwarded Letters](#103-receive-copyforwarded-letters)
    - [My Received Copy/Forwarded Letters](#104-my-received-copyforwarded-letters)
    - [Working with My Assigned Letters via the API](Working-with-My-Assigned-Letters-via-the-API)
11. [Reports](#11-reports)
12. [Administration](#12-administration)
    - [Institution Administration](#121-institution-administration)
    - [National Administration](#122-national-administration)
13. [Help](#13-help)
14. [User Roles & Privileges Reference](#14-user-roles--privileges-reference)
15. [Troubleshooting](#15-troubleshooting)

---

## 1. Introduction

The **Document Management Information System (DMIS)** is a web-based application for managing official correspondence and documents within health institutions. It provides structured workflows for:

- Recording and tracking **received letters** (by post or by hand)
- **Assigning** correspondence to staff and recording actions taken
- **Forwarding and routing** letters to other institutions, units, or persons
- Managing **outgoing letters and internal memos**
- Tracking **physical files** between departments and institutions
- Generating **reports** on document and correspondence activity

---

## 2. Logging In

1. Open your web browser and go to the DMIS URL provided by your system administrator.
2. Enter your **Username** and **Password**.
3. Click **Login**.

> If you have forgotten your password, contact your Institution Administrator or System Administrator to have it reset.

Sessions automatically expire after **60 minutes** of inactivity. You will be redirected to a timeout page and must log in again. Any unsaved work will be lost.

---

## 3. Home — Dashboard

After logging in, the **Home** dashboard is displayed. It shows a live summary of your current workload:

| Panel | Description |
|---|---|
| **Letters assigned to me — To Accept** | Count of letters assigned to you that you have not yet accepted |
| **Letters assigned to me — Accepted today** | Count of letters you accepted today |
| **Letters sent to [Your Institution] — To Accept** | Count of letters sent to your institution pending acceptance |
| **Letters sent to [Your Institution] — Accepted today** | Count accepted by your institution today |

Both panels include a **To accept** button that takes you directly to your acceptance queue.

> Counts shown are for the **current month**.

You can return to the Home dashboard at any time by clicking **Home** in the navigation menu.

---

## 4. Files

The **Files** menu manages physical or electronic dockets/folders that move between staff members and institutions.

### 4.1 New File

**Menu:** Files → New File

Use this to open a new file in the system.

1. Click **Files → New File**.
2. Fill in the required fields:
   - **File Number** — Unique reference number for the file.
   - **Subject / Description** — Brief summary of the file's purpose.
   - **Responsible Institution** — The institution that owns this file.
   - **Date Created** — The date the file was opened.
3. Click **Save**.

The file is now registered and can be searched, transferred, and tracked.

---

### 4.2 Search File

**Menu:** Files → Search File

Use this to locate an existing file.

1. Click **Files → Search File**.
2. Enter the file number or any known detail (subject, institution, date range).
3. Click **Search**.
4. Click on a result to open the full file record.

---

### 4.3 File Ledger

**Menu:** Files → File Ledger

The File Ledger is a complete registry of all files and their current location and status. Use it to:

- Audit where a file currently is.
- View the movement history of a file.
- Identify files that are overdue for action.

---

### 4.4 Receive Files

**Menu:** Files → Receive Files

When a file has been transferred to your institution or user account, it appears here for you to formally receive.

1. Click **Files → Receive Files**.
2. A list of files awaiting your receipt is shown.
3. Select the file and click **Receive / Accept** to confirm you have taken custody of it.

---

## 5. Search Letters

**Menu:** Search Letters (top-level menu item)

A quick search across all letters your institution has access to.

1. Click **Search Letters** in the menu bar.
2. Apply any combination of filters:
   - Date range (letter date or received date)
   - Registration number
   - Sender (institution or person)
   - Subject keywords
   - Status (pending, assigned, actioned, etc.)
3. Click **Search** to view matching results.
4. Click a letter in the results to open its full detail view.

---

## 6. Receive Letters

The **Receive Letters** menu covers the full process of bringing incoming correspondence into the system.

### 6.1 Record a New Received Letter

**Menu:** Receive Letters → Record a New Received Letter

Use this to enter a letter that has just been received at your unit.

1. Click **Receive Letters → Record a New Received Letter**.
2. Complete the form:
   - **Letter Date** — The date written on the letter.
   - **Received Date** — The date your institution received it.
   - **Method of Receipt** — By post, by hand, email, etc.
   - **Registration Number** — The letter's unique reference.
   - **From** — Sending institution or person.
   - **Subject** — Brief description of the letter's content.
   - **Attachments** — Upload a scanned copy if available.
3. Click **Save**.

The letter is now recorded and can be assigned to a staff member for action.

---

### 6.2 New Letter Registry

**Menu:** Receive Letters → New Letter Registry

The New Letter Registry shows letters that have been recorded but not yet formally registered/receipted by the institution. Use this to complete the registration step for recently recorded letters.

1. Click **Receive Letters → New Letter Registry**.
2. Select a letter from the list.
3. Confirm the received date and details.
4. Click **Register** to move it into the institution's main incoming registry.

---

### 6.3 To Receive Letters List

**Menu:** Receive Letters → To Receive Letters List

This lists all letters that have been sent or routed to your institution and are waiting for you to formally receive them. These are letters initiated by other institutions.

1. Click **Receive Letters → To Receive Letters List**.
2. Review each pending letter's details.
3. Click **Receive** to acknowledge and bring it into your institution's registry.

---

### 6.4 Received Letter Registry

**Menu:** Receive Letters → Received Letter Registry

A full registry of all letters that have been formally received and registered by your institution. Use this as the central record of all incoming correspondence.

- Filter by date, sender, status, or reference number.
- Click any letter to view its full details, assignment history, and action log.

---

### 6.5 Accept Letters

**Menu:** Receive Letters → Accept Letters

This is specifically for accepting letters that have been sent directly to your institution (as distinct from letters assigned to individual staff). See also [My Letters → Accept Assigned Letters](#101-accept-assigned-letters) for personally assigned letters.

1. Click **Receive Letters → Accept Letters**.
2. The list shows letters addressed to your institution pending acceptance.
3. Click **Accept** on each letter to confirm institutional receipt.

---

## 7. Letter Actions

The **Letter Actions** menu covers what happens to letters after they have been received — assigning them to staff and tracking forwards and copies.

### 7.1 Assign Letters

**Menu:** Letter Actions → Assign Letters

Administrators use this to assign one or more letters to a staff member for action.

1. Click **Letter Actions → Assign Letters**.
2. Select the letter(s) you want to assign. Use the checkboxes to select multiple letters at once.
3. Choose the staff member to assign them to.
4. Click **Assign**.

The assigned user will see the letter(s) in their **Accept Assigned Letters** queue.

---

### 7.2 Assigned Registry

**Menu:** Letter Actions → Assigned Registry

A registry showing all letters that have been assigned, to whom, and their current status (pending acceptance, accepted, actioned). Use this to monitor outstanding assignments across your team.

---

### 7.3 Copy/Forward Registry

**Menu:** Letter Actions → Copy/Forward Registry

Shows all letters that have been copied or forwarded to other institutions, units, or persons, along with their delivery and acceptance status.

To forward a letter to another destination:

1. Open the letter from any letter list or registry.
2. Use the **Copy/Forward** action within the letter detail view.
3. Select destination(s) — institution, unit, or individual.
4. Click **Send**.

The letter will appear in the recipient's [Receive Copy/Forwarded Letters](#103-receive-copyforwarded-letters) queue.

---

## 8. Mail Branch

The **Mail Branch** menu is for staff managing incoming and outgoing physical post through a centralised mail room or postal branch.

### 8.1 New Letter

**Menu:** Mail Branch → New Letter

Record an incoming letter received at the mail branch before it is distributed internally.

1. Click **Mail Branch → New Letter**.
2. Fill in the postal details:
   - **Envelope / Postal Reference Number**
   - **Date Received at Mail Branch**
   - **Addressed To** — Department or named person.
   - **From** — External sender.
3. Click **Save**.

---

### 8.2 Mail Register

**Menu:** Mail Branch → Mail Register

A register of all items processed through the mail branch — both incoming (received from post) and outgoing (dispatched). Use this to:

- Confirm that a postal item was received at the mail branch.
- Record outgoing post dispatched on a given date.
- Resolve queries about whether correspondence was sent or received.

---

## 9. Create

The **Create** menu is for generating new outgoing correspondence from within DMIS.

### 9.1 New Letter

**Menu:** Create → New Letter

Generate a formal outgoing letter.

1. Click **Create → New Letter**.
2. Complete the fields:
   - **From Institution** — Your institution (pre-filled).
   - **To** — Destination institution(s) or person(s).
   - **Subject** — Letter subject line.
   - **Body** — Letter content.
   - **Date** — Letter date.
3. Click **Generate**.
4. The letter is saved in the system and can be viewed, printed, or used as a reference in routing.

---

### 9.2 New Internal Memo

**Menu:** Create → New Internal Memo

Create an internal memo for circulation within your institution.

1. Click **Create → New Internal Memo**.
2. Fill in the memo details: recipient(s), subject, body, and date.
3. Click **Save**.

---

### 9.3 Letter Creation Registry

**Menu:** Create → Letter Creation Registry

A registry of all outgoing letters and memos generated through the system. Use this to track letters you have created, review their status, and confirm they were received by the destination.

### 9.4 Import Letters from PDF (AI-assisted)

**Menu:** Create → Import Letters from PDF

Upload a single PDF containing many letters separated by blank pages; DMIS uses
your own Claude API key to split and read them, then proposes the registry
details for you to review and create one by one. See the full guide:
**[Importing Letters from PDF](Importing-Letters-from-PDF)**.

---

## 10. My Letters

The **My Letters** menu shows correspondence specifically assigned to you personally, as distinct from institution-wide queues.

### 10.1 Accept Assigned Letters

**Menu:** My Letters → Accept Assigned Letters

Letters that an administrator or senior user has specifically assigned to you appear here.

1. Click **My Letters → Accept Assigned Letters**.
2. Review each letter — you can view its details before accepting.
3. Click **Accept** to acknowledge you have received the assignment.
4. Once accepted, the letter moves to your [Assigned & Accepted Letter List](#102-my-assigned--accepted-letter-list).

> Accepting a letter means you take responsibility for actioning it. You should record any actions you take (see the letter detail view).

> **Prefer to automate this?** The same accept → action → reassign workflow is
> available over the REST API. See
> **[Working with My Assigned Letters via the API](Working-with-My-Assigned-Letters-via-the-API)**.

---

### 10.2 My Assigned & Accepted Letter List

**Menu:** My Letters → My Assigned & Accepted Letter List

A full list of all letters that have been assigned to you and that you have accepted. Use this as your personal workload view.

- Filter by date, status, or subject.
- Click a letter to open it, record an action, or view its history.

#### Recording an Action on a Letter

1. Open the letter from this list.
2. In the **Actions** section, click **Add Action**.
3. Describe the action taken (e.g., replied, escalated, filed).
4. Click **Save**. The action is date-stamped and logged.

---

### 10.3 Receive Copy/Forwarded Letters

**Menu:** My Letters → Receive Copy/Forwarded Letters

When another institution or user forwards or copies a letter to you personally, it appears here for acceptance.

1. Click **My Letters → Receive Copy/Forwarded Letters**.
2. Review the list of forwarded letters pending your acceptance.
3. Click **Accept** to bring the letter into your personal accepted list.

---

### 10.4 My Received Copy/Forwarded Letters

**Menu:** My Letters → My Received Copy/Forwarded Letters

A list of all copy/forwarded letters you have accepted. Use this to:

- Review letters forwarded to you from other institutions.
- Record actions taken in response.
- Track the history of forwarded correspondence.

---

## 11. Reports

**Menu:** Reports (top-level menu item)

The Reports section provides summaries and analytics on document and correspondence activity.

### Institutional Reports

After clicking **Reports**, you are taken to the institution reports dashboard. Available reports include:

| Report | Description |
|---|---|
| Received Letters Summary | Count and list of letters received within a date range |
| Assignment Reports | Letters assigned to staff with current status |
| Pending Actions | Letters waiting for action by staff |
| Forwarded/Copied Letters | Routing history for forwarded correspondence |
| File Movement Reports | File transfers within and between institutions |

### Filtering Reports

Each report page includes filter controls:
- **Date From / Date To** — Restrict results to a date range.
- **Institution / Area** — Filter by institution or geographic area (where applicable).
- **Status** — Filter by letter/file status.

Click **Search** or **Generate** to run the report.

### Exporting Reports

Most reports offer:
- **Export to Excel** — Download the data as a spreadsheet.
- **Export to PDF** — Generate a printable report.

---

## 12. Administration

**Menu:** Administration (top-level menu item)

The Administration section is divided into Institution Administration (for institution-level admins) and National Administration (for system-wide admins).

### 12.1 Institution Administration

Access: requires **Institution Administration** privilege.

#### Managing Your Institution

- View and edit institution name, address, contact details, and classification.
- Configure **preferences** — institution-level defaults and settings.
- Manage **authorized areas** — the geographic areas your institution operates within.
- Manage **authorized institutions** — external institutions your staff can interact with.

#### Managing Users

| Task | Description |
|---|---|
| **New User** | Create a user account for a staff member. Enter full name, username, email, and initial password. |
| **User List** | View all users registered at your institution. |
| **Edit User** | Update a user's name, email, or role. |
| **Change Password** | Reset a user's password. |
| **User Privileges** | Assign or remove individual privileges for a user (see [Section 14](#14-user-roles--privileges-reference)). |

#### Adding a New User — Step by Step

1. Go to **Administration → New User**.
2. Enter:
   - **Full Name**
   - **Username** (must be unique across the system)
   - **Email Address**
   - **Initial Password**
3. Click **Save**.
4. Go to **Administration → User Privileges**, select the new user, and assign the appropriate privileges.
5. The user can now log in.

---

### 12.2 National Administration

Access: requires **System Administration** privilege.

National Administrators have system-wide access across all institutions.

#### Managing All Institutions

- **Institution List** — View and search all registered institutions.
- **Institution List with Users** — See which users are active at each institution.
- **Create Institution** — Register a new institution with its name, type, address, and area.
- **Bulk: Add Multiple Institutions with a User** — Onboard multiple institutions at once.

#### Managing Areas

Geographic areas define the administrative hierarchy (MOH areas, districts, provinces).

- **Area List** — View all configured areas.
- **Create / Edit Area** — Add or modify an area's name and hierarchy level.
- **Bulk: Add Multiple MOH Areas with Users** — Create multiple areas and associated user accounts in one operation.

#### Managing Users (National Level)

| Task | Description |
|---|---|
| **New User** | Create a national-level user account |
| **User List** | List all users across all institutions |
| **Edit User** | Modify any user's details |
| **Reset Password** | Reset any user's password |
| **Privilege Tree** | Configure the master list of available privileges |
| **User Privileges** | Assign privileges to any user |
| **Bulk Privilege Assignment** | Assign privileges to multiple users at once |

---

## 13. Help

**Menu:** Help

The Help menu provides support resources:

| Item | Description |
|---|---|
| **User Manual** | This document |
| **Feedback** | Submit feedback or report an issue to the system administrators |
| **Contact Us** | Contact details for support |
| **About** | Version and system information |

---

## 14. User Roles & Privileges Reference

### Role Levels

| Role | Description |
|---|---|
| **National** | Full access to all institutions, areas, national reports, and system administration |
| **Institutional** | Access scoped to a single institution |

### Privileges

Privileges control which menu items and actions are available to a user. They are assigned by administrators.

#### File Management

| Privilege | What it allows |
|---|---|
| `Add_File` | Create new files |
| `Edit_File` | Modify existing files |
| `Transfer_File` | Transfer files to other users/institutions |
| `Receive_File` | Accept transferred files |
| `Search_File` | Search the file registry |
| `Retire_File` | Archive/close files |

#### Institutional Mail Management

| Privilege | What it allows |
|---|---|
| `Add_Letter` | Record new received letters |
| `Edit_Letter` | Modify letter details |
| `Assign_Letter` | Assign letters to staff members |
| `Transfer_Letter` | Transfer letters to other institutions |
| `Receive_Letter` | Accept incoming assigned letters |
| `Retire_Letter` | Archive/close letters |
| `Search_Letter` | Search the letter registry |
| `Add_Actions_To_Letter` | Record actions taken on a letter |
| `Remove_Actions_To_Letter` | Remove erroneously recorded actions |

#### Mail Branch

| Privilege | What it allows |
|---|---|
| `Add_Letter_Postal_Branch` | Add letters at the mail branch |
| `Edit_Letter_Postal_Branch` | Edit mail branch letter entries |
| `Retire_Letter_Postal_Branch` | Archive mail branch letters |
| `Search_Letter_Postal_Branch` | Search mail branch letters |

#### Institution Administration

| Privilege | What it allows |
|---|---|
| `Manage_Institution_Users` | Create and manage users within the institution |
| `Manage_Authorised_Areas` | Configure authorized geographic areas |
| `Manage_Authorised_Institutions` | Configure authorized partner institutions |

#### System Administration (National)

| Privilege | What it allows |
|---|---|
| `Manage_Users` | Create and manage all users across all institutions |
| `Manage_Metadata` | Manage system configuration metadata |
| `Manage_Area` | Create and manage geographic areas |
| `Manage_Institutions` | Create and manage all institutions |
| `Manage_Forms` | Manage data entry forms |

#### Monitoring & Evaluation

| Privilege | What it allows |
|---|---|
| `Monitoring_and_evaluation` | Access the M&E module |
| `Monitoring_and_evaluation_reports` | View M&E reports |
| `View_individual_data` | View individual-level records |
| `View_aggragate_date` | View aggregate/summary data |

---

## 15. Troubleshooting

### I cannot log in
- Check that your username and password are correct (passwords are case-sensitive).
- Your account may have been deactivated — contact your Institution Administrator.
- Ensure your browser accepts cookies.

### A menu item is missing
- You may not have the required privilege. Contact your Institution Administrator to review your privileges.

### My session expired
- Sessions time out after 60 minutes of inactivity. Log in again. Unsaved work is lost.

### I cannot assign a letter to a user
- Confirm the user is active and belongs to your institution.
- Confirm you have the `Assign_Letter` privilege.

### A forwarded letter is not in my queue
- Check both queues:
  - **Institution-level:** Receive Letters → Accept Letters
  - **Personal:** My Letters → Receive Copy/Forwarded Letters

### I need to reset a user's password
- Institution Admins: go to **Administration → Change Password** and select the user.
- National Admins: go to the national user list and select the user.

### Reporting an issue
- Use **Help → Feedback** to submit a report to the system administrators.

---

*Document Management Information System — User Manual*
*Health Information Unit, Ministry of Health, Sri Lanka*
