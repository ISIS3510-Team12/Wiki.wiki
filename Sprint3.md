# Sprint 3 - App Implementation and Definition

## Useful Links

- Power BI Dashboard:
- Figma Prototype:

## Table of Contents

- [Business Questions](#business-questions)
- [Implemented Views](#implemented-views)
- [Implemented Features](#implemented-features)
- [Eventual Connectivity](#eventual-connectivity)
- [Local Storage](#local-storage)
- [Multi-threading and Concurrency](#multi-threading-and-concurrency)
- [Caching](#caching)
- [Ethics Video](#ethics-video)
- [Demos](#demos)
- [Releases](#releases)

---

## Business Questions

| # | Business Question | Type | Rationale | View | Done by |
|---|---|---|---|---|---|
| 1 | Which types of tasks are created most frequently by students? | 4 | Reveals the nature of the academic workload students manage on a regular basis, which is valuable for educational and productivity platforms interested in understanding student working habits. | Visualization only | Valeria |
| 2 | On average, how much time before deadline do students complete their tasks? | 4 | Helps universities and productivity platforms identify time management patterns, so they can improve workload planning, task allocation and deadline management for collaborative teams. | Visualization only | Manuela |
| 3 | What is the average screen-load time for each major screen? | 1 | Identifies the screens that undermine responsiveness, separating the application's own loading time from the time the backend takes to respond. | Visualization only | Victoria |
| 4 | How many times per week does a user open a task detail and closes it without updating its progress? | 2 | A high rate indicates that the progress update flow is ineffective, which suggests it should be simplified so that the group obtains a clearer view of the work completed. | Visualization only | Shaiel |
| 5 | How long it takes for users to complete a task after first opening? | 3 | Indicates whether the reminders are as effective as expected, or whether their wording and timing require adjustment to encourage users to finish sooner. | Visualization only | Diego |
| 6 | Which upcoming tasks does the user have due in the next week? | 2 | Enables the application to remind users before they fall behind, so that they meet their deadlines and complete their work as planned. | Implemented in view "All tasks" | Cristian |

---

## Implemented Views

| # | View | Description | Flutter name | Kotlin name |
|---|---|---|---|---|
| 1 | Initial Screen | Landing screen with the Juggle logo and a "Get started" button that leads to sign up. | Valeria | Diego |
| 2 | Sign In | Lets the user log in with email and password or with Google. | Valeria | Diego |
| 3 | Sign Up | Lets the user create an account with email and password or with Google. | Valeria | Diego |
| 4 | Home - Recent Activity | Home overview with today's counters and the "Recent activity" tab. | Valeria | Manuela |
| 5 | Home - Upcoming Tasks | Home overview with today's counters and the "Upcoming tasks" tab. | Valeria | Manuela |
| 6 | Home - Quick Actions Pop Up | Bottom sheet over Home with shortcuts to add a task or create a group. | Valeria | Manuela |
| 7 | Profile | Shows the user's name and access to Profile Information, Notifications and Settings. | Valeria | Shaiel |
| 8 | Profile Information | Shows the user's first name, last name and email. | Cristian | Shaiel |
| 9 | Notifications | Lists the notifications the user has received. | Cristian | Manuela |
| 10 | Settings | App preferences, including sound and vibration and the location reminders entry, and sign out. | Cristian | Shaiel |
| 11 | Location reminders | Lets the user pick a place on a map and a radius to be reminded of pending tasks when nearby. | Cristian | Shaiel |
| 12 | Tasks | Tasks of the current group: the user's pending tasks and the group's pending tasks, with search. | Cristian | Diego |
| 13 | All tasks | Lists every task with filters such as due soon. | Cristian | Diego |
| 14 | Group Drawer | Side drawer to switch between groups, open all tasks or create a group. | Cristian | Diego |
| 15 | Create Task | Form to create a task: group, project, type, deadline, assignees, priority and photo. | Cristian | Diego |
| 16 | Edit Task | Form to change the details of an existing task. | Cristian | Diego |
| 17 | View Task | Task detail with status, deadline, reminder, assigned members, related tasks and actions. | Cristian | Diego |
| 18 | Groups | Searchable list of the user's groups with a button to create a new one. | Victoria | Manuela |
| 19 | Group detail | Shows a group's members and related projects, with access to edit the group and create a project. | Victoria | Shaiel |
| 20 | New Group | Form to create a group with a name, a description and its members. | Victoria | Manuela |
| 21 | Edit Group | Form to change a group's name, description and members. | Victoria | Shaiel |
| 22 | Project Detail | Shows a project's progress, deadline, current pace and its tasks filtered by status. | Victoria | Manuela |
| 23 | Project Detail - Pace Warning | Project detail with a warning when the current pace will not finish all tasks before the deadline. | Victoria | Manuela |
| 24 | Create Project | Form to create a project with a name, a description and a deadline. | Victoria | Manuela |
| 25 | Calendar | Weekly calendar with the user's schedule for the selected day. | Victoria | Shaiel |

---

## Implemented Features

| Feature | View | Description | Feature Type | Responsible in Flutter | Responsible in Kotlin |
|---|---|---|---|---|---|
| Take evidence of a task | Task creation and Task Detail | Allows the user to use the camera to take a photo of an evidence in the completition of a task if needed. | Sensor-Based Functionality | Cristian | Diego |
| Due soon tasks | All view tasks | Allows the user to answer the question of "Which upcoming tasks does the user have due in the next week?" | Type 2 Business Question Functionality | Cristian | Diego |
| Notification of pending tasks based on saved location | Notifications drawer | Based on a saved location by the user, the app notifies them of their pending tasks for the day | Context-Aware Functionality | Cristian | Shaiel |
| Prediction of risk in task completition based on pace | Project detail | Based on the pace the group has had in completing tasks, the app estimates if the current rate is not enough to mark all tasks as completed taking into account the deadline. | Smart Feature | Victoria | Manuela |
| User Authentication | Signup and Signin | Allows the user to register and login using Firebase email/password authentication and the OAuth2 Google provider. | User Authentication | Valeria | Diego |
| Connection to Map API | Preferred Location selection | Allows the user to search for and select a preferred location using a map API, which can then be used to provide location based task notifications. | External Services | Valeria | Shaiel |

---

## Eventual Connectivity

### Scenarios

### Strategy and Justification

---

## Local Storage

### Strategy

### Justification

---

## Multi-threading and Concurrency

### Kotlin

### Flutter

### Where it made sense and why

---

## Caching

### Strategy

### Justification

---

## Ethics Video

---

## Demos

### Kotlin

### Flutter

---

## Releases

### Kotlin

### Flutter
