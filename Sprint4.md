# Sprint 4 - App Implementation and Definition

## Useful Links

- Data Studio Dashboard: <https://datastudio.google.com/reporting/7e033688-f737-4798-a6f4-c6a687a7eb3b/page/ZSUCG>
- Figma Prototype: <https://www.figma.com/design/6Mcb1OWzjhx3vTDsBddTSn/Android-App?node-id=0-1&t=3GBpzQp8RaCzSe36-1>

## Table of Contents

- [Value Proposition](#value-proposition)
- [Business Questions](#business-questions)
- [Implemented Views](#implemented-views)
- [Implemented Features](#implemented-features)
- [Eventual Connectivity](#eventual-connectivity)
- [Local Storage](#local-storage)
- [Multi-threading and Concurrency](#multi-threading-and-concurrency)
- [Caching](#caching)
- [Micro-optimization Strategies](#micro-optimization-strategies)
- [Ethics Video](#ethics-video)
- [Releases](#releases)

---

## Value Proposition

Juggle delivers its initial value proposition to a significant extent by providing university students with a centralized platform to coordinate tasks, responsibilities, projects, and deadlines. The original goal was to give students their time back by reducing the effort spent organizing group work and searching for information across different platforms. The final implementation addresses this problem through a set of practical features that make collaboration and task management more organized and accessible.

### 1. Implemented features and value delivered

The core functionality of Juggle focuses on centralizing the coordination of academic work. Students can create groups and projects, assign tasks to group members, set deadlines and priorities, update task progress, and consult their upcoming activities. The Home screen provides an overview of recent activity and upcoming tasks, while the Tasks, All Tasks, Calendar, and Project Detail screens help users understand their responsibilities and monitor progress.

Several additional features strengthen this value proposition:

- *Next task recommendation:* The Home screen recommends a pending task based on factors such as overdue status, upcoming deadlines, priority, and whether the task needs help. It also explains why the task is being recommended, helping students decide what to work on next.
- *Project completion risk prediction:* The Project Detail screen evaluates the group's current pace and estimates whether the remaining tasks can be completed before the project deadline. A warning is displayed when the current pace is insufficient.
- *Context-aware notifications:* Users can configure a preferred location and notification time to receive reminders about pending tasks. This helps them keep track of their responsibilities without constantly checking the application.
- *Task evidence:* Users can take photographs as evidence of task completion, providing additional context about the work performed.
- *Simplified forms:* The shake-to-reset functionality allows users to clear forms through a device gesture, with a confirmation step to prevent accidental data loss.

Together, these features reduce the need to coordinate everything through long conversations and multiple platforms. They also help students maintain visibility over individual responsibilities and group progress.

### 2. Business questions and collected data

The business questions were designed to understand how students use Juggle and identify opportunities to improve task management and the overall user experience.

Of the thirteen proposed business questions, the question about upcoming tasks due within the next week is directly implemented in the All Tasks view. It provides actionable information to users by helping them identify approaching deadlines.

Other questions focus on measuring application usage and user behavior. For example, the project includes questions about screen-load times, abandoned features, repeated visits to task details, task progress updates, and the time users spend interacting with specific features. Some of these have instrumentation implemented in the Create, Edit, and View screens, while others are intended to be answered through visualizations.

The application collects information generated through its normal use, including task deadlines, assignments, priorities, progress updates, project activity, screen loads, and interactions with different features. It also uses user preferences such as saved locations and notification times to support context-aware functionality.

This data supports two main objectives: providing useful information to students and understanding how the application is being used. However, most of the proposed business questions are currently intended for visualization and analysis rather than being fully integrated into automated recommendations. Therefore, the collected data provides a foundation for future improvements, but it does not mean that every proposed analytical capability has already been delivered.

### 3. Revenue model

The proposed revenue model is Freemium, combining a free tier supported by advertisements with a paid subscription tier offering unlimited access and potential premium features.

This model is consistent with Juggle's value proposition because students can access the essential coordination tools without an initial payment, reducing the barrier to adoption. A paid tier could later provide additional capabilities for users who need more advanced functionality.

Nevertheless, the revenue model remains a business proposal rather than a fully validated source of revenue in the final implementation. The current application demonstrates the core product experience, but the advertising and subscription mechanisms have not been established as implemented monetization features. Consequently, the model represents a possible path toward sustaining and expanding the application rather than revenue already generated.

### 4. Initial proposal compared with the final implementation

The initial proposal described a smart, self-organizing platform that would learn from users' previous activity and group performance. It envisioned estimating task completion times, identifying individual work patterns, automatically prioritizing activities, and organizing workloads according to students' available time.

The final implementation preserves the central idea of reducing coordination effort, but delivers it through a more focused and feasible set of functionalities.

The most important difference is the level of intelligence offered by the application. Instead of a system that continuously learns individual behavior through advanced predictive models, the implemented version uses specific prioritization rules and project-progress calculations. The next task recommendation is based on defined criteria, while the project risk warning uses the group's current completion pace and the remaining deadline. These features provide practical assistance, although they do not implement the full personalized learning system originally envisioned.

Similarly, the initial proposal emphasized automatically organizing workloads and estimating how long tasks would take. These capabilities were not fully implemented. The final application instead prioritizes centralized task management, progress visibility, reminders, and basic decision support.

### Conclusion

Overall, Juggle delivers its core value proposition: helping students spend less time coordinating group work and more time completing their academic responsibilities. The implemented features address the original problem by bringing tasks, deadlines, assignments, projects, and progress information into one application. The recommendation, project-risk, and context-aware notification features go beyond simple task storage by helping students make decisions and remember their responsibilities.

Although the final implementation is more limited than the original vision of a fully self-organizing and personalized platform, it provides a functional foundation that addresses the problem identified during the initial interviews. The collected data and proposed business questions also create opportunities to evaluate user behavior and guide future improvements. Therefore, the value proposition has been delivered in its essential form, while more advanced personalization, analytics-driven automation, and monetization remain opportunities for future development.

---

## Business Questions

| # | Business Question | Type | Rationale | View | Done by | Image |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | On average, how much time before deadline do students complete their tasks? | 4 | Helps universities and productivity platforms identify time management patterns, so they can improve workload planning, task allocation and deadline management for collaborative teams. | Visualization only | Manuela | ![Image](https://github.com/user-attachments/assets/c65bb49d-9c9d-49ad-aaa6-5cb6e296fd96) |
| 2 | What is the average screen-load time for each major screen? | 1 | Identifies the screens that undermine responsiveness, separating the application's own loading time from the time the backend takes to respond. | Visualization only | Victoria | ![Image](https://github.com/user-attachments/assets/d6783893-50c5-49f2-bbe3-ce70ad65fdb5) |
| 3 | How many times per week does a user open a task detail and closes it without updating its progress? | 2 | A high rate indicates that the progress update flow is ineffective, which suggests it should be simplified so that the group obtains a clearer view of the work completed. | Visualization only | Shaiel | ![Image](https://github.com/user-attachments/assets/0e22180b-797a-4c2d-8897-0b388e253c8e) |
| 4 | How long it takes for users to complete a task after first opening? | 3 | Indicates whether the reminders are as effective as expected, or whether their wording and timing require adjustment to encourage users to finish sooner. | Visualization only | Diego | ![Image](https://github.com/user-attachments/assets/39ca25a1-0730-486f-8bed-cab175c0dce7) |
| 5 | Which upcoming tasks does the user have due in the next week? | 2 | Enables the application to remind users before they fall behind, so that they meet their deadlines and complete their work as planned. | Implemented in view "All tasks" | Cristian | ![Image](https://github.com/user-attachments/assets/5f060c35-c697-432c-8e22-bc942bb28dc5) |
| 6 | How many days have passed since the user recorded their progress on their tasks on the app? | 2 | Shows how often users record the progress of their tasks, and whether a reminder is needed to encourage them to keep tracking it. | Visualization only | Shaiel | ![Image](https://github.com/user-attachments/assets/45722c7c-85ee-44cf-a2f2-ecda483209cc) |
| 7 | Which task-management features are most frequently used in projects with a high number of completed tasks? | * | Helps identify which tools best support task management and collaboration in the most active projects. Aggregated insights can also help universities and edtech companies understand which digital tools are associated with more active project management. | Visualization only | Cristian | ![Image](https://github.com/user-attachments/assets/b5e97f9c-e824-4fbd-959d-492a0067795c) |
| 8 | How many loads take longer than three seconds per screen? | 1 | Complements the average screen-load question by counting the slow loads that exceed the three second threshold, which shows how often users actually wait instead of how long a screen takes on average. | Visualization only | Diego | ![Image](https://github.com/user-attachments/assets/d1c81ca7-3a45-4d06-b5cf-8909cad1b2b5) |
| 9 | How often does a user reopen the same task 3 or more times in a day without completing it? | 2 | A high rate shows that the task detail is not giving the user what they need to make progress, so the flow should be reviewed to help them close the task instead of returning to it. | Visualization only | Diego | ![Image](https://github.com/user-attachments/assets/35ccd718-117b-4db2-9246-f80214bc0b3f) |
| 10 | How long do users spend in a specific feature before abandoning it? | 3 | Shows where users lose interest or get stuck, so the features with the shortest sessions can be reviewed and improved to keep users engaged. | Implemented in Create, Edit, View views | Valeria | ![Image](https://github.com/user-attachments/assets/64b6fc09-f8d8-4b35-a2cc-9fa7eb6c4c1d) |
| 11 | Which features are opened frequently but rarely used afterward? | 3 | Identifies the features that attract attention but do not deliver value, which helps decide where to simplify the flow or remove it. | Implemented in Create, Edit, View views | Valeria | ![Image](https://github.com/user-attachments/assets/93913610-c9df-47ae-a27b-013d03fc9aea) |
| 12 | Which features have an average session time under 5 seconds? | 3 | Points to the features that users leave almost immediately, which suggests that their entry point or purpose is not clear enough. | Visualization only | Victoria | ![Image](https://github.com/user-attachments/assets/4ac2979f-ac2e-451d-b87d-27c2ed4a9f90) |
| 13 | What are the time periods with the highest concentration of task updates on the platform? | * | Reveals when users are most active, which helps schedule notifications, reminders and maintenance outside the hours with the highest load. | Visualization only | Manuela | ![Image](https://github.com/user-attachments/assets/f4c64ce9-f796-4891-8f7e-bebfbeabbdd2) |
| 14 | Which types of tasks are created most frequently by students? | 4 | Reveals the types of tasks students usually creates on the app | Visualization only | Valeria | ![Image](https://github.com/user-attachments/assets/c227c14a-a3e4-4d48-af8f-27e5e1a533d6) |

---

## Implemented Views

| # | View | Description | Flutter name | Kotlin name | Implemented in |
| --- | --- | --- | --- | --- | --- |
| 1 | Initial Screen | Landing screen with the Juggle logo and a "Get started" button that leads to sign up. | Valeria | Diego | Sprint 2 |
| 2 | Sign In | Lets the user log in with email and password or with Google. | Valeria | Diego | Sprint 2 |
| 3 | Sign Up | Lets the user create an account with email and password or with Google. | Valeria | Diego | Sprint 2 |
| 4 | Home - Recent Activity | Home overview with today's counters and the "Recent activity" tab. | Valeria | Manuela | Sprint 2 |
| 5 | Home - Upcoming Tasks | Home overview with today's counters and the "Upcoming tasks" tab. | Valeria | Manuela | Sprint 2 |
| 6 | Home - Quick Actions Pop Up | Bottom sheet over Home with shortcuts to add a task or create a group. | Valeria | Manuela | Sprint 2 |
| 7 | Profile | Shows the user's name and access to Profile Information, Notifications and Settings. | Valeria | Shaiel | Sprint 2 |
| 8 | Profile Information | Shows the user's first name, last name and email. | Cristian | Shaiel | Sprint 2 |
| 9 | Notifications | Lists the notifications the user has received. | Cristian | Manuela | Sprint 2 |
| 10 | Settings | App preferences, including sound and vibration and the location reminders entry, and sign out. | Cristian | Shaiel | Sprint 2 |
| 11 | Location reminders | Lets the user pick a place on a map and a radius to be reminded of pending tasks when nearby. | Cristian | Shaiel | Sprint 2 |
| 12 | Tasks | Tasks of the current group: the user's pending tasks and the group's pending tasks, with search. | Cristian | Diego | Sprint 2 |
| 13 | All tasks | Lists every task with filters such as due soon. | Cristian | Diego | Sprint 2 |
| 14 | Group Drawer | Side drawer to switch between groups, open all tasks or create a group. | Cristian | Diego | Sprint 2 |
| 15 | Create Task | Form to create a task: group, project, type, deadline, assignees, priority and photo. | Cristian | Diego | Sprint 2 |
| 16 | Edit Task | Form to change the details of an existing task. | Cristian | Diego | Sprint 2 |
| 17 | View Task | Task detail with status, deadline, reminder, assigned members, related tasks and actions. | Cristian | Diego | Sprint 2 |
| 18 | Groups | Searchable list of the user's groups with a button to create a new one. | Victoria | Manuela | Sprint 2 |
| 19 | Group detail | Shows a group's members and related projects, with access to edit the group and create a project. | Victoria | Shaiel | Sprint 2 |
| 20 | New Group | Form to create a group with a name, a description and its members. | Victoria | Manuela | Sprint 2 |
| 21 | Edit Group | Form to change a group's name, description and members. | Victoria | Shaiel | Sprint 2 |
| 22 | Project Detail | Shows a project's progress, deadline, current pace and its tasks filtered by status. | Victoria | Manuela | Sprint 2 |
| 23 | Project Detail - Pace Warning | Project detail with a warning when the current pace will not finish all tasks before the deadline. | Victoria | Manuela | Sprint 2 |
| 24 | Create Project | Form to create a project with a name, a description and a deadline. | Victoria | Manuela | Sprint 2 |
| 25 | Calendar | Weekly calendar with the user's schedule for the selected day. | Victoria | Shaiel | Sprint 2 |
| 26 | Monthly Calendar | Month grid with the tasks of each day, arrows to change month and a "Today" button. Tapping a day opens a bottom sheet with its tasks and their due time. | Cristian | Diego | Sprint 4 |
| 27 | Project Photos | Photo gallery of a project, opened from the project detail. Photos can be added from the phone, viewed full screen, saved to the device and deleted. | Cristian | Diego | Sprint 4 |
| 28 | Pomodoro Timer | Pomodoro timer tool for focus and task time management. | Valeria | Manuela | Sprint 4 |
| 29 | Edit Project | Form to change a project's name, description and/or deadline. | Victoria | Manuela | Sprint 4 |
| 30 | Decision Wheel | Interactive wheel to randomly select an option from a customizable list. | Victoria | Shaiel | Sprint 4 |
| 31 | Kanban Board | Interactive Kanban Board view on Tasks besides list view | Valeria | Shaiel | Sprint 4 |

### Kotlin

#### Monthly Calendar

<p>
<img width="30%" alt="calendar-month" src="images/sprint4/views/calendar-month.png" />
<img width="30%" alt="calendar-day-sheet" src="images/sprint4/views/calendar-day-sheet.png" />
</p>

#### Project Photos

<p>
<img width="30%" alt="project-detail-photos" src="images/sprint4/views/project-detail-photos.png" />
<img width="30%" alt="gallery" src="images/sprint4/views/gallery.png" />
<img width="30%" alt="add-photo" src="images/sprint4/views/add-photo.png" />
<img width="30%" alt="photo-viewer" src="images/sprint4/views/photo-viewer.png" />
</p>

#### Edit Project

<img width="392" height="708" alt="image" src="https://github.com/user-attachments/assets/59388c0d-3d1f-48d2-846d-b02c271410ae" />

#### Pomodoro Timer

<img width="348" height="697" alt="image" src="https://github.com/user-attachments/assets/100d7be2-bb0d-4370-91d3-cbb2050d8021" />

#### Tools

<img width="30%" alt="tools" src="https://github.com/user-attachments/assets/0ef0eea4-bd87-4579-b4c3-2f72c3611a05" />

#### Kanban Board

<p>
<img width="30%" alt="kanban-board" src="https://github.com/user-attachments/assets/aa3b7864-3759-43bd-a015-fbad5f9c5552" />
<img width="30%" alt="kanban-in-progress" src="https://github.com/user-attachments/assets/dcb5ed5b-b1b5-4756-a760-7673aa29f915" />
<img width="30%" alt="kanban-move-to" src="https://github.com/user-attachments/assets/43ab7744-b8c4-40fb-9719-8e5514e60390" />
<img width="30%" alt="kanban-dragging" src="https://github.com/user-attachments/assets/7dbdbcc3-1bd7-45c6-8f5a-862a27218ffb" />
</p>

#### Decision Wheel

<p>
<img width="30%" alt="wheel-list" src="https://github.com/user-attachments/assets/f97179e5-d36f-4724-a52a-22589d88967f" />
<img width="30%" alt="wheel-new" src="https://github.com/user-attachments/assets/ca7dea14-a30d-48cc-9706-3f9959967df9" />
<img width="30%" alt="wheel-spin" src="https://github.com/user-attachments/assets/96bbb784-98c0-4f90-8399-fa1ea3b5c244" />
<img width="30%" alt="wheel-result" src="https://github.com/user-attachments/assets/be23bbc3-e132-4b07-ad9f-e2fb4ae14347" />
</p>

### Flutter

#### Monthly Calendar

<p>
<img width="30%" alt="calendar-month-flutter" src="https://github.com/user-attachments/assets/758af521-3f7b-4c71-aea3-e1f5d0f93b3e" />
<img width="30%" alt="calendar-day-sheet-flutter" src="https://github.com/user-attachments/assets/1c07f7e3-8721-4d3f-8f8d-cbe638f35b68" />
</p>

#### Project Photos

<p>
<img width="30%" alt="project-detail-photos-flutter" src="https://github.com/user-attachments/assets/61b25e1e-5383-4018-b8e3-37f73bcef645" />
<img width="30%" alt="gallery-flutter" src="https://github.com/user-attachments/assets/7137a4ea-9f80-4723-8b16-9d75d186fb3b" />
<img width="30%" alt="add-photo-flutter" src="https://github.com/user-attachments/assets/befbc8cb-8a2c-49e9-8471-e3d014b9241b" />
<img width="30%" alt="photo-viewer-flutter" src="https://github.com/user-attachments/assets/8a36d7f6-aa99-4307-8fa0-e582cb5cbf69" />
</p>

#### Pomodoro Timer

<p>
<img width="30%" alt="pomodoro-focus-flutter" src="https://github.com/user-attachments/assets/ac1ec2cb-3ca7-4518-9b88-fb4fd8675c76" />
<img width="30%" alt="pomodoro-running-flutter" src="https://github.com/user-attachments/assets/d4c1c232-92f8-44e8-bc82-0587e62af522" />
<img width="30%" alt="pomodoro-break-flutter" src="https://github.com/user-attachments/assets/2cf0ea5b-1a24-42ff-a1a4-86646f84ec94" />
</p>

#### Kanban Board

<p>
<img width="30%" alt="kanban-board-flutter" src="https://github.com/user-attachments/assets/4c2889b7-c0d8-4d14-9979-2d57db8e78a2" />
<img width="30%" alt="kanban-in-progress-flutter" src="https://github.com/user-attachments/assets/aacc3f3f-2bad-411b-8ce2-072d5a622a31" />
<img width="30%" alt="kanban-move-to-flutter" src="https://github.com/user-attachments/assets/9061f907-1861-4508-821b-0d7a41d366f7" />
</p>

#### Decision Wheel

<p>
<img width="30%" alt="wheel-list-flutter" src="https://github.com/user-attachments/assets/b9cdcd22-10d4-445f-88e9-6a5c073c04af" />
<img width="30%" alt="wheel-new-flutter" src="https://github.com/user-attachments/assets/5e18c97a-b50c-4276-bad8-e853c84c8654" />
<img width="30%" alt="wheel-spin-flutter" src="https://github.com/user-attachments/assets/9eaba25b-8497-4178-a76b-c6703a4ac8fe" />
<img width="30%" alt="wheel-result-flutter" src="https://github.com/user-attachments/assets/1f2bf744-78ac-4840-b7ed-68bb04d2b632" />
</p>

---

## Implemented Features

| Feature | View | Description | Responsible in Flutter | Responsible in Kotlin |
| --- | --- | --- | --- | --- |
| Monthly calendar | Monthly Calendar | Shows the user's tasks across a whole month and lists the tasks of the selected day. | Cristian | Diego |
| Project photo gallery | Project Photos | Lets the members of a group keep the photos of a project in one place, save them to their phone and delete the ones they uploaded. | Cristian | Diego |
| Edit Project Form | Edit Project | Lets the user change a project's name, description and/or deadline. | Victoria | Manuela |
| Pomodoro timer tool | Pomodoro Timer | Offers the user an integrated pomodoro timer tool for focus and task time management. | Valeria | Manuela |
| Kanban Board | Kanban Board | Interactive Kanban Board view on Tasks besides list view | Valeria | Shaiel |
| Decision Wheel | Decision Wheel | Allows users to randomly select an option from a list of choices, helping them make decisions. | Victoria | Shaiel |

---

## Eventual Connectivity

### Calendar

#### Month view offline

- **Eventual connectivity scenario:** The user opens the month view or moves to another month with no connection.
- **Anti-patterns avoided:** Lost Content (lost text), Non-informative Message (inconsistent message).
- **How the system responds:** It shows the tasks that are saved on the phone and says that some may be missing, so an empty day is not read as a day without tasks.
- **Strategies used:**
  - Flutter: CalendarViewModel follows a cache then network strategy. It reads the saved tasks from Drift and paints the month at once, then asks the server again in the background. Without connection it keeps the saved tasks and shows "Offline. Showing your saved schedule.". If the background request fails, the month stays on screen with a "Try again" option.
  - Kotlin: CalendarViewModel reads through NetworkFirstCache, which returns the Room rows as a Stale result. Only Fresh results go into the month LruCache, so an incomplete month is requested again later, and RefreshOnReconnect reloads the visible month.
- **Justification:** Room only holds the tasks that were loaded before, so the app cannot know whether a month is complete. Saying so is simpler and more honest than tracking which months were fetched.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="calendar-month-offline" src="https://github.com/user-attachments/assets/1300bcb6-afe5-4db3-9e11-cfba1d6a024a" />

  - Flutter:

    <img width="30%" alt="calendar-month-offline-flutter" src="https://github.com/user-attachments/assets/ef5a2d63-92ef-4f17-8cc5-fa1e48eca30e" />

### Project photo gallery

#### Gallery offline

- **Eventual connectivity scenario:** The user opens the gallery of a project with no connection.
- **Anti-patterns avoided:** Lost Content (blank image), Non-existent Result Notification.
- **How the system responds:** It switches to the Saved tab, explains in the All tab that only saved photos can be viewed, and disables "Add photo".
- **Strategies used:**
  - Flutter: The gallery stays on the All tab and reads the photo list saved in Drift with the message "Showing saved information. It may be outdated.". Thumbnails already seen come from the image cache and the others say "Not available offline". The Saved tab reads the album stored on the device, so it works completely without connection.
  - Kotlin: ProjectGalleryScreen observes the shared ConnectivityObserver. The Saved tab is read from MediaStore, so it needs no network, and the add button is greyed with the OfflineActionNotice used in the rest of the app.
- **Justification:** Photos are not kept on disk by the app, so showing the ones the user saved is the only content that is certain to be there. Nothing is queued, so no upload happens unexpectedly after reconnecting.
- **Evidence screenshots:**
  - Kotlin:

    <p>
    <img width="30%" alt="gallery-offline-saved" src="images/sprint4/ec/gallery-offline-saved.png" />
    <img width="30%" alt="gallery-offline-all" src="images/sprint4/ec/gallery-offline-all.png" />
    </p>

  - Flutter:

    <p>
    <img width="30%" alt="gallery-offline-all-flutter" src="https://github.com/user-attachments/assets/e5464af1-7d11-431c-a005-66d74109e4f2" />
    <img width="30%" alt="gallery-offline-saved-flutter" src="https://github.com/user-attachments/assets/aaf2ef42-7097-46e5-a723-c0af66057d8b" />
    </p>

#### Connection lost with a photo open

- **Eventual connectivity scenario:** The connection drops while the user is looking at a photo.
- **Anti-patterns avoided:** Non-existent Result Notification, Lost Functionality.
- **How the system responds:** The photo stays on screen, "Save to device" and "Delete" are disabled and a message says why.
- **Strategies used:**
  - Flutter: The photo stays on screen. Trying to delete it shows "Reconnect to delete this photo." and nothing is sent to the server. A photo that was never downloaded in full size says "Reconnect to see this photo in full size.".
  - Kotlin: PhotoViewer receives the connection state and disables both actions and the confirmation button of the delete dialog. A photo that was being uploaded shows "No connection" and can be retried once the phone is back online, with the same upload id so it is not stored twice.
- **Justification:** Both actions need the server, so letting the user tap them would only end in an error.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="viewer-offline" src="images/sprint4/ec/viewer-offline.png" />

  - Flutter:

    <p>
    <img width="30%" alt="viewer-offline-flutter" src="https://github.com/user-attachments/assets/2d027a9b-afe6-41d4-a831-2de08f59a09a" />
    <img width="30%" alt="viewer-offline-delete-flutter" src="https://github.com/user-attachments/assets/76d3d5ac-210c-4d10-ab0d-97c5a6f31122" />
    </p>

#### Connection recovered

- **Eventual connectivity scenario:** The phone gets the connection back while the gallery is open.
- **Anti-patterns avoided:** Unavailable Functionality after Connection Recovery.
- **How the system responds:** It reloads the photos and enables the actions again without the user doing anything.
- **Strategies used:**
  - Flutter: GalleryViewModel watches the connectivity provider, so it loads the list again when the connection returns. At the same time the queue uploads the pending photos without any action from the user.
  - Kotlin: RefreshOnReconnect calls load() once when the state changes from offline to online.
- **Justification:** The user should not have to leave the screen to get a working one.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="gallery-recovered" src="images/sprint4/ec/gallery-recovered.png" />

  - Flutter:

    <img width="30%" alt="gallery-recovered-flutter" src="https://github.com/user-attachments/assets/932b13e2-57d1-4562-9f31-d163d09dc1b4" />

#### Adding photos offline (Flutter)

- **Eventual connectivity scenario:** The user takes or chooses photos for a project with no connection.
- **Anti-patterns avoided:** Lost Content, Non-existent Result Notification, Lost Functionality.
- **How the system responds:** The photos are accepted, appear under "Uploads" with "Waiting for connection" and a message says "Saved on this device. It will upload when you're back online.". They are sent automatically when the connection returns.
- **Strategies used:**
  - Flutter: Each photo is stored on the device and added to the store and forward queue kept in Hive, which was already used for tasks and locations. The id of the operation is sent as client_upload_id, so a retry does not create the photo twice. A failed upload offers "Retry" and "Discard".
- **Justification:** The photo is taken where the work happens, often without a good connection. Asking the user to come back later could lose it.
- **Evidence screenshots:**
  - Flutter:
    <p>
    <img width="90%" alt="ec-upload-queue-flutter" src="https://github.com/user-attachments/assets/14b1b014-03af-49eb-9b29-cc5fe60561fc" />
    <img width="30%" alt="gallery-offline-all-flutter" src="https://github.com/user-attachments/assets/f0c46cae-b9ac-4a22-9eab-2d8187e8ac8c" />
    </p>

#### Recent places offline (Flutter)

- **Eventual connectivity scenario:** The user opens the location picker or the location reminders view with no connection.
- **Anti-patterns avoided:** Lost Content, Non-informative Message.
- **How the system responds:** The recent places can still be selected and the places already looked up keep their name instead of showing only coordinates. A notice explains that the map is unavailable offline and that a spot can still be saved.
- **Strategies used:**
  - Flutter: The names and the recent places come from in memory LRU caches, so they are read without a request. A name that is not cached falls back to the coordinates.
- **Justification:** Coordinates do not tell the user which place is selected. The cached name does.
- **Evidence screenshots:**
  - Flutter:

    <p>
    <img width="30%" alt="recent-places-offline-flutter" src="https://github.com/user-attachments/assets/bd8ba788-d3f0-4b02-9bb6-ac40e6cf243a" />
    <img width="30%" alt="location-offline-flutter" src="https://github.com/user-attachments/assets/d25dc8b7-250c-4d88-bd3b-4d88773a9e43" />
    </p>

#### Use the decision wheel offline

- **Eventual connectivity scenario:** The user opens the Decision Wheel while there is no internet connection and wants to randomly select an option.
- **Anti-patterns avoided:** Unavailable Functionality, Lost Functionality.
- **How the system responds:** The wheel remains available and lets the user add options and spin the wheel to select one randomly, even without an internet connection.
- **Strategies used:**
  - Flutter: The Decision Wheel performs the selection locally. It does not require a backend request or an active network connection to work.
  - Kotlin: The wheels, their options and the spin history are stored in Room, so listing, creating, editing and spinning a wheel only use the device's database and never wait for a request.
- **Justification:** Random selection is a self-contained operation that does not require server data. Keeping it local allows the user to use the tool regardless of connectivity.
- **Evidence screenshots:**
  - Kotlin:

<p>
<img width="30%" alt="wheel-list-offline" src="https://github.com/user-attachments/assets/2485b12f-eba8-4ec3-9fbf-1d0c83fd1661" />
<img width="30%" alt="wheel-spin-offline" src="https://github.com/user-attachments/assets/3c308823-149d-4a67-a860-1fd306e1c223" />
<img width="30%" alt="wheel-result-offline" src="https://github.com/user-attachments/assets/cc90efd3-0a41-4817-85a0-f590eb1881bb" />
</p>

- Flutter:
<img width="173" alt="image" src="https://github.com/user-attachments/assets/76c73b8b-c64d-4db0-bdd0-9dcd6f239edd" />

#### Move tasks on the Kanban board offline

- **Eventual connectivity scenario:** The user opens the Kanban board, or tries to move a task to another column, while there is no internet connection.
- **Anti-patterns avoided:** Unavailable Functionality, Non-informative Message.
- **How the system responds:** The board still shows the tasks saved the last time the user was online, and the offline banner warns that they may be outdated. The board becomes read only: the cards show a lock instead of their menu, and trying to move one shows "No connection. Reconnect to move this task.". When the connection returns, the board loads again and can be edited.
- **Strategies used:**
  - Flutter:
  - Kotlin: The open and completed tasks are read from Room through NetworkFirstCache, which returns the saved ones when the request fails. The cards are locked when rememberIsOnline reports no connection, and RefreshOnReconnect reloads the board when it comes back.
- **Justification:** A task's status can only change on the server, so moving a card offline would show a change that never happens. Keeping the board readable lets the user check what is pending, and the visible message explains why the move is blocked.
- **Evidence screenshots:**
  - Kotlin:

<p>
<img width="30%" alt="kanban-offline" src="https://github.com/user-attachments/assets/594b757f-5eff-41a1-8020-e24a672fa749" />
<img width="30%" alt="kanban-offline-message" src="https://github.com/user-attachments/assets/384a193e-5d57-4cbf-b22e-825a45773edf" />
</p>

- Flutter:

#### Edit project offline

- **Eventual connectivity scenario:** The user opens the Edit Project form or attempts to change a project's name, description, or deadline while there is no internet connection.
- **Anti-patterns avoided:** Lost Functionality, Non-informative Message.
- **How the system responds:** The Edit button is disabled and its text changes to "Offline". An offline banner also appears, explaining that an internet connection is required to save project changes and prompting the user to reconnect.
- **Strategies used:**
  - Flutter:
  - Kotlin: EditProject derive enabled from rememberIsOnline. The save button is disabled when no connection is present.
- **Justification:** Updating project information requires a connection to the server. Disabling the button prevents the user from attempting an operation that cannot be completed, while the banner clearly explains why saving is unavailable and how to restore the functionality.
- **Evidence screenshots:**
  - Kotlin:
<img width="50%" alt="edit-group-offline-kotlin" src="https://github.com/user-attachments/assets/b2ef09b4-f072-4010-95d4-d4c22f6be969" />

  - Flutter:
<img width="174" alt="image" src="https://github.com/user-attachments/assets/36fb9985-e127-4d00-9147-b2aa5a9f9a0f" />

---

## Local Storage

### Kotlin

#### Strategy 1: Querying the phone's gallery with MediaStore

<img width="80%" alt="ls-mediastore" src="images/sprint4/code/ls-mediastore.png" />

Juggle reads and writes the phone's own gallery through MediaStore. The Add photo sheet queries the 90 newest images, and the Saved tab queries only the folder Pictures/Juggle/project-<id>, which is where "Save to device" writes. A saved photo is marked as pending until all its bytes are written and is deleted if writing fails, so the gallery never shows a half written file. MediaStore was chosen over copying the files into the app's folder because the user can see the photos in their own gallery app, they survive uninstalling Juggle, and the Saved tab works without a connection. Reading all the phone's photos asks for the photo permission, while saving and reading the app's own photos does not.

- **Data stored:** the project photos the user chooses to save.
- **Evidence:**

<p>
<img width="30%" alt="add-photo" src="images/sprint4/views/add-photo.png" />
<img width="30%" alt="gallery-offline-saved" src="images/sprint4/ec/gallery-offline-saved.png" />
</p>

#### Strategy 2: Saved preferences for preferred Pomodoro Timer duration

<img width="80%" alt="pomodoro-preferences" src="https://github.com/user-attachments/assets/09bc0ca5-dffb-42fc-8a1e-dfe2edc69539" />

The app lets the user personalize the duration of the focus and break stages of the Pomodoro Timer tool. To save this personalization, Juggle saves using SharedPreferences so that the user doesn't has to adjust the timer from the defaults (25min focus and 5min break) each time they want to make use of the tool.

- **Data stored:** the user preferred time duration for each pomodoro stage (focus and break).
- **Evidence:**

<p>
<img width="30%" alt="pomodoro-prefs-front" src="https://github.com/user-attachments/assets/969261a4-157a-4161-8aa1-5cbac4046037" />
<img width="50%" alt="pomodoro-prefs-file" src="https://github.com/user-attachments/assets/d39b6a39-95e9-4a1c-9337-01d066b1563f" />

</p>

#### Strategy 3: Room database for the decision wheels

<img width="80%" alt="ls-room-wheels" src="https://github.com/user-attachments/assets/52c8bc6d-822b-4744-822a-de953d2a2e7d" />

Juggle saves the decision wheels in Room, the same database (juggle.db, now at version 3) that already caches the tasks, groups and projects. Three tables hold the data: wheels (one row per wheel of a user), wheel_options (the options of a wheel, ordered by position) and spin_history (every result a wheel has given). Both child tables point to wheels with a foreign key that cascades on delete, so deleting a wheel also deletes its options and its history. The migration from version 2 to 3 only creates these tables and their indexes, so the data cached by earlier versions is kept. WheelDao returns the wheels as a Flow and counts their options in the same query, so the list updates by itself without an extra query per wheel, and it saves a new wheel together with its options in a single transaction, so a wheel is never left half written.

Room was selected because wheels and options have a structured relationship and must survive closing the app. Unlike the cached tasks, the wheels are not copied from the server but created by the user, so clearing the cached data does not delete them, and they can be created, edited and spun without a connection.

- **Data stored:** the wheels the user creates (between 2 and 12 options each) and the result of every spin.
- **Evidence:**

<p>
<img width="30%" alt="wheel-list" src="https://github.com/user-attachments/assets/f97179e5-d36f-4724-a52a-22589d88967f" />
<img width="50%" alt="wheel-tables" src="https://github.com/user-attachments/assets/810d2649-670a-4b89-bb29-092f2889ee00" />
</p>

### Flutter

#### Strategy 1: Drift – Relational local database for persistent storage

<img width="422" alt="image" src="https://github.com/user-attachments/assets/262c36c6-9f07-440c-97fe-41ee25f8bb1c" />
<img width="353" alt="image" src="https://github.com/user-attachments/assets/0d823e5f-39ae-41e1-ba9c-6af4dde9e17f" />

Juggle uses Drift as its local relational database to persist decision wheels and their associated options. The data is organized into tables, while Data Access Objects (DAOs) encapsulate database queries and operations. This keeps persistence logic separate from the presentation layer: the DecisionWheelViewModel requests data through the DAO instead of accessing the database directly.

When options are requested, the DAO retrieves the records associated with a specific wheelId and returns them as WheelOptionRow objects. Drift was selected because decision wheels and their options have a structured relationship that fits a relational data model. Unlike the in-memory cache, the database provides persistent storage, so saved wheels and options remain available after the application is closed and reopened.

#### Strategy 2: A second relational database with files for the saved photo album

<img width="80%" alt="ls-gallery-tables-flutter" src="https://github.com/user-attachments/assets/f435125c-7dac-43ac-a841-1b50f6dda151" />
<img width="80%" alt="ls-saved-photos-flutter" src="https://github.com/user-attachments/assets/e58f577e-65d1-4935-b4bf-807f49632b6d" />

When the user taps "Save to device", Juggle copies the photo to the documents folder of the app and records it in a Drift database called juggle_gallery. It has two tables, saved projects and saved photos, joined by a foreign key, and the Saved tab reads them with a join ordered by date. If the database write fails, the copied file is deleted, so no file is left without a record. This database is separate from the one used as cache on purpose. The cache database is destroyed when its schema changes and emptied on sign out, while a saved photo is something the user decided to keep, so it survives both and is filtered by user. A relational database was chosen over a key value store because one project has many photos and they are queried by project and date.

- **Data stored:** the project photos the user chooses to save, with their project, author and dates.
- **Evidence:**

<img width="30%" alt="gallery-offline-saved-flutter" src="https://github.com/user-attachments/assets/a0feecb0-9dae-407a-a73a-976c5314a483" />

#### Strategy 3: SharedPreferences for the calendar view

<img width="80%" alt="ls-preferences-flutter" src="https://github.com/user-attachments/assets/a59f6353-3fa9-4738-9155-061b274286a6" />

The calendar remembers whether the user chose Week or Month and opens in that view the next time. The value is saved with SharedPreferences under a key that includes the user id, so each account keeps its own choice, and Week is used when nothing was saved. It is a single small value that only exists on the device, so a database would add tables and migrations for nothing.

- **Data stored:** the selected calendar view of each user.

#### Strategy 4: Local Storage – Key-Value Database (Hive CE)

<img width="514" alt="image" src="https://github.com/user-attachments/assets/de38a19e-3df3-4efa-8c61-35bf1fea8715" />

We implemented local storage using Hive CE, a lightweight NoSQL database based on the key-value storage model. Unlike Drift, which organizes information into relational tables, Hive stores data as key-value pairs. In our implementation, each user's ID (userId) is used as the key, while their Pomodoro timer state and settings are stored as a JSON string. This allows each user to have their own locally persisted Pomodoro information.

The implementation uses Box<String> to store and retrieve values. The write() method serializes a PomodoroRecord into JSON using jsonEncode() and saves it with _box.put(). The read() method retrieves the value using_box.get(), deserializes it with jsonDecode(), and reconstructs the original object through PomodoroRecord.fromJson(). If no data exists or the stored JSON is invalid, the application returns a default PomodoroRecord. This approach allows the Pomodoro information to persist locally without requiring a backend connection.

---

## Multi-threading and Concurrency

### Kotlin

#### Strategy 1: Parallel photo uploads with a limit

<img width="80%" alt="mt-semaphore" src="images/sprint4/code/mt-semaphore.png" />

When the user selects several photos, each one is uploaded in its own coroutine inside viewModelScope, and a Semaphore of 3 permits lets at most three run at the same time. The others wait for a free slot. Uploading one after another would make the user wait for the sum of all the uploads, and launching all of them at once would decode many large bitmaps together and could run out of memory. A failure only marks its own photo with "Tap to retry". The work belongs to the screen, so leaving the gallery cancels the uploads that have not finished.

#### Strategy 2: Separate coroutines to maintain the Pomodoro Timer running on background

<img width="80%" alt="pomodoro-service" src="https://github.com/user-attachments/assets/f20bccd1-b411-4a01-9bb4-a2fdbf72a621" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/53c34363-1e4f-46d1-a340-50dd5bd59f08" />

When the user starts running the pomodoro timer, it will keep running even if the user changes views or puts the app on background. All the countdown logic is managed on its own coroutine scope through the `PomodoroTimerManager` that runs independently of the pomodoro view so that it isn't cancelled when the screen is destroyed. The manager runs on the `Dispatchers.Default` thread pool so it doesn't compete with the UI rendering while it recomputes the remaining time. The screen receives the manager's updates through a continuos state flow as an observer so that it can update the screen and reconnect to it when the user comes back to the view. A foreground process is used to keep the process running on background alongside the timer. This service is executed on the main thread using the `Dispatchers.Main` so that it can collect the state flow of the countdown and update an ongoing notification that allows the user to see the timer progress, even if they aren't on the pomodoro screen at the time. The service only runs when the timer is active.

<img width="352" height="292" alt="Captura de pantalla 2026-11-27 213211" src="https://github.com/user-attachments/assets/8dedbcd4-00c7-45e0-8b80-e4b29a680723" />

#### Strategy 3: Loading the open and the completed tasks in separate coroutines

When the Kanban board is opened, the completed tasks are requested in their own coroutine inside viewModelScope, while another coroutine loads the open tasks of the user and of the group. The backend only returns the completed tasks in the full task list, so they need a separate request, and loading them one after the other would make the board wait for the sum of both. If the completed tasks fail, only their column is marked as unavailable and the open ones are still shown. The work belongs to the screen, so leaving it cancels the loads that have not finished.

#### Strategy 4: Optimistic move of a task with rollback

When the user moves a card, the board changes right away and the new status is sent to the server in a coroutine, so the user does not wait for the request to see the result. The id of the task is kept in a set of tasks being moved, so the same task cannot be moved twice at the same time and two requests for it cannot arrive out of order. If the server accepts the change, the board keeps it and offers Undo. If the request fails, the card returns to its previous column and the user is told whether the cause was the connection or the server. The moves of different tasks do not wait for each other.

#### Strategy 5: Saving the result of a spin while the wheel turns

When the user spins a wheel, the winner is chosen first and the animation starts immediately. The result is saved to the spin history in a separate coroutine, and the write is a Room suspend query that runs outside the main thread, so the animation never waits for the database. If saving the history fails, the spin is still shown, because the history is only a record and the result does not depend on it.

### Flutter

#### Strategy 1: Flutter Future with async/await – Asynchronous database operations

<img width="432" alt="image" src="https://github.com/user-attachments/assets/92271ee1-27ed-4bb8-80ec-5688a34a09f7" />

Juggle uses Dart's Future and async/await to retrieve decision wheel options asynchronously. In the ViewModel, getOptions(wheelId) awaits the result of watchOptions(wheelId).first, which obtains the first value emitted by the database stream. Once the result is available, the ViewModel can store it in the cache and return it to the screen.

This approach prevents the application from blocking the main isolate while waiting for database operations, allowing the interface to continue responding to user interactions and rendering frames. It also makes the loading process easier to read and maintain because the ViewModel can handle the result sequentially. Combined with the in-memory cache, asynchronous retrieval keeps the interface responsive while avoiding unnecessary repeated database queries.

#### Strategy 2: A long lived isolate that processes a batch of photos

<img width="80%" alt="mt-isolate-spawn-flutter" src="https://github.com/user-attachments/assets/744f7019-9756-4f1a-96b0-110d3373b51a" />
<img width="80%" alt="mt-isolate-entry-flutter" src="https://github.com/user-attachments/assets/6e1f3ba9-3de4-4bc8-89a1-f9cb08a9aa60" />

Before a photo is uploaded, Juggle fixes its orientation, reduces it to 1600 pixels and creates a thumbnail of 320 pixels. Decoding and encoding images is heavy CPU work that would freeze the interface on the main isolate. PhotoProcessingWorker starts one isolate with Isolate.spawn and talks to it through a SendPort and a ReceivePort. Each photo is a job with its own id and Completer, so the answer reaches the caller that asked for it. Only file paths travel between the isolates, never the image bytes. A photo that cannot be decoded fails alone and the isolate keeps working, and if the isolate stops, every pending job receives an error. The isolate is closed when the batch ends. This is different from compute(), used for task photos, which creates and destroys an isolate on every call. Here the user can select many photos at once, so the cost of starting the isolate is paid once per batch.

#### Strategy 3: Flutter - Asynchronous Programming with Future and async/await

<img width="483" alt="image" src="https://github.com/user-attachments/assets/1849d308-2686-46b5-a3bd-4a8109998577" />

We implemented asynchronous programming using Dart's Future and async/await mechanisms to handle operations that may take time to complete without blocking the application's main execution flow. In the Pomodoro feature, the toggle() method in PomodoroViewModel is declared as Future<void> and uses async/await to coordinate the timer service and notification repository. This allows the application to perform asynchronous operations while keeping the user interface responsive.

The implementation first awaits service.toggle() to update the timer state. It then checks whether the timer is running and requests notification permissions using await notifications.requestPermissions(). If permission is granted, it awaits notifications.show() to display the notification. Using await ensures that these operations happen in the required order, while the asynchronous execution prevents the UI thread from being blocked while waiting for them to complete.

---

## Caching

### Kotlin

#### Strategy 1: In memory LRU cache of the visited months

<img width="80%" alt="cache-months-declaration" src="images/sprint4/code/cache-months-declaration.png" />
<img width="80%" alt="cache-months" src="images/sprint4/code/cache-months.png" />

The month view keeps the last six months visited in an LruCache, so going back and forth does not ask the server again.

- **Cached data:** the tasks of a month grid, grouped by day, with the time they were fetched.
- **Cache invalidation:** a month younger than two minutes is shown as it is. An older one is shown immediately while it is requested again in the background. Pulling down forces a reload, and only server responses are cached.
- **Justification:** an in memory cache is enough because Room already covers the offline case. The two minute limit and the pull to refresh keep another member's changes from staying hidden.

<img width="30%" alt="calendar-month" src="images/sprint4/views/calendar-month.png" />

#### Strategy 2: In memory LRU cache of decoded photos

<img width="80%" alt="cache-bitmaps" src="images/sprint4/code/cache-bitmaps.png" />

The gallery keeps up to 40 thumbnails and 4 full size photos already decoded, so scrolling back does not download or decode them again.

- **Cached data:** decoded bitmaps, with the photo id and the requested size as the key.
- **Cache invalidation:** the least recently used one is evicted when a cache is full.
- **Justification:** full size photos are much heavier than thumbnails, so one shared count would either be too small for the grid or use too much memory.

<img width="30%" alt="gallery" src="images/sprint4/views/gallery.png" />

#### Strategy 3: In memory LRU cache for pomodoro stages

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/1f0fdbca-9e59-4bf1-b87b-83b344f79e05" />

The app saves the completed stages of a pomodoro session on an LRU structure of size 4.

- **Cached data:** Number of pomodoro stages completed.
- **Cache invalidation:** the least recently used one is evicted when a cache is full.
- **Justification:** It is information relevant to the user while the pomodoro tool is in use. It isn't justifiable to keep it persisted long-time on the app, only when there is an active pomodoro ongoing session

#### Strategy 4: Hash map to save draft on create forms

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/9bdaa02f-7ff7-4441-a5b3-dd1045ac7034" />

The app saves drafts on all create forms so that the user is able to continue the creation where they left off while the app is running.

- **Cached data:** Create forms for groups, projects, and tasks.
- **Cache invalidation:** The drafts are cleared when the session changes (sign out or a different user signing in), so the next user does not find the forms that the previous one left half written.
- **Justification:** It is inconvenient for the user to have to start all over filling out each field all over again when they change views. The best way is saving a temporal object for each form identified separetly by a unique key.

#### Strategy 5: SparseArray for the options of each wheel

The decision wheel keeps the options of the wheels already opened in a SparseArray, so going back to a wheel, for example after spinning it, does not query the database again.

- **Cached data:** the options of each wheel, with the wheel id as the key.
- **Cache invalidation:** the options of a wheel are removed from the cache each time one is added, edited or deleted, and when the wheel is deleted, so the next read loads them again from Room.
- **Justification:** the keys are integer ids, and a SparseArray stores them without boxing each one, which uses less memory than a HashMap. It is the same structure used in the Flutter implementation. A SparseArray is not thread-safe, so every access is synchronized.

<img width="30%" alt="wheel-result" src="https://github.com/user-attachments/assets/be23bbc3-e132-4b07-ad9f-e2fb4ae14347" />

#### Strategy 6: Network first cache for the completed tasks

The completed tasks of the Kanban board are requested from the server and saved in the same Room table that caches the other tasks. If the request fails, the saved ones are shown, so the Completed column is not empty without a connection.

- **Cached data:** the completed tasks of a group.
- **Cache invalidation:** the saved completed tasks are replaced by the server's list each time a request succeeds. The open and the completed tasks are replaced separately, so refreshing one does not delete the other, and signing out clears them.
- **Justification:** the group endpoints leave out the completed tasks, and they used to be deleted every time the open tasks were refreshed. Keeping them in their own cached rows lets the board show the real state of the group offline, and asking the network first shows fresh data whenever there is a connection.

<img width="30%" alt="kanban-offline" src="https://github.com/user-attachments/assets/594b757f-5eff-41a1-8020-e24a672fa749" />

### Flutter

#### Strategy 1: SparseArray – In-memory caching

<img width="359" alt="image" src="https://github.com/user-attachments/assets/4a69349c-7f97-46aa-ab9a-561b6dfcd651" />
<img width="472" alt="image" src="https://github.com/user-attachments/assets/a22bd3c2-f2ed-4953-b769-981c3a3f716c" />

Juggle uses a custom SparseArray to cache the options associated with each decision wheel during the application session. It stores wheel IDs and their corresponding lists of WheelOptionRow objects in two parallel, sorted lists. Binary search allows the application to find a wheel's options in \(O(\log n)\) time, while insertions and removals take \(O(n)\) because elements may need to be shifted. In DecisionWheelViewModel, getOptions(wheelId) first checks whether the options are already cached. If they are not, it retrieves them from the database and stores them for future requests. The cache is invalidated when options change to prevent stale data. This approach improves access speed and avoids unnecessary database queries without introducing an additional dependency.

#### Strategy 2: Image caching library for the project photos

<img width="80%" alt="cache-images-flutter" src="https://github.com/user-attachments/assets/3c4a7935-eee8-4576-b7ee-6977406783d2" />

The gallery uses cached_network_image with its own CacheManager, so a photo that was already seen is not downloaded again and remains visible without connection. The photos need the session token, so a custom FileService downloads them with the same Dio client of the rest of the app. The list of photos of each project is also saved in the Drift cache database and used when the request fails.

- **Cached data:** thumbnails and full size photos, with a stable key made of the photo id and the size, and the photo list of each project.
- **Cache invalidation:** at most 200 files, each one valid for 7 days. Deleting a photo removes its files and signing out empties the cache.
- **Justification:** photos do not change after they are uploaded, so a stable key is enough. It is a cache and not storage because the app can delete it at any moment and download it again. A photo the user wants to keep goes to the saved album.

<img width="30%" alt="gallery-flutter" src="https://github.com/user-attachments/assets/37d3856c-533d-4223-8de6-1473e5b5a693" />

#### Strategy 3: In memory LRU cache of recent places

<img width="80%" alt="cache-recent-places-flutter" src="https://github.com/user-attachments/assets/ff1495c0-df10-4c9f-989c-a28a8ea3afef" />

The location picker shows the places the user confirmed most recently. It reuses the LRU cache built for place names in a second instance: confirming a place puts it at the front and, when there are more than five, the least recently used one is removed. The chips follow the order of the cache. Their names are resolved through the cache of 64 names, so selecting a recent place does not need a new lookup.

- **Cached data:** the coordinates of the last confirmed places.
- **Cache invalidation:** at most 5 entries, each one valid for 7 days. Both caches are cleared on sign out, and they are lost when the app closes.
- **Justification:** these are shortcuts that can be rebuilt by picking a place again, so they stay in memory and are not stored.

<img width="30%" alt="location-recent-flutter" src="https://github.com/user-attachments/assets/29302548-a29e-4989-8cc2-315ba692b3d0" />

---

## Micro-optimization Strategies

### Flutter

#### Decoding photos at the size they are shown

- **Responsible:** Cristian
- **Associated feature:** Task evidence in Create Task, Edit Task and View Task, and the pending uploads of the project gallery
- **Performance problem:** A photo was decoded at its original size to fill a small box. A 4032x3024 photo shown in a box of 996x525 pixels took 48.8 MB of the image cache.
- **Micro-optimization strategy:** Pass cacheWidth with the real width of the box in physical pixels, so the image is decoded at that size.
- **Justification:** The extra pixels cannot be seen, but they use memory and time to decode and upload to the GPU.
- **Profiling tool:** Flutter DevTools timeline (ImageCache and image decoding events) and the Flutter oversized image detector (debugInvertOversizedImages)
- **Testing conditions:** Android emulator (API 36), Apple M4, Flutter 3.47.2, local backend. A 4032x3024 JPEG chosen in Create Task and a 1600x1200 evidence photo in View Task. Timeline measured in profile mode, 3 runs of each version. The oversized detector only works in debug mode.

##### Before Optimization

- **Code:**

```dart
Image.file(File(newPhotoPath!), fit: BoxFit.cover)
```

- **Profiling screenshots or logs:**

The detector paints an oversized image with inverted colors and upside down.

<img width="30%" alt="oversized-before-create-flutter" src="https://github.com/user-attachments/assets/6edc0be8-a969-4338-ade6-4d8c9cbb755e" />

- **Performance metrics:** Image cache of 48.8 MB. Median decode time of 706 ms and median upload to the GPU of 146 ms. The detector reports 60780 KB of unnecessary memory in Create Task and 7004 KB in View Task.

##### After Optimization

- **Code:**

```dart
LayoutBuilder(
  builder: (context, constraints) => Image.file(
    File(newPhotoPath!),
    fit: BoxFit.cover,
    cacheWidth: decodeWidth(context, constraints.maxWidth),
  ),
)

int decodeWidth(BuildContext context, double logicalWidth) =>
    (logicalWidth * MediaQuery.devicePixelRatioOf(context)).round();
```

- **Profiling screenshots or logs:**

<img width="90%" alt="image-warnings-flutter" src="https://github.com/user-attachments/assets/73b317a5-a8a8-4654-8cc8-4625bcf5a027" />

- **Performance metrics:** Image cache of 3.0 MB. Median decode time of 358 ms and median upload to the GPU of 14 ms. The detector reports 1151 KB in Create Task and 879 KB in View Task.

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
| --- | --- | --- | --- |
| Image cache for the preview | 48.8 MB | 3.0 MB | 94 |
| Extra memory reported, Create Task | 60780 KB | 1151 KB | 98 |
| Extra memory reported, View Task | 7004 KB | 879 KB | 87 |
| Upload to the GPU (median) | 146 ms | 14 ms | 90 |
| Decode time (median) | 706 ms | 358 ms | 49 |

The memory result was the same in every run. The decode time changed a lot between runs (411 to 963 ms before and 335 to 724 ms after), so that improvement is less certain than the others. The time of the slowest frame did not change in a clear way. The detector still reports a small excess because the photo is cropped to fill the box.

#### Rebuilding only the photo that is uploading

- **Responsible:** Cristian
- **Associated feature:** Project photo gallery
- **Performance problem:** GalleryScreen watched the progress of the uploads, so every progress update rebuilt the whole screen and all its photos.
- **Micro-optimization strategy:** Give each pending photo its own Consumer that watches only its progress with select.
- **Justification:** A progress update changes one tile, so only that tile has to be built again.
- **Profiling tool:** Flutter DevTools, Performance view with widget build tracing
- **Testing conditions:** Android emulator (API 36), Apple M4, Flutter 3.47.2, profile mode, local backend. Five photos queued offline and uploaded after reconnecting, 3 runs of each version with build tracing and 5 runs without it for frame times.

##### Before Optimization

- **Code:**

```dart
final progress =
    ref.watch(uploadProgressProvider).value ?? const <String, double>{};

for (final op in pending)
  PendingPhotoTile(
    op: op,
    progress: progress[op.id],
    isOnline: online,
    onFailedTap: () => _resolveFailed(op),
  ),
```

- **Profiling screenshots or logs:**

The search shows 18 events of GalleryScreen in this recording.

<img width="90%" alt="devtools-gallery-before-flutter" src="https://github.com/user-attachments/assets/87f527ef-e30c-4a59-bb71-2cafd0f2622b" />

- **Performance metrics:** Average of 11.3 builds of GalleryScreen, 188 of PhotoTile and 13068 widget builds recorded.

##### After Optimization

- **Code:**

```dart
for (final op in pending)
  Consumer(
    key: ValueKey(op.id),
    builder: (context, ref, _) => PendingPhotoTile(
      op: op,
      progress: ref.watch(
        uploadProgressProvider.select((progress) => progress.value?[op.id]),
      ),
      isOnline: online,
      onFailedTap: () => _resolveFailed(op),
    ),
  ),
```

- **Profiling screenshots or logs:**

The same search shows 8 events.

<img width="90%" alt="devtools-gallery-after-flutter" src="https://github.com/user-attachments/assets/6dc0def5-20b3-4cdd-a75c-cb8045655fe5" />

- **Performance metrics:** Average of 6.7 builds of GalleryScreen, 101 of PhotoTile and 7632 widget builds recorded.

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
| --- | --- | --- | --- |
| GalleryScreen builds | 11.3 | 6.7 | 41 |
| PhotoTile builds | 188 | 101 | 46 |
| Widget builds recorded | 13068 | 7632 | 42 |
| Total build time (median, without tracing) | 555 ms | 470 ms | Not conclusive |
| Slowest build (median, without tracing) | 92 ms | 123 ms | Not conclusive |

The screen and its photos are built much less during the uploads. The screen is still rebuilt when a photo enters or leaves the queue, which is expected. The build times varied too much on the emulator (238 to 741 ms before and 377 to 806 ms after) to show an improvement in frame time with five photos.

#### Lite map for the location preview

- **Responsible:** Cristian
- **Associated feature:** Location reminders
- **Performance problem:** The preview of the saved place cannot be moved, but it loaded the full interactive map.
- **Micro-optimization strategy:** Enable lite mode on Android, which draws the map as a static image.
- **Justification:** A map that only shows a point does not need gestures or continuous rendering.
- **Profiling tool:** Android dumpsys meminfo and the process CPU time from /proc
- **Testing conditions:** Android emulator (API 36), Apple M4, Flutter 3.47.2, profile mode, local backend with a saved location. The app was restarted and measured 15 seconds after opening Location reminders from Settings, 5 runs of each version, alternating them.

##### Before Optimization

- **Code:**

```dart
GoogleMap(
  key: ValueKey(selected),
  zoomControlsEnabled: false,
  ...
)
```

- **Profiling screenshots or logs:**

<img width="80%" alt="meminfo-before-flutter" src="https://github.com/user-attachments/assets/0e8eb92b-d3a1-4041-9c1b-ddfa8d05190e" />
<img width="30%" alt="map-preview-before-flutter" src="https://github.com/user-attachments/assets/f586a6da-d240-48d4-9e7d-90c0cb8bfb37" />

- **Performance metrics:** Median total memory of 208 MB, 60 MB more than in Settings, and 15.3 s of CPU time.

##### After Optimization

- **Code:**

```dart
GoogleMap(
  key: ValueKey(selected),
  liteModeEnabled: Platform.isAndroid,
  zoomControlsEnabled: false,
  ...
)
```

- **Profiling screenshots or logs:**

<img width="80%" alt="meminfo-after-flutter" src="https://github.com/user-attachments/assets/476401db-0bb6-4df2-bf42-d7f1606c3b6b" />
<img width="30%" alt="map-preview-after-flutter" src="https://github.com/user-attachments/assets/9a23c1f4-9a5e-43c2-a139-280ddcdb5a36" />

- **Performance metrics:** Median total memory of 182 MB, 34 MB more than in Settings, and 5.7 s of CPU time.

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
| --- | --- | --- | --- |
| Total memory (PSS, median) | 208.4 MB | 181.5 MB | 13 |
| Memory added by the view (median) | 60.5 MB | 34.0 MB | 44 |
| Java heap (median) | 25.5 MB | 14.4 MB | 44 |
| Native heap (median) | 49.6 MB | 37.4 MB | 25 |
| CPU time in 15 s (median) | 15.3 s | 5.7 s | 63 |

The preview looks the same and keeps the style of the app. Every run after the change used less memory and less CPU than every run before it. The map to choose a place is still interactive. The values in MB are the KB reported by the tool divided by 1000.

#### Lazy lists

- **Responsible:** Valeria
- **Associated feature:** Project Detail, Tasks, All Tasks, Group Detail, New Group and Edit Group
- **Performance problem:** The lists prepared every item at once, even the ones that were not on screen. The longer the list, the slower the screen.
- **Micro-optimization strategy:** Use lazy lists (SliverList.builder), which only create the items that are visible or about to be visible.
- **Justification:** The rest of the items are created while the user scrolls, so the screen does less work when it opens.
- **Profiling tool:** Flutter frame timings (FrameTiming), the Flutter performance overlay and the process memory (RSS)
- **Testing conditions:** Samsung SM-S901E (Android 16, 120 Hz screen, 8.3 ms per frame), Flutter 3.50.1, profile mode, sample data. The test was run only on Project Detail with 100 tasks: the screen was opened 10 times, then scrolled down and up, once for each version. Lazy lists were also added to the other screens because they improve performance in the same way, but those screens were not tested.

##### Before Optimization

- **Code:**

Project Detail added every task card to a Column:

<img width="80%" alt="flutter-detail-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-detail-before.png" />

Tasks added every card to the list with a loop:

<img width="60%" alt="flutter-tasks-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-tasks-before.png" />

New Group added every user to a Column:

<img width="50%" alt="flutter-group-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-group-before.png" />

- **Profiling screenshots or logs:**

<p>
<img width="30%" alt="flutter-lazy-overlay-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lazy-overlay-before.png" />
<img width="30%" alt="flutter-lazy-results-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lazy-results-before.png" />
</p>

- **Performance metrics:** 100 cards created on open. Opening took 49.80 ms on average. 15 of 709 scroll frames were slow.

##### After Optimization

- **Code:**

Project Detail:

<img width="80%" alt="flutter-detail-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-detail-after.png" />

Tasks:

<img width="80%" alt="flutter-tasks-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-tasks-after.png" />

New Group:

<img width="50%" alt="flutter-group-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-group-after.png" />

- **Profiling screenshots or logs:**

<p>
<img width="30%" alt="flutter-lazy-overlay-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lazy-overlay-after.png" />
<img width="30%" alt="flutter-lazy-results-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lazy-results-after.png" />
</p>

- **Performance metrics:** 3 cards created on open. Opening took 19.00 ms on average. No slow scroll frames.

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
| --- | --- | --- | --- |
| Cards created on open | 100 | 3 | 97.0 |
| Time to build the screen on open (average) | 49.80 ms | 19.00 ms | 61.8 |
| Time to build the screen on open (median) | 53.99 ms | 10.74 ms | 80.1 |
| Time to build a frame while scrolling (average) | 5.18 ms | 1.27 ms | 75.5 |
| Slow scroll frames | 15 / 709 | 0 / 719 | 100 |
| Memory used | 259.1 MB | 240.9 MB | 7.0 |

With 100 tasks the screen opens much faster and scrolls with no slow frames. One of the 10 openings after the change took 93.64 ms, which raises the average, so the median shows the usual time better. These numbers are only from Project Detail. Group Detail, New Group and Edit Group should benefit the most, because before they built and drew every item. Tasks and All Tasks should gain less, because Flutter already drew only their visible items.

#### Lint rules for const widgets

- **Responsible:** Valeria
- **Associated feature:** Home, navigation bar, sign in form, text fields and app theme
- **Performance problem:** Some widgets that never change were created again every time the screen updated.
- **Micro-optimization strategy:** Turn on performance lint rules and fix every warning, mainly by adding const.
- **Justification:** A const widget is created only once, so Flutter can skip it when the screen updates. The lint rules warn us if someone forgets it.
- **Profiling tool:** Dart analyzer (flutter analyze) and Flutter frame timings (FrameTiming)
- **Testing conditions:** Samsung SM-S901E (Android 16), Flutter 3.50.1, profile mode, sample data. Home was updated 200 times, repeated 3 times for each version.

##### Before Optimization

- **Code:**

<img width="80%" alt="flutter-lint-code-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lint-before.png" />

- **Profiling screenshots or logs:**

Analyzer with the new rules, before fixing the code:

<img width="80%" alt="flutter-lint-analyze-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lint-analyze-before.png" />

Home update times:

<img width="50%" alt="flutter-lint-home-before" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lint-home-before.png" />

- **Performance metrics:** 22 performance warnings. 823 widgets created again on each update. Each update took 6.17 ms on average.

##### After Optimization

- **Code:**

<img width="80%" alt="flutter-lint-code-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lint-after.png" />

- **Profiling screenshots or logs:**

<img width="80%" alt="flutter-lint-analyze-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lint-analyze-after.png" />

Home update times:

<img width="50%" alt="flutter-lint-home-after" src="https://raw.githubusercontent.com/ISIS3510-Team12/Wiki/main/images/flutter-lint-home-after.png" />

- **Performance metrics:** 0 performance warnings. 656 widgets created again on each update. Each update took 5.67 ms on average.

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
| --- | --- | --- | --- |
| Performance warnings | 22 | 0 | 100 |
| Widgets created again on each update | 823 | 656 | 20.3 |
| Time per update (average) | 6.17 ms | 5.67 ms | 8.0 |

Flutter now creates 167 fewer widgets on each update. The time saved is small (half a millisecond) and times vary about 0.3 ms between runs, so the exact gain is not precise. Only Home was timed.

### Kotlin

#### R8 and removal of unused icon libraries

- **Responsible:** Diego
- **Associated feature:** The whole application
- **Performance problem:** The release APK carried every class of every library, and six icon libraries were included while only three were used.
- **Micro-optimization strategy:** Enable R8 code and resource shrinking, and remove the unused libraries.
- **Justification:** A smaller APK is faster to download and install and takes less storage. It also covers removing unused resources.
- **Profiling tool:** Android Studio APK Analyzer
- **Testing conditions:** Android emulator (API 37), Android Studio 2026.2, local backend with 300 tasks and 40 photos.

##### Before Optimization

- **Code:**

```kotlin
optimization {
    enable = false
}
```

- **Profiling screenshots or logs:**

<img width="90%" alt="apk-compare" src="images/sprint4/mo/apk-compare.png" />

- **Performance metrics:** APK of 73.1 MB, with four DEX files adding up to 71.7 MB.

##### After Optimization

- **Code:**

```kotlin
optimization {
    enable = true
}
// Removed: icons-material-symbols-rounded, -sharp and -sharp-filled
```

- **Profiling screenshots or logs:**

The comparison above shows both APKs.

- **Performance metrics:** APK of 6.1 MB, with one DEX file of 5.2 MB.

##### Results and Analysis

- The APK went from 73.1 MB to 6.1 MB.
- The DEX files went from 71.7 MB to 5.2 MB.
- resources.arsc went from 931.7 KB to 493.9 KB.

Almost all the saving is code that was shipped and never run. The two changes were measured together.

#### Lazy lists

- **Responsible:** Diego
- **Associated feature:** All tasks, Tasks and Notifications
- **Performance problem:** The screens used a Column with verticalScroll, which composes every item at once, even the ones off screen.
- **Micro-optimization strategy:** Replace it with LazyColumn, which only composes the visible items. It is the Compose version of reusing list cells.
- **Justification:** The cost of opening the screen stops growing with the number of items.
- **Profiling tool:** Android Studio System Trace
- **Testing conditions:** Android emulator (API 37), Android Studio 2026.2, local backend with 300 tasks and 40 photos.

##### Before Optimization

- **Code:**

```kotlin
Column(Modifier.verticalScroll(rememberScrollState())) {
    uiState.tasks.forEach { task -> TaskCard(task = task) }
}
```

- **Profiling screenshots or logs:**

Notifications:

<img width="80%" alt="trace-before-notifications" src="images/sprint4/mo/trace-before-notifications.png" />

Urgent Tasks:

<img width="80%" alt="trace-before-urgent" src="images/sprint4/mo/trace-before-urgent.png" />

- **Performance metrics:** Notifications (300 items): worst frame 122.5 ms. Urgent Tasks (150 items): worst frame 57.9 ms.

##### After Optimization

- **Code:**

```kotlin
LazyColumn {
    items(uiState.tasks, key = { it.id }) { task -> TaskCard(task = task) }
}
```

- **Profiling screenshots or logs:**

Notifications:

<img width="80%" alt="trace-after-notifications" src="images/sprint4/mo/trace-after-notifications.png" />

Urgent Tasks:

<img width="80%" alt="trace-after-urgent" src="images/sprint4/mo/trace-after-urgent.png" />

- **Performance metrics:** Notifications: worst frame 46.2 ms. Urgent Tasks: worst frame 62.1 ms.

##### Results and Analysis

- The worst frame of Notifications went from 122.5 ms to 46.2 ms.
- The median frame of Notifications went from 5.5 ms to 7.2 ms.
- The worst frame of Urgent Tasks went from 57.9 ms to 62.1 ms.
- The median frame of Urgent Tasks went from 5.1 ms to 5.3 ms.

The long pause when opening 300 notifications is much shorter. The trade-off is that items are now composed while scrolling, so a typical frame takes a little longer, although it stays well under the 16 ms budget. With 150 items there was no real gain. Each case was recorded once.

#### Removing the window background

- **Responsible:** Manuela
- **Associated feature:** Every screen
- **Performance problem:** The window painted a background that Compose then painted over.
- **Micro-optimization strategy:** Clear the window background after setting the content.
- **Justification:** Painting the same pixel several times wastes GPU work.
- **Profiling tool:** Debug GPU overdraw (blue is 1x, green 2x, pink 3x, red 4x or more)
- **Testing conditions:** Android emulator (API 37), Android Studio 2026.2, local backend with 300 tasks and 40 photos.

##### Before Optimization

- **Code:**

```kotlin
setContent { JuggleTheme { AppRoot() } }
// The window keeps the theme background
```

- **Profiling screenshots or logs:**

<p>
<img width="30%" alt="overdraw-home-before" src="images/sprint4/mo/overdraw-home-before.png" />
<img width="30%" alt="overdraw-tasks-before" src="images/sprint4/mo/overdraw-tasks-before.png" />
<img width="30%" alt="overdraw-gallery-before" src="images/sprint4/mo/overdraw-gallery-before.png" />
</p>

- **Performance metrics:** Page background in green and top bar in pink.

##### After Optimization

- **Code:**

```kotlin
setContent { JuggleTheme { AppRoot() } }
// After setContent, or the theme background replaces it again
window.setBackgroundDrawable(null)
```

- **Profiling screenshots or logs:**

<p>
<img width="30%" alt="overdraw-home-after" src="images/sprint4/mo/overdraw-home-after.png" />
<img width="30%" alt="overdraw-tasks-after" src="images/sprint4/mo/overdraw-tasks-after.png" />
<img width="30%" alt="overdraw-gallery-after" src="images/sprint4/mo/overdraw-gallery-after.png" />
</p>

- **Performance metrics:** Page background in blue and top bar in green.

One layer less on every screen. The remaining one comes from the outer Scaffold of the app and the Scaffold of each screen painting the same background.

#### Lint fixes

- **Responsible:** Shaiel
- **Associated feature:** Project resources
- **Performance problem:** Lint reported twelve performance warnings, among them unused resources and obsolete version checks.
- **Micro-optimization strategy:** Remove seven unused colours and an obsolete SDK check, and rename mipmap-anydpi-v26.
- **Justification:** The static analyzer points at waste that is hard to see by reading the code.
- **Profiling tool:** Android Studio Inspect Code
- **Testing conditions:** Android emulator (API 37), Android Studio 2026.2, local backend with 300 tasks and 40 photos.

##### Before Optimization

- **Code:**

```kotlin
<color name="purple_200">#FFBB86FC</color>  <!-- and six more, never used -->
dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
```

- **Profiling screenshots or logs:**

<img width="80%" alt="lint-before" src="images/sprint4/mo/lint-before.png" />

- **Performance metrics:** 12 performance warnings.

##### After Optimization

- **Code:**

```kotlin
// colors.xml deleted
dynamicColor ->
```

- **Profiling screenshots or logs:**

<img width="80%" alt="lint-after" src="images/sprint4/mo/lint-after.png" />

- **Performance metrics:** 3 performance warnings.

##### Results and Analysis

- The performance warnings went from 12 to 3.

The three that remain are long vector paths of the logo and the launcher icon, kept so the artwork is not altered.

---

## Ethics Video

- Video link: <https://youtu.be/QJvw9AEgNo8>

---

## Releases

### Flutter

- GitHub Release: <https://github.com/ISIS3510-Team12/Flutter/releases/tag/4>

### Kotlin

- GitHub Release: <https://github.com/ISIS3510-Team12/Kotlin/releases/tag/Sprint-4>
