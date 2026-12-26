# TaskFlow User Guide

**Version:** 1.2  
**Last updated:** December 2026  
**Applies to:** TaskFlow Web App  

---

## Table of contents

1. [Introduction](#1-introduction)
   - [Who this guide is for](#11-who-this-guide-is-for)
   - [What you will learn](#12-what-you-will-learn)
   - [How to use this guide](#13-how-to-use-this-guide)
   - [Related documentation](#14-related-documentation)
2. [Overview](#2-overview)
   - [What is TaskFlow?](#21-what-is-taskflow)
   - [Key features](#22-key-features)
   - [How TaskFlow works](#23-how-taskflow-works)
   - [Core concepts](#24-core-concepts)
   - [User roles and permissions](#25-user-roles-and-permissions)
   - [System requirements](#26-system-requirements)
3. [Getting started](#3-getting-started)
   - [Create your account](#31-create-your-account)
   - [Log in to TaskFlow](#32-log-in-to-taskflow)
   - [Create a workspace](#33-create-a-workspace)
   - [Invite your team](#34-invite-your-team)
4. [Managing boards and lists](#4-managing-boards-and-lists)
   - [Create a board](#41-create-a-board)
   - [Add and move lists](#42-add-and-move-lists)
5. [Working with task cards](#5-working-with-task-cards)
   - [Create a task card](#51-create-a-task-card)
   - [Assign members, labels, and due dates](#52-assign-members-labels-and-due-dates)
   - [Add checklists and files](#53-add-checklists-and-files)
   - [Move and archive cards](#54-move-and-archive-cards)
6. [Finding and filtering tasks](#6-finding-and-filtering-tasks)
   - [Filter a board](#61-filter-a-board)
   - [Use global search](#62-use-global-search)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Introduction

### 1.1 Who this guide is for

This guide is written for **team members**, **project managers**, and **workspace admins** who use TaskFlow to plan projects and track daily tasks.

You do not need a technical background to use this guide. If you are an admin looking to manage team security or connect external apps, see the [TaskFlow Admin Guide](admin-guide.md).

### 1.2 What you will learn

This guide covers:

- What TaskFlow is and how it works
- How to set up your account and create a workspace
- How to create boards and lists for your projects
- How to create, assign, and update task cards
- How to add checklists, files, and due dates
- How to filter and search for tasks across your workspace

### 1.3 How to use this guide

If you are new to TaskFlow, read this guide from start to finish. If you are looking for a specific task, use the table of contents to jump to that section.

Throughout this guide, you will see the following callouts:

> **Note:** Additional context or helpful information.

> **Important:** Rules or steps you must follow before proceeding.

> **Tip:** Shortcuts that help you work faster.

### 1.4 Related documentation

| Document | Description |
|---|---|
| [TaskFlow Sample Portfolio](TaskFlow-readme.md) | Overview of the TaskFlow sample documentation set |
| [TaskFlow Design Document](TaskFlow-UserGuide.md) | Architecture and system design documentation |
| [TaskFlow Admin Guide](TaskFlow-AdminGuide.md) | Step-by-step setup guide for workspace admins |
| [TaskFlow Release Notes](TaskFlow-ReleaseNnotes.md) | Summary of new features and bug fixes in each release |

---

## 2. Overview

### 2.1 What is TaskFlow?

TaskFlow is a cloud-based task management platform built for teams. It gives team members one shared place to organize projects into boards, assign daily tasks, and track progress from start to finish.

Instead of tracking work across long email threads or spreadsheets, every task becomes a card that moves across clear stages until it is complete.

### 2.2 Key features  

**Visual project boards**  
Organize each project on a dedicated board with custom columns for every stage of your workflow.

**Task cards**  
Capture task details, owners, due dates, checklists, and files inside a single card.

**Team collaboration**  
Mention teammates in comments, share updates, and attach supporting documents directly to a task.

**Smart filters and search**  
Filter large boards by assignee, label, or due date, or press **Ctrl+K** (**Cmd+K** on Mac) to search across your entire workspace.

**Role-based access**  
Control who can edit boards, invite members, or view external client projects using three clear user roles.

**Connected tools (Slack & Google Calendar)**  
Once connected by a workspace admin, receive real-time card updates in Slack and sync card due dates to your Google Calendar.


### 2.3 How TaskFlow works

TaskFlow organizes team work around three simple steps:

1. **Plan:** Create a board for your project and add lists for each stage (such as *To Do*, *In Progress*, and *Done*).
2. **Assign:** Add task cards, assign owners, set due dates, and break large tasks into checklists.
3. **Track:** Move cards from left to right as work progresses until every task reaches *Done*.

### 2.4 Core concepts

Understanding these four concepts will help you use TaskFlow effectively.

**Workspace**  
A workspace is your team's main hub. It holds all your team members and project boards in one place (for example, a *Marketing* or *Product* workspace).

**Board**  
A board represents a single project, sprint, or goal inside a workspace (for example, *Website Redesign*).

**List**  
A list is a vertical column on a board that shows a stage of work (for example, *To Do*, *In Progress*, *Review*, and *Done*).

**Card**  
A card is an individual task inside a list. Each card holds a title, description, assigned members, due date, checklist, and file attachments.

### 2.5 User roles and permissions

TaskFlow has three user roles. Your role determines what you can see and do inside a workspace.

| Role | Description | Key permissions |
|---|---|---|
| **Admin** | Full control over the workspace | Manage workspace settings, invite or remove members, create and delete all boards, export data |
| **Member** | Standard access for internal team members | Create boards, create and edit cards, upload files, comment on tasks |
| **Guest** | Limited access for external clients or contractors | View and comment only on the specific boards they are invited to |

> **Note:** Only an **Admin** can change a user's role or remove a member from a workspace.

### 2.6 System requirements

TaskFlow runs in your web browser and does not require any software installation.

| Requirement | Minimum |
|---|---|
| **Browser** | Google Chrome 110+, Mozilla Firefox 110+, Microsoft Edge 110+, Safari 16+ |
| **Internet connection** | 5 Mbps or faster |
| **Screen resolution** | 1280 x 720 or higher |

---

## 3. Getting started

### 3.1 Create your account

1. Go to `https://taskflow.io`.
2. Enter your work email address and select **Get started**.
3. Open the verification email from TaskFlow and select **Verify email**.
4. Enter your full name and create a password (at least 10 characters, including one uppercase letter and one number).
5. Select **Create account**.

### 3.2 Log in to TaskFlow

**With email and password:**

1. Go to `https://taskflow.io`.
2. Enter your email address and password.
3. Select **Sign in**.

> **Note:** If your workspace admin has enabled two-factor authentication (2FA), enter the 6-digit verification code from your authenticator app when prompted.

**With single sign-on (SSO):**

1. Go to `https://taskflow.io` and select **Sign in with SSO**.
2. Enter your work email address and select **Continue**.
3. Complete sign-in through your company identity provider (such as Okta, Google Workspace, or Microsoft Entra ID).

**Forgot your password?**

1. On the login page, select **Forgot password**.
2. Enter your email address and select **Send reset link**.
3. Open the password reset email and select **Reset password**.
4. Enter a new password and select **Save**.


### 3.3 Create a workspace

1. Sign in to TaskFlow.
2. In the left navigation panel, select **+ New workspace**.
3. Enter a **Workspace name** (for example, *Product Team*).
4. Choose your workspace visibility:
   - **Private:** Only invited people can view and join the workspace.
   - **Company:** Anyone with your company email domain can join.
5. Select **Create workspace**.

### 3.4 Invite your team

> **Important:** You need the **Admin** role to invite new users to a workspace.

1. Select **Members** in the left navigation panel.
2. Select **Invite people**.
3. Enter the email addresses of your teammates, separated by commas.
4. Select a role for each person: **Admin**, **Member**, or **Guest**.
5. Select **Send invitations**.

> **Note:** Invitation links expire after 72 hours. If your link has expired, ask your admin to resend the invitation.

---

## 4. Managing boards and lists

### 4.1 Create a board

1. Open your workspace and select **Create board**.
2. Enter a **Board title** (for example, *Q1 Launch*).
3. Select a starting layout:
   - **Default board:** Starts with three lists (*To Do*, *In Progress*, and *Done*).
   - **Blank board:** Starts with an empty board so you can build your own lists.
4. Select **Create**.

### 4.2 Add and move lists

1. Open a board and select **+ Add list** on the right side of the screen.
2. Type a list name (for example, *Review*) and press **Enter**.
3. To reorder lists, select a list header, drag it left or right, and drop it into its new position.

---

## 5. Working with task cards

### 5.1 Create a task card

1. At the bottom of a list, select **+ Add card**.
2. Type a clear task title (for example, *Draft homepage copy*) and press **Enter**.
3. Select the card to open the card details window.
4. In the **Description** box, add task instructions or notes, and select **Save**.

### 5.2 Assign members, labels, and due dates

Open any card and use the options on the right side to add tracking details:

- **Members:** Select **Members** and choose one or more teammates to assign the task.
- **Labels:** Select **Labels** to tag the card by priority or category (for example, *Urgent*, *Design*, or *Bug*).
- **Due date:** Select **Dates**, choose a completion date and time, and select **Save**.

> **Tip:** Overdue cards show a red date badge on the board so you can spot delays right away.

### 5.3 Add checklists and files

Use checklists to break a large task into smaller steps:

1. Open a card and select **Checklist**.
2. Enter a checklist title (for example, *Review steps*) and select **Add**.
3. Type each step and press **Enter**. As you check off items, a progress bar updates at the top of the card.
4. To upload a file, select **Attachment**, choose a file from your computer (maximum size: **25 MB**), and select **Open**.



### 5.4 Move and archive cards

**Move a card:**

1. Drag and drop a card directly into another list on the same board.
2. To move a card to a different board, open the card, select **Move**, choose the target **Board** and **List**, and select **Save**.

**Archive a card:**

1. Open the card you want to remove from active view.
2. Select **Archive** in the right-hand menu.
3. Archived cards are hidden from the board but remain searchable in your workspace.

> **Note:** Archiving a card preserves all comments, checklists, and files. Only a workspace **Admin** can permanently delete an archived card.

---

## 6. Finding and filtering tasks

### 6.1 Filter a board

Use filters to focus on specific tasks when a board has many cards:

1. Select **Filter** in the top-right corner of the board.
2. Select one or more filter options:
   - **Keyword:** Finds cards with matching words in the title.
   - **Member:** Shows cards assigned to selected team members.
   - **Due date:** Filters by *Overdue*, *Due tomorrow*, or *Due this week*.
   - **Label:** Shows cards with specific priority or category tags.
3. Select **Clear filters** to show all cards on the board again.

### 6.2 Use global search

1. Select the search bar at the top of the screen or press **Ctrl+K** (**Cmd+K** on Mac).
2. Type a card title, teammate name, or label.
3. Select a matching result to jump straight to that card or board.

---

## 7. Troubleshooting

### Cannot see a shared board

**Symptom:** A teammate shared a board link, but you see a *Permission denied* message.

**Steps:**

1. Confirm you are signed in with the work email address your teammate invited.
2. Ask a board **Admin** to open the board, select **Share**, and check that your account is listed as a **Member** or **Guest** on that board.

---

### File attachment upload fails

**Symptom:** Uploading a document or image displays a *File too large* error.

**Steps:**

1. Check that your file is **25 MB** or smaller.
2. Compress large files into a `.zip` folder before uploading, or store the file in Google Drive or OneDrive and select **Attachment** > **Attach a link** to paste the URL.

---

### Email notifications are not arriving

**Symptom:** You are not receiving email alerts when teammates assign cards or mention you.

**Steps:**

1. Select your profile avatar in the top-right corner and go to **Profile settings** > **Notifications**.
2. Confirm that **Email notifications** is turned on.
3. Change **Notification frequency** from *Daily digest* to *Instant*.
4. Check your email spam folder and add `notifications@taskflow.io` to your safe senders list.  


