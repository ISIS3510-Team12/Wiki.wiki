# MS7 - Extended Value Proposition and UI/UX Prototype

## Useful Links:

- UI/UX Figma: https://www.figma.com/design/6Mcb1OWzjhx3vTDsBddTSn/Android-App?node-id=0-1&t=jUXJJM9xloqksRL6-1
- Kanban Board: https://github.com/orgs/ISIS3510-Team12/projects/4/views/1

## Table of Contents

- [Extended Value Proposition](#extended-value-proposition)
  - [Smart Features](#smart-features)
  - [CAS Features](#cas-features)
- [UI/UX Design](#uiux-design)
- [UI/UX Prototype](#uiux-prototype)
- [Figma Prototype](#figma-prototype)

---

## Extended Value Proposition

**Done by: Everyone**

Our value proposition is to give students their time back by taking the burden of group-project coordination off their shoulders. Our app provides an automatic, self-organizing tool that simplifies the management of tasks, deadlines, responsibilities, and progress. By automating part of the coordination process, it reduces the stress and time students spend distributing tasks, organizing activities, and having long or potentially unproductive conversations. This allows students to spend less time coordinating and more time actually working, while maintaining a healthier balance between their academic responsibilities and personal lives. Ultimately, the app promotes more efficient and collaborative teamwork.

Our solution differs from existing alternatives through its specific focus on accessible group-work coordination for students. While tools such as Notion, Trello, and Spond provide useful features for organization and collaboration, they are designed around broader or different use cases. Notion is a powerful productivity and collaboration platform that includes note-taking, task management, and collaborative workspaces, but it is not primarily focused on automatically coordinating academic group projects. Trello allows users to organize personal and group tasks through visual boards, but its general focus on team and workflow management does not specifically address the coordination needs of students. Spond allows users to coordinate activities, create events, communicate with members, and set reminders, but it is primarily designed for clubs and sports teams and does not provide the task-management functionality specifically needed for academic group projects.

Therefore, our solution differentiates itself by combining task management, deadline organization, responsibility distribution, progress tracking, and automatic coordination in a tool specifically designed around students' group-project needs. Rather than simply providing another place to store tasks, our app actively helps students organize their collaborative work, reducing the coordination effort required from the group.

### Smart Features

**Done by: Everyone**

The smart features extend this value by learning from previous activity to support decisions students would otherwise make by guessing. Duration estimates become more realistic because they are based on how long similar tasks actually took in the past which builds trust in plans and reduces replanning. Prioritization becomes consistent because pending work is ordered with the same criteria every time which lowers stress when deadlines pile up and makes it clear what to do next. Risk warnings and work period suggestions appear early because remaining workload is compared with available time and past completion patterns which helps groups act before delay becomes urgent and avoids last minute overload.

---

### CAS Features

**Done by: Everyone**

The context aware features extend this value by reacting to the immediate situation without requiring history. Reminders and urgency highlights appear at the right moment based on deadline proximity so long term tasks are not forgotten and attention goes where it is most needed. Blocked tasks show their dependencies and attached resources stay with the task itself so files and responsibilities are not lost across chats. The board remains usable with or without connection and falls back to visible in app alerts when system notifications are unavailable so coordination continues even when context changes.

---

## UI/UX Design

The main UI/UX decisions of the application were previously defined in MS6:

- [Color Palette](https://github.com/ISIS3510-Team12/Wiki/wiki/MS6#color-palette)
- [Typography](https://github.com/ISIS3510-Team12/Wiki/wiki/MS6#typography)
- [Icons](https://github.com/ISIS3510-Team12/Wiki/wiki/MS6#icons)
- [Images & Illustrations](https://github.com/ISIS3510-Team12/Wiki/wiki/MS6#images--illustrations)
- [UI Prototype](https://github.com/ISIS3510-Team12/Wiki/wiki/MS6#ui-prototype)
- [Navigational Patterns](https://github.com/ISIS3510-Team12/Wiki/wiki/MS6#navigational-patterns)

These aspects are applied to the prototype presented below.

---

## UI/UX Prototype

The UI/UX concepts and design decisions defined in MS6 are applied to the prototype and demonstrated through the following views.

> Required views: **2 × X**, where X is the number of members of the group.

For a group of 6 members:

> **12 views are required.**

---

### Auth View (Landing, Sign In and Sign Up)

**Done by: Valeria**

<table align="center">
  <tr>
    <td align="center">
      <img
        src="https://github.com/user-attachments/assets/4783ee6c-3524-45b2-8bfc-c5a88e22efa1"
        width="220"
        alt="Landing View"
      />
      <br>
      <strong>Landing</strong>
    </td>
    <td align="center">
      <img
        src="https://github.com/user-attachments/assets/ea74af0f-81a1-4b94-b4d0-9c40481f9ec8"
        width="220"
        alt="Sign Up View"
      />
      <br>
      <strong>Sign Up</strong>
    </td>
    <td align="center">
      <img
        src="https://github.com/user-attachments/assets/138f0e6a-de97-4958-852f-48c4af6a8ea0"
        width="220"
        alt="Sign In View"
      />
      <br>
      <strong>Sign In</strong>
    </td>
  </tr>
</table>

The following views are part of the application's authentication flow. The flow begins with the landing view, where users can click Get Started to navigate to the sign-up screen. From the sign-up screen, users who already have an account can navigate to the sign-in screen to access the application.

---

### View 2 - [View Name]

**Done by:**

[Insert mockup]

[Brief description of the view.]


---

### View 3 - Profile Main View

**Done by: Cristian**

<img width="1080" height="2424" alt="profile_main_view" src="https://github.com/user-attachments/assets/67e1ab65-cd0c-4279-b151-bd9532f1618b" />

This Profile view acts as your account's home base. It shows who you are at a glance and branches out into everything you might need to manage your personal details, recent activity, and app preferences.


---

### View 4 - Notifications view

**Done by: Cristian**

<img width="1080" height="2424" alt="notifications_view" src="https://github.com/user-attachments/assets/40021edb-af87-4d21-827b-743ca907de75" />

Notifications exist so nothing that happens in your groups slips past you. Each entry tells you exactly who did what and when, letting you spot urgent updates quickly and clear out the ones you've already handled.

---

### View 5 - Task Overview

**Done by: Diego**

<img width="305" height="684" alt="image" src="https://github.com/user-attachments/assets/c865c5b5-804b-41c7-9ff3-a89fc589feb7" />

The idea of this Task overview is to have an idea of all the pending tasks for you and your specified group, that way you have a control of each separate group and know at a glance who might need help and which tasks for your group are urgent.


---

### View 6 - All Tasks

**Done by: Diego**

<img width="305" height="683" alt="image" src="https://github.com/user-attachments/assets/7be79ea3-ebdd-414e-9af8-8c9a8fb730fb" />

The idea of the All Tasks view is to provide a complete overview of every task across the user's groups in one place. This allows users to quickly search, review, and keep track of their responsibilities without having to switch between different group views. Tasks can be distinguished by their status, responsible member, and deadline, making it easier to identify what needs to be completed and prioritize upcoming work.



---

### View 7 - Calendar

**Done by: Shaiel**

<img width="278" height="592" alt="image" src="https://github.com/user-attachments/assets/79da2b2a-a113-4880-83df-50166bde1950" />

This view shows the user's schedule on a scrollable day strip (draggable, with prev/next day arrows) grouped by month, making a scrollable calendar. Tapping any day filters the "Your schedule" list below to show only the tasks due that day, each card showing the task title, an optional priority tag, the assigned member, and its due label.

---

### View 8 - All Groups

**Done by: Manuela**

<img width="278" height="592" alt="WhatsApp Image 2026-09-18 at 8 50 25 PM" src="https://github.com/user-attachments/assets/d58c44a1-835d-4fbb-9646-04960abe967a" />

This view provides a complete overview of all the groups the user belongs to. It is the means in which the user can easily access and keep track of all the groups and in which the user is able to search and select the group to navigate to the group detail where they will find the tasks, projects and users related to it. It is also the view where the user will found an action button to create new groups (navigate to "Create Group").

---

### View 9 - Group Detail

**Done by: Shaiel**

<img width="277" height="593" alt="image" src="https://github.com/user-attachments/assets/627c7e33-1e58-46b1-ac15-a16caa01d0ff" />

This view shows a group's name and description, a scrollable row of member avatars, and the group's related projects/tasks as a list of cards (with due labels and an importance indicator where applicable). Includes a "Create project" action to add new work to the group.


---

### View 10 - Create Group

**Done by: Manuela**

<img width="278" height="592" alt="WhatsApp Image 2026-09-18 at 8 50 37 PM" src="https://github.com/user-attachments/assets/14624ca1-178f-4055-ab96-2b6aae6cfca6" />

This view is where the user can create a group. It lets the user choose a group name, provide a description and select the members that will be part of the group. When the user is done creating the group, they will be able to visualize it in the "All Groups" view.

---

### View 11 - Create Project

**Done by:** Victoria 

<img width="278" height="592" alt="image" src="https://github.com/user-attachments/assets/3d6ac683-98d4-4824-b34f-cc9223a968db" />


The Create Project view allows users to create a new project by providing its essential information, including the project name, description, and deadline. This view provides a simple way to define and organize a new project within a group.

---

### View 12 - Project Detail

**Done by:** Victoria

<img width="277" height="593" alt="Captura de pantalla 2026-09-18 205754" src="https://github.com/user-attachments/assets/fc7d623a-dc6f-4bb2-8a48-cfccd3cc3ec1" />

The Project Detail view provides an overview of a specific project, allowing users to review its main information and track its progress. It brings together the project's details and related tasks in one place, helping users keep track of what needs to be completed.

---