# TaskFlow Admin Guide

**Version:** 1.2  
**Last updated:** December 2026  
**Applies to:** TaskFlow Web App (Business and Enterprise plans)  

---

## Table of contents

1. [Introduction](#1-introduction)
   - [Who this guide is for](#11-who-this-guide-is-for)
   - [What you will learn](#12-what-you-will-learn)
   - [How to use this guide](#13-how-to-use-this-guide)
   - [Related documentation](#14-related-documentation)
2. [Workspace setup and settings](#2-workspace-setup-and-settings)
   - [Update workspace profile](#21-update-workspace-profile)
   - [Set default board visibility](#22-set-default-board-visibility)
   - [Configure file attachment rules](#23-configure-file-attachment-rules)
3. [Managing members and roles](#3-managing-members-and-roles)
   - [Workspace roles and permissions](#31-workspace-roles-and-permissions)
   - [Invite new members](#32-invite-new-members)
   - [Change a user role](#33-change-a-user-role)
   - [Deactivate or remove a member](#34-deactivate-or-remove-a-member)
4. [Security and login settings](#4-security-and-login-settings)
   - [Enforce password rules](#41-enforce-password-rules)
   - [Require two-factor authentication (2FA)](#42-require-two-factor-authentication-2fa)
   - [Configure single sign-on (SSO)](#43-configure-single-sign-on-sso)
5. [Connecting integrations](#5-connecting-integrations)
   - [Connect Slack notifications](#51-connect-slack-notifications)
   - [Connect Google Calendar](#52-connect-google-calendar)
6. [Data backups and exports](#6-data-backups-and-exports)
   - [Export workspace data](#61-export-workspace-data)
   - [Manage archived boards and cards](#62-manage-archived-boards-and-cards)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Introduction

### 1.1 Who this guide is for

This guide is written for **workspace admins** and **IT managers** responsible for setting up, securing, and managing TaskFlow for their organization.

If you are a team member looking for instructions on creating boards and managing daily tasks, see the [TaskFlow User Guide](TaskFlow-Userguide.md).

### 1.2 What you will learn

This guide covers:

- How to configure general workspace settings and board permissions
- How to invite members, assign roles, and remove inactive accounts
- How to set up password policies, two-factor authentication (2FA), and single sign-on (SSO)
- How to connect TaskFlow with Slack and Google Calendar
- How to export workspace data and manage archived items

### 1.3 How to use this guide

If you are setting up a new TaskFlow workspace, read [Section 2: Workspace setup and settings](#2-workspace-setup-and-settings) and [Section 3: Managing members and roles](#3-managing-members-and-roles) first. Otherwise, use the table of contents to jump directly to the setting you need.

Throughout this guide, you will see the following callouts:

> **Note:** Helpful background details or tips.

> **Important:** Required steps or security rules to review before making changes.

> **Warning:** Actions that permanently delete data or affect user access.

---

## 2. Workspace setup and settings

### 2.1 Update workspace profile

1. Sign in to TaskFlow as an **Admin**.
2. In the left navigation panel, select **Settings** > **Workspace profile**.
3. Update the following details:

| Field | Description |
| :--- | :--- |
| **Workspace name** | The display name shown to all team members (for example, *Acme Product Team*) |
| **Workspace logo** | Upload a company logo in PNG or JPG format (maximum size: **2 MB**) |
| **Default time zone** | Sets the standard time zone for due dates and reminder emails |
| **Work week** | Select whether your team's week starts on **Monday** or **Sunday** |

4. Select **Save changes**.

### 2.2 Set default board visibility

Control who can view newly created boards inside your workspace:

1. Go to **Settings** > **Permissions** > **Board visibility**.
2. Select a default visibility option for new boards:
   - **Workspace visible:** All workspace **Members** can view and join the board.
   - **Private:** Only users explicitly invited to the board can view it.
3. Select **Save**.

> **Note:** Board creators can still change visibility on individual boards unless you select **Lock default visibility**.

### 2.3 Configure file attachment rules

1. Go to **Settings** > **Security** > **File uploads**.
2. Choose which upload sources are allowed on task cards:
   - **Computer uploads** (up to **25 MB** per file)
   - **Cloud links** (Google Drive, OneDrive, Dropbox)
3. Select **Save**.

---

## 3. Managing members and roles

### 3.1 Workspace roles and permissions

TaskFlow includes three built-in user roles:

| Permission | Admin | Member | Guest |
| :--- | :---: | :---: | :---: |
| Manage workspace settings and billing | Yes | No | No |
| Invite, edit, or remove workspace users | Yes | No | No |
| Create and delete boards | Yes | Yes | No |
| Create, edit, and move task cards | Yes | Yes | Assigned boards only |
| Export workspace data | Yes | No | No |

### 3.2 Invite new members

1. Go to **Settings** > **Members**.
2. Select **Invite people**.
3. Enter one or more work email addresses, separated by commas.
4. Select a role (**Admin**, **Member**, or **Guest**).
5. If you selected **Guest**, choose the specific boards the user can access.
6. Select **Send invitations**.

> **Note:** Invitation links expire after **72 hours**. You can resend expired invitations from the **Pending invitations** tab.

### 3.3 Change a user role

1. Go to **Settings** > **Members**.
2. Find the user in the active members list.
3. Select the role dropdown next to their name and choose a new role (**Admin**, **Member**, or **Guest**).
4. Confirm the change when prompted.

> **Important:** Every workspace must have at least one active **Admin**. You cannot downgrade your own role if you are the only admin.

### 3.4 Deactivate or remove a member

When a team member leaves your organization, deactivate their account to revoke access immediately while keeping their past task history intact:

1. Go to **Settings** > **Members**.
2. Select the **More options (`...`)** menu next to the user's name.
3. Select **Deactivate member**.
4. Confirm by selecting **Deactivate**.

> **Warning:** Selecting **Remove permanently** instead of **Deactivate** unassigns the user from all active cards and cannot be undone.

---

## 4. Security and login settings

### 4.1 Enforce password rules

1. Go to **Settings** > **Security** > **Password policy**.
2. Choose your workspace password strength requirement:
   - **Standard:** Minimum 10 characters with at least one uppercase letter and one number.
   - **Strong:** Minimum 14 characters with uppercase, lowercase, number, and special symbol.
3. Optionally, set a **Password expiration** period (for example, every **90 days**).
4. Select **Save policy**.

### 4.2 Require two-factor authentication (2FA)

Two-factor authentication adds a second verification step when team members sign in:

1. Go to **Settings** > **Security** > **Two-factor authentication**.
2. Turn on **Require 2FA for all workspace members**.
3. Select **Save**.

Members will be prompted to set up an authenticator app (such as Google Authenticator or Microsoft Authenticator) the next time they sign in.

### 4.3 Configure single sign-on (SSO)

TaskFlow supports SAML 2.0 single sign-on so team members can sign in using your company identity provider (such as Okta, Azure AD, or Google Workspace):

1. Go to **Settings** > **Security** > **Single sign-on (SSO)**.
2. Select **Enable SAML SSO**.
3. Copy the **TaskFlow ACS URL** and **Entity ID** and paste them into your identity provider's SAML setup page.
4. Enter the required details from your identity provider into TaskFlow:

| Field | Description |
| :--- | :--- |
| **Identity Provider SSO URL** | The login URL provided by your identity provider |
| **Issuer / Entity ID** | The unique identifier from your identity provider |
| **X.509 Certificate** | Paste the public signing certificate from your identity provider |

5. Select **Test SSO connection** to confirm login works in a separate browser window.
6. Select **Save and activate**.

> **Important:** Always test SSO in a separate browser session before turning it on. If SSO is misconfigured, admins can still sign in using the backup login link at `https://taskflow.io`.

---

## 5. Connecting integrations

### 5.1 Connect Slack notifications

Send automatic TaskFlow updates (such as new cards, due date reminders, and completed tasks) to a Slack channel:

1. Go to **Settings** > **Integrations**.
2. Find **Slack** and select **Connect**.
3. Sign in to your Slack workspace and select **Allow** to grant permissions.
4. Choose which TaskFlow board and Slack channel you want to link (for example, `#project-updates`).
5. Select which events trigger notifications (**Card created**, **Card moved**, or **Comment added**).
6. Select **Save integration**.

### 5.2 Connect Google Calendar

Allow team members to sync card due dates with their Google Calendar:

1. Go to **Settings** > **Integrations**.
2. Find **Google Calendar** and select **Enable for workspace**.
3. Select **Save**.

Once enabled, individual users can copy their personal calendar feed URL from any board under **Board menu (`...`)** > **Sync to calendar**.

---

## 6. Data backups and exports

### 6.1 Export workspace data

Admins can download a full backup of all boards, lists, cards, and comments at any time:

1. Go to **Settings** > **Data & Exports**.
2. Select **Export workspace data**.
3. Choose an export format:
   - **CSV:** Best for opening task lists in Microsoft Excel or Google Sheets.
   - **JSON:** Best for complete backups including comments, checklists, and attachments.
4. Select **Start export**.

TaskFlow prepares the archive and sends a download link to your admin email address. Download links remain active for **48 hours**.

### 6.2 Manage archived boards and cards

1. Go to **Settings** > **Archive**.
2. Switch between the **Archived boards** and **Archived cards** tabs.
3. To restore an item back to active view, select **Restore** next to the item name.
4. To permanently remove an item, select **Delete permanently** and confirm.

> **Warning:** Permanently deleting an archived board or card removes all associated comments and files forever.

---

## 7. Troubleshooting

### Invited member did not receive the invitation email

**Symptom:** A new team member reports that no invitation email arrived in their inbox.

**Steps:**

1. Go to **Settings** > **Members** > **Pending invitations** and confirm the email address was spelled correctly.
2. Select **Resend** next to the invitation.
3. Ask the user to check their spam or junk folder and whitelist `noreply@taskflow.io`.

---

### Users see an SSO error when signing in

**Symptom:** Team members see an *Invalid SAML response* error during SSO login.

**Steps:**

1. Sign in via the backup admin URL (`https://taskflow.io`).
2. Go to **Settings** > **Security** > **Single sign-on (SSO)**.
3. Verify that your **X.509 Certificate** has not expired and that the **ACS URL** matches your identity provider settings.
4. Select **Test SSO connection** and save your changes.

---

### Slack notifications stopped posting to a channel

**Symptom:** Card updates are no longer appearing in your linked Slack channel.

**Steps:**

1. Confirm the Slack channel has not been archived or renamed to private without inviting the TaskFlow bot (`/invite @TaskFlow`).
2. Go to **Settings** > **Integrations** > **Slack** and check that the connection status shows **Active**.
3. If the token expired, select **Reconnect** and re-authorize your Slack workspace.
