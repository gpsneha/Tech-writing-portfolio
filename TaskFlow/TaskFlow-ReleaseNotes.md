# TaskFlow Release Notes

**Version:** 1.2  
**Last updated:** December 2026  
**Applies to:** TaskFlow Web App  

---

## Table of contents

1. [Overview](#1-overview)
   - [How release notes are organized](#11-how-release-notes-are-organized)
   - [Related documentation](#12-related-documentation)
2. [Version 1.2 (December 2026)](#2-version-12-december-2026)
   - [New features](#21-new-features)
   - [Improvements](#22-improvements)
   - [Bug fixes](#23-bug-fixes)
3. [Version 1.1 (October 2026)](#3-version-11-october-2026)
   - [New features](#31-new-features)
   - [Improvements](#32-improvements)
   - [Bug fixes](#33-bug-fixes)

---

## 1. Overview

This document summarizes new features, product improvements, and bug fixes across TaskFlow releases. TaskFlow cloud workspaces update automatically with no downtime required.

### 1.1 How release notes are organized

Each release section groups changes into three categories:

* **New features:** Major tools and integrations added to TaskFlow.
* **Improvements:** Updates that make existing workflows faster or easier to use.
* **Bug fixes:** Resolved issues affecting boards, cards, notifications, or workspace settings.

### 1.2 Related documentation

| Document | Description |
|---|---|
| [TaskFlow Sample Portfolio](TaskFlow-readme.md) | Overview of the TaskFlow sample documentation set |
| [TaskFlow User Guide](TaskFlow-UserGuide.md) | End-to-end guide for creating boards, managing cards, and filtering tasks |
| [TaskFlow Admin Guide](TaskFlow-AdminGuide.md) | Step-by-step setup guide for workspace roles, security, and integrations |

---

## 2. Version 1.2 (December 2026)

Version 1.2 introduces enterprise single sign-on (SSO), Google Calendar due-date syncing, and faster workspace-wide search.

### 2.1 New features

**SAML 2.0 single sign-on (SSO)**  
Workspace admins can now connect identity providers such as Okta, Google Workspace, and Microsoft Entra ID so team members can sign in with their company credentials. For setup steps, see the [TaskFlow Admin Guide](TaskFlow-AdminGuide.md).

**Google Calendar sync**  
Once connected by a workspace admin, card due dates automatically appear on team members' Google Calendars and update whenever a due date changes in TaskFlow.

**Global workspace search (`Ctrl+K` / `Cmd+K`)**  
Press **Ctrl+K** (Windows/Linux) or **Cmd+K** (Mac) from any screen to search cards, boards, labels, and teammates across your entire workspace. See [Use global search](TaskFlow-UserGuide.md#62-use-global-search) in the User Guide.

### 2.2 Improvements

* **Red overdue badges:** Cards past their due date now display a high-contrast red badge on the board view so bottlenecks stand out immediately.
* **Bulk member invitations:** Admins can now paste up to 25 comma-separated email addresses at once when inviting new teammates.
* **Checklist progress bar:** Cards with checklists now display a live completion percentage on the board front without opening the card.

### 2.3 Bug fixes

* **Fixed duplicate Slack alerts:** Resolved an issue where moving a card rapidly between lists sent duplicate notifications to a linked Slack channel.
* **Fixed filter reset on board reload:** Board filters now stay active when refreshing the browser tab instead of resetting to the default view.
* **Fixed attachment link validation:** Resolved an error that prevented users from attaching valid Google Drive and OneDrive URLs containing query parameters.

---

## 3. Version 1.1 (October 2026)

Version 1.1 focused on workspace security controls, Slack notifications, and board archiving tools.

### 3.1 New features

**Slack channel notifications**  
Workspace admins can connect TaskFlow to Slack and route real-time card updates—such as new assignments, status moves, and due-date reminders—to dedicated project channels.

**Two-factor authentication (2FA)**  
Workspace admins can now require authenticator-app 2FA for all workspace members to strengthen account security.

**Workspace archive management**  
Admins can view, restore, or permanently delete archived boards and cards from **Settings** > **Archive**.

### 3.2 Improvements

* **Multi-criteria board filtering:** Users can now combine **Member**, **Label**, and **Due date** filters at the same time on any board.
* **Faster CSV and JSON data exports:** Improved export speed for workspaces with more than 5,000 cards.

### 3.3 Bug fixes

* **Fixed guest board visibility:** Resolved an issue where **Guest** users briefly saw private board titles in the left navigation sidebar.
* **Fixed email digest timing:** Corrected a timezone offset bug that delayed daily notification digests by one hour for users in `Asia/Kolkata` and `Europe/London`.
