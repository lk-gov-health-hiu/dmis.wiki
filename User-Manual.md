# DMIS User Manual
## Document Management Information System

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Getting Started](#2-getting-started)
   - [Logging In](#21-logging-in)
   - [Navigating the Interface](#22-navigating-the-interface)
   - [Dashboard Overview](#23-dashboard-overview)
   - [Switching Institutions](#24-switching-institutions)
   - [Logging Out & Session Timeout](#25-logging-out--session-timeout)
3. [Navigation Menu](#3-navigation-menu)
4. [Document Management](#4-document-management)
   - [File Management](#41-file-management)
   - [Letter Management](#42-letter-management)
   - [Mail Branch Operations](#43-mail-branch-operations)
   - [Unit-Level Letters](#44-unit-level-letters)
5. [Institutional Letter Workflows](#5-institutional-letter-workflows)
   - [Incoming Letter Registry](#51-incoming-letter-registry)
   - [Accepting Assigned Letters](#52-accepting-assigned-letters)
   - [Copy & Forward Letters](#53-copy--forward-letters)
   - [Generating Outgoing Letters](#54-generating-outgoing-letters)
6. [Institution Administration](#6-institution-administration)
   - [Managing Your Institution](#61-managing-your-institution)
   - [Managing Users](#62-managing-users)
   - [Managing User Privileges](#63-managing-user-privileges)
7. [National Administration](#7-national-administration)
   - [Managing All Institutions](#71-managing-all-institutions)
   - [Managing Areas](#72-managing-areas)
   - [Bulk Operations](#73-bulk-operations)
8. [Reports & Analytics](#8-reports--analytics)
   - [Institutional Reports](#81-institutional-reports)
   - [National Reports](#82-national-reports)
9. [User Profile & Account Settings](#9-user-profile--account-settings)
10. [User Roles & Privileges Reference](#10-user-roles--privileges-reference)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Introduction

The **Document Management Information System (DMIS)** is a web-based application designed for managing official documents, letters, and files within health institutions. It provides a structured workflow for:

- Recording and tracking **received letters** (by post or by hand)
- Managing **outgoing letters** generated within the system
- Tracking **file** movement between departments and institutions
- **Assigning** correspondence to staff members and recording actions taken
- **Forwarding and routing** letters to other institutions, units, or persons
- Generating **reports and analytics** on document activity

DMIS supports multiple institutions operating under a national health authority, with role-based access control ensuring each user sees only what they are authorized to access.

---

## 2. Getting Started

### 2.1 Logging In

1. Open your web browser and navigate to the DMIS application URL provided by your system administrator.
2. Enter your **Username** and **Password**.
3. Click **Login**.

> If you have forgotten your password, contact your Institution Administrator or System Administrator to have it reset.

### 2.2 Navigating the Interface

After login, you will see:

- **Top navigation bar** — Application name, user context, and quick-access controls.
- **Left/top menu** — Main navigation links, dynamically shown based on your assigned privileges.
- **Main content area** — The active page or dashboard.

### 2.3 Dashboard Overview

The home page (`/index.xhtml`) displays your **Institution Dashboard**, which shows a summary of document activity for your institution, including pending letters, recent actions, and key statistics.

- **National users** see a national-level dashboard with aggregated data across all institutions.
- **Institutional users** see data scoped to their own institution.

### 2.4 Switching Institutions

If your account is associated with multiple institutions:

1. Go to **My Profile → Change Logged Institution** (`/webUser/change_logged_institute.xhtml`).
2. Select the institution you wish to work under.
3. The interface will refresh to reflect that institution's data.

### 2.5 Logging Out & Session Timeout

- To log out, use the **Logout** link in the navigation bar.
- Sessions automatically expire after **60 minutes** of inactivity. You will be redirected to the timeout page (`/timeout.xhtml`) and prompted to log in again.

---

## 3. Navigation Menu

The menu is role-based. Depending on your assigned privileges, you will see some or all of the following sections:

| Menu Section | Description | Required Privilege |
|---|---|---|
| **Dashboard** | Home page with summary statistics | (All users) |
| **File Management** | Create, search, transfer, and receive files | `File_Management` |
| **Mail Management** | Record, assign, and track received letters | `Institutional_Mail_Management` |
| **Mail Branch** | Postal/mail branch letter operations | `Mail_Branch_Mail_Management` |
| **Reports** | Institution and national reports | Varies |
| **Institution Admin** | Manage users, preferences, and settings | `Institution_Administration` |
| **National Admin** | Manage all institutions, areas, and users | `System_Administration` |
| **My Profile** | Personal account settings | (All users) |

---

## 4. Document Management

### 4.1 File Management

Files represent physical or electronic folders/dockets that move between staff members and departments.

#### Creating a New File

1. Navigate to **File Management → New File** (`/document/file.xhtml`).
2. Fill in the required fields:
   - **File Number** — Unique identifier for the file.
   - **Subject / Description** — Brief description of the file's contents.
   - **Responsible Institution** — The owning institution.
   - **Date Created** — Date the file was opened.
3. Click **Save** to create the file.

#### Searching for a File

1. Navigate to **File Management → Search Files** (`/document/file_search.xhtml`).
2. Enter the file number or any known details.
3. Click **Search** to retrieve matching records.
4. Click on a result to open **File View** (`/document/file_view.xhtml`) for full details.

#### Viewing the File Ledger

The **File Ledger** (`/document/file_ledger.xhtml`) provides a registry of all files and their current status and location. Use this to audit file movements.

#### Transferring a File

1. Open the file from search results or the ledger.
2. Use the **Transfer** action to assign the file to another user or institution.
3. The receiving party must **receive** the file to confirm the transfer.

#### Receiving a File

1. Navigate to **File Management → Receive Files** (`/document/file_receive.xhtml`).
2. Files transferred to your institution or user account will be listed here.
3. Select the file and click **Receive / Accept** to confirm receipt.

#### Retiring a File

When a file is no longer active, it can be retired (archived) to remove it from active workloads. Open the file and use the **Retire** action (requires `Retire_File` privilege).

---

### 4.2 Letter Management

Letters represent incoming or outgoing correspondence managed at the institutional level.

#### Recording a Received Letter

1. Navigate to **Mail Management → Add Letter** (`/document/letter.xhtml`).
2. Complete the form:
   - **Letter Date** — Date on the letter itself.
   - **Received Date** — Date your institution received the letter.
   - **Method of Receipt** — By post, by hand, email, etc.
   - **Registration Number** — The letter's unique reference number.
   - **From Institution / Person** — Who sent the letter.
   - **Subject** — Brief description of the letter's subject.
   - **Attachments** — Upload any scanned copies if available.
3. Click **Save**.

#### Searching Letters

1. Navigate to **Mail Management → Search Letters** (`/document/letter_search.xhtml`).
2. Apply filters: date range, registration number, sender, subject, status.
3. Click **Search** to view results.
4. Click a result to open **Letter View** (`/document/letter_view.xhtml`).

#### Viewing the Letter List

Navigate to **Mail Management → Letter List** (`/document/letter_list.xhtml`) to see all letters in the system for your institution, with filtering and sorting options.

#### Adding Actions to a Letter

Once a letter is assigned to you:

1. Open the letter from your assigned letters list.
2. Use the **Add Action** section to record what action was taken (e.g., replied, forwarded to department).
3. Actions are date-stamped and logged for audit purposes.
4. Use **Remove Action** if an action was entered in error (requires `Remove_Actions_To_Letter` privilege).

---

### 4.3 Mail Branch Operations

The Mail Branch module is designed for staff managing physical incoming and outgoing post.

#### Recording a Mail Branch Letter

1. Navigate to **Mail Branch → Add Letter** (`/document/letter_mail_branch.xhtml`).
2. Fill in the postal details:
   - **Envelope / Postal Number**
   - **Date Received at Mail Branch**
   - **Addressed To** (department or person)
   - **From** (external sender)
3. Click **Save**.
4. View the entry in **Mail Branch Letter View** (`/document/letter_mail_branch_view.xhtml`).

#### Registering Mail Branch Sent Items

Navigate to **Mail Branch → Register Sent Items** (`/institution/register_mail_branch_sent.xhtml`) to log outgoing post dispatched from the mail branch.

---

### 4.4 Unit-Level Letters

Unit-level letters allow individual departments or units within an institution to manage their own letter registry independently.

| Action | Page |
|---|---|
| Add Unit Letter | `/document/unit_letter_add.xhtml` |
| Edit Unit Letter | `/document/unit_letter_edit.xhtml` |
| List Unit Letters | `/document/unit_letter_list.xhtml` |
| View Unit Letter | `/document/unit_letter_view.xhtml` |

---

## 5. Institutional Letter Workflows

### 5.1 Incoming Letter Registry

All letters received by the institution are recorded in the **Incoming Letters Registry** (`/institution/letter_received_registry.xhtml`). This provides a central view of all correspondence and its current status (pending assignment, assigned, actioned, etc.).

To register receipt of a new incoming letter:

1. Navigate to **Mail Management → Receive & Register** (`/institution/letter_receive_register.xhtml`).
2. Select the letter from the list of letters pending formal registration.
3. Confirm the received date and click **Register**.

To receive letters into your queue generally:

- Navigate to **Mail Management → Receive Letters** (`/institution/receive_letters.xhtml`).

---

### 5.2 Accepting Assigned Letters

When an administrator or senior user assigns a letter to you, it appears in your assigned letters queue.

#### Accepting a Single Assigned Letter

1. Navigate to **Mail Management → Accept My Assigned Letters** (`/institution/accept_my_assigned_letters.xhtml`).
2. Review the list of letters assigned to you.
3. Click **Accept** next to a letter to acknowledge it.
4. Accepted letters move to your **Accepted Letters** view (`/institution/accepted_my_assigned_letters.xhtml`).

#### Bulk Assignment (Administrators)

Administrators can assign multiple letters at once:

1. Navigate to **Mail Management → Assign Letters** (`/institution/assign_multiple_letters.xhtml`).
2. Select one or more letters from the list.
3. Choose the staff member to assign them to.
4. Click **Assign**.

---

### 5.3 Copy & Forward Letters

Letters can be copied or forwarded to other institutions, units, or persons. This creates a routing record for each destination.

#### Registering a Copy/Forward

1. Navigate to **Mail Management → Copy/Forward Register** (`/institution/letter_copy_forward_register.xhtml`).
2. Select the letter to be forwarded.
3. Choose the destination(s) — institution, unit, or individual.
4. Click **Send**.

#### Accepting Forwarded Letters

When another institution forwards a letter to you:

1. Navigate to **Mail Management → Accept Copy/Forwarded Letters** (`/institution/accept_copy_forwards.xhtml`) — to accept letters sent to your institution.
2. Or go to **Accept My Copy/Forwarded Letters** (`/institution/accept_my_copy_forwarded_letters.xhtml`) — to accept letters specifically addressed to you personally.
3. Click **Accept** to acknowledge receipt.
4. Accepted forwards appear in **Accepted Copy/Forwarded Letters** (`/institution/accepted_my_copy_forwarded_letters.xhtml`).

#### Adding a New Letter to the Registry

To add a fresh letter entry into the institutional registry:

1. Navigate to **Mail Management → New Letter Registry** (`/institution/registry_new_letter.xhtml`).
2. Enter all relevant details and save.

---

### 5.4 Generating Outgoing Letters

The system can generate formal outgoing letters from within DMIS.

1. Navigate to **Mail Management → Generate Letter** (`/document/letter_generate.xhtml`).
2. Fill in:
   - **From Institution** — Your institution.
   - **To** — Destination institution(s) or person(s).
   - **Subject and Body** — Letter content.
   - **Date** — Letter date.
3. Click **Generate** to create and save the letter.
4. Preview the generated letter via **View Generated Letter** (`/document/letter_generate_view.xhtml`).
5. The letter is tracked in the system and can be used as a reference in future routing.

---

## 6. Institution Administration

Access: **Institution Admin** menu (requires `Institution_Administration` privilege)

### 6.1 Managing Your Institution

#### Viewing & Editing Institution Details

1. Navigate to **Institution Admin → Institution** (`/institution/admin/institution.xhtml`).
2. Update the institution's name, address, contact details, and classification.
3. Click **Save**.

#### Preferences

Adjust institution-level settings and defaults at **Institution Admin → Preferences** (`/institution/admin/preferences.xhtml`).

#### Managing Authorized Areas & Institutions

- **Authorized Areas** — Define which geographic areas your institution can operate in.
- **Authorized Institutions** — Define which external institutions your staff can interact with.

Both are managed from the Institution Admin section.

---

### 6.2 Managing Users

#### Adding a New User

1. Navigate to **Institution Admin → New User** (`/institution/admin/user_new.xhtml`).
2. Fill in:
   - **Full Name**
   - **Username** — Must be unique.
   - **Email Address**
   - **Role** — Institutional user.
   - **Initial Password**
3. Click **Save**. The user can now log in.

#### Listing and Editing Users

- **User List** (`/institution/admin/user_list.xhtml`) — View all users in your institution.
- **Edit User** (`/institution/admin/user_edit.xhtml`) — Modify user details.
- **Change Password** (`/institution/admin/user_password.xhtml`) — Reset a user's password.

---

### 6.3 Managing User Privileges

1. Navigate to **Institution Admin → User Privileges** (`/institution/admin/user_privileges.xhtml`).
2. Select the user from the list.
3. Check or uncheck privileges from the privilege tree.
4. Click **Save** to apply changes.

> See [Section 10](#10-user-roles--privileges-reference) for a full list of available privileges.

---

## 7. National Administration

Access: **National Admin** menu (requires `System_Administration` privilege)

### 7.1 Managing All Institutions

#### Viewing All Institutions

Navigate to **National Admin → Institution List** (`/national/admin/institution_list.xhtml`) to see all registered institutions across the country.

Click an institution to view details or edit. Use **Institutions with Users** (`/national/admin/institution_list_with_users.xhtml`) to see which users are registered at each institution.

#### Creating an Institution

1. Navigate to **National Admin → Institution** (`/national/admin/institution.xhtml`).
2. Enter the institution's name, type, address, and associated area.
3. Click **Save**.

#### National User Management

| Action | Page |
|---|---|
| Create New User | `/national/admin/user_new.xhtml` |
| List All Users | `/national/admin/user_list.xhtml` |
| Edit User | `/national/admin/user_edit.xhtml` |
| Reset Password | `/national/admin/user_password.xhtml` |
| Manage Privilege Tree | `/national/admin/privileges.xhtml` |
| Assign User Privileges | `/national/admin/user_privileges.xhtml` |
| Bulk Privilege Assignment | `/national/admin/multiple_user_privilages.xhtml` |

---

### 7.2 Managing Areas

Geographic areas (MOH areas, districts, provinces) define the administrative hierarchy.

| Action | Page |
|---|---|
| Create / Edit Area | `/national/admin/area.xhtml` |
| List All Areas | `/national/admin/area_list.xhtml` |
| Bulk MOH Area + User Creation | `/national/admin/add_multiple_moh_areas_with_users.xhtml` |

---

### 7.3 Bulk Operations

For rapid onboarding of institutions and users:

| Action | Page |
|---|---|
| Add Multiple Institutions with a User | `/national/admin/add_multiple_institutions_with_a_user.xhtml` |
| Add Multiple Users | `/national/admin/add_multiple_users.xhtml` |

---

## 8. Reports & Analytics

### 8.1 Institutional Reports

Navigate to **Reports → Institutional Reports** (`/institution/reports_index.xhtml`).

Available report categories:

- **Received Letters Summary** — Count and list of letters received within a date range.
- **Assignment Reports** — Letters assigned to staff, with status.
- **Pending Actions** — Letters awaiting action by staff.
- **Forwarded/Copied Letters** — Routing history.
- **File Movement Reports** — File transfers within and between institutions.

Use the date pickers and filter controls on each report page to narrow results. Most reports offer:

- **Export to Excel** — Download data as a spreadsheet.
- **Export to PDF** — Generate a printable report.

---

### 8.2 National Reports

Navigate to **Reports → National Reports** (`/national/reports_index.xhtml`).

#### Letter Reports

| Report | Page |
|---|---|
| Daily Letter Counts | `/national/daily_counts_letters.xhtml` |
| Institution-wise Letter Counts | `/national/institution_counts_letters.xhtml` |

#### National Search

Use the **National Search** (`/national/search.xhtml`) to query documents across all institutions simultaneously.

#### Performance & Analysis

| Report | Page |
|---|---|
| Institution Performance Report | `/national/institution_vice_peformance_report.xhtml` |
| Count of Tests by Institution Type | `/national/count_of_tests_by_institution_type.xhtml` |
| Count by Ordered Institution | `/national/count_of_tests_by_ordered_institution.xhtml` |
| Count by RDHS | `/national/count_of_tests_by_rdhs.xhtml` |
| Count by PDHS | `/national/count_of_tests_by_pdhs.xhtml` |
| Positivity Rate by RDHS | `/national/positivity_rate_by_rdhs.xhtml` |

#### District & Area Reports

| Report | Page |
|---|---|
| District Counts | `/national/district_counts.xhtml` |
| Results by MOH Area | `/national/count_of_results_by_moh_area.xhtml` |
| Ordering by MOH Area | `/national/ordering_category_moh.xhtml` |
| Ordering by District | `/national/ordering_category_district.xhtml` |

#### Analysis Hub

Navigate to `/national/analysis_index.xhtml` for access to all advanced analytical reports.

---

## 9. User Profile & Account Settings

All users can manage their own account from the **My Profile** section.

| Action | Page |
|---|---|
| View My Details | `/webUser/my_details.xhtml` |
| Change My Password | `/webUser/my_password.xhtml` or `/change_my_password.xhtml` |
| Change My Username | `/change_my_username.xhtml` |
| Update My Personal Details | `/change_my_details.xhtml` |
| Update My Institution Details | `/change_my_institution_details.xhtml` |
| View My Privileges | `/webUser/privileges.xhtml` |
| View My Transaction History | `/webUser/transactions.xhtml` |
| View Suspicious Login Attempts | `/webUser/suspicious_logins.xhtml` |
| Switch Institution | `/webUser/change_logged_institute.xhtml` |

---

## 10. User Roles & Privileges Reference

### Role Levels

| Role Level | Description |
|---|---|
| **National** | Full access to all institutions, areas, national reports, and system administration. |
| **Institutional** | Access scoped to a single institution; manages that institution's documents and users. |

### Privilege Reference

#### File Management

| Privilege | Description |
|---|---|
| `Add_File` | Create new files |
| `Edit_File` | Modify existing files |
| `Transfer_File` | Transfer files to other users/institutions |
| `Receive_File` | Accept files transferred to you |
| `Search_File` | Search the file registry |
| `Retire_File` | Archive/close files |

#### Institutional Mail Management

| Privilege | Description |
|---|---|
| `Add_Letter` | Record new received letters |
| `Edit_Letter` | Modify letter details |
| `Assign_Letter` | Assign letters to staff members |
| `Transfer_Letter` | Transfer letters to other institutions |
| `Receive_Letter` | Accept incoming assigned letters |
| `Retire_Letter` | Archive/close letters |
| `Search_Letter` | Search the letter registry |
| `Add_Actions_To_Letter` | Record actions taken on a letter |
| `Remove_Actions_To_Letter` | Remove erroneously added actions |

#### Mail Branch

| Privilege | Description |
|---|---|
| `Add_Letter_Postal_Branch` | Add letters at the postal/mail branch level |
| `Edit_Letter_Postal_Branch` | Edit mail branch letter entries |
| `Retire_Letter_Postal_Branch` | Archive mail branch letters |
| `Search_Letter_Postal_Branch` | Search mail branch letters |

#### Institution Administration

| Privilege | Description |
|---|---|
| `Manage_Institution_Users` | Create and manage users within the institution |
| `Manage_Authorised_Areas` | Configure authorized geographic areas |
| `Manage_Authorised_Institutions` | Configure authorized partner institutions |

#### System Administration (National)

| Privilege | Description |
|---|---|
| `Manage_Users` | Create and manage all users across all institutions |
| `Manage_Metadata` | Manage system configuration metadata |
| `Manage_Area` | Create and manage geographic areas |
| `Manage_Institutions` | Create and manage all institutions |
| `Manage_Forms` | Manage data entry forms |

#### Monitoring & Evaluation

| Privilege | Description |
|---|---|
| `Monitoring_and_evaluation` | Access the M&E module |
| `Monitoring_and_evaluation_reports` | View M&E reports |
| `View_individual_data` | View individual-level records |
| `View_aggragate_date` | View aggregate/summary data |

---

## 11. Troubleshooting

### I cannot log in

- Verify your username and password are correct (passwords are case-sensitive).
- Check that your account has not been deactivated — contact your Institution Admin.
- Ensure your browser accepts cookies.

### I do not see a menu item I expect

- Your account may not have the required privilege. Contact your Institution Administrator to review your privileges (`/institution/admin/user_privileges.xhtml`).

### Session expired / Timeout page

- Your session was idle for more than 60 minutes and has expired. Log in again. Any unsaved work will be lost.

### I cannot assign a letter to a user

- Verify the user is active and belongs to your institution.
- Confirm you have the `Assign_Letter` privilege.

### I cannot find an institution when entering a letter

- The institution may need to be added to the authorized institutions list. Contact your admin, or use the **Add Institution During Letter Entry** feature (`/institution/institution_at_letter_entry.xhtml`).

### A forwarded letter is not appearing in my acceptance queue

- Confirm the forwarding institution sent it to your institution/user account specifically.
- Check both queues:
  - Institution-level: `/institution/accept_copy_forwards.xhtml`
  - Personal: `/institution/accept_my_copy_forwarded_letters.xhtml`

### I need to reset a user's password

- Institution Admins: go to `/institution/admin/user_password.xhtml` and select the user.
- National Admins: go to `/national/admin/user_password.xhtml`.

### Reporting an issue

- Use the **Feedback** page (`/feedback.xhtml`) to submit a report to the system administrators.
- Refer to the **Troubleshooter** (`/troubleschooter.xhtml`) for guided diagnostics.

---

*Document Management Information System — User Manual*
*Health Information Unit, Ministry of Health, Sri Lanka*
