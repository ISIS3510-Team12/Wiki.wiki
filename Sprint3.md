# Sprint 3 - App Implementation and Definition

## Useful Links

- Data Studio Dashboard: https://datastudio.google.com/reporting/7e033688-f737-4798-a6f4-c6a687a7eb3b/page/ZSUCG
- Figma Prototype: https://www.figma.com/design/6Mcb1OWzjhx3vTDsBddTSn/Android-App?node-id=0-1&t=3GBpzQp8RaCzSe36-1

## Table of Contents

- [Business Questions](#business-questions)
- [Implemented Views](#implemented-views)
- [Implemented Features](#implemented-features)
- [Eventual Connectivity](#eventual-connectivity)
- [Local Storage](#local-storage)
- [Multi-threading and Concurrency](#multi-threading-and-concurrency)
- [Caching](#caching)
- [Ethics Video](#ethics-video)
- [Releases](#releases)

---

## Business Questions

| # | Business Question | Type | Rationale | View | Done by | Image |
|---|---|---|---|---|---|---|
| 1 | On average, how much time before deadline do students complete their tasks? | 4 | Helps universities and productivity platforms identify time management patterns, so they can improve workload planning, task allocation and deadline management for collaborative teams. | Visualization only | Manuela | ![Image](https://github.com/user-attachments/assets/c65bb49d-9c9d-49ad-aaa6-5cb6e296fd96) |
| 2 | What is the average screen-load time for each major screen? | 1 | Identifies the screens that undermine responsiveness, separating the application's own loading time from the time the backend takes to respond. | Visualization only | Victoria | ![Image](https://github.com/user-attachments/assets/d6783893-50c5-49f2-bbe3-ce70ad65fdb5) |
| 3 | How many times per week does a user open a task detail and closes it without updating its progress? | 2 | A high rate indicates that the progress update flow is ineffective, which suggests it should be simplified so that the group obtains a clearer view of the work completed. | Visualization only | Shaiel | ![Image](https://github.com/user-attachments/assets/0e22180b-797a-4c2d-8897-0b388e253c8e) |
| 4 | How long it takes for users to complete a task after first opening? | 3 | Indicates whether the reminders are as effective as expected, or whether their wording and timing require adjustment to encourage users to finish sooner. | Visualization only | Diego | ![Image](https://github.com/user-attachments/assets/fc4f7b93-2403-47e4-945c-3ad687459881) |
| 5 | Which upcoming tasks does the user have due in the next week? | 2 | Enables the application to remind users before they fall behind, so that they meet their deadlines and complete their work as planned. | Implemented in view "All tasks" | Cristian | ![Image](https://github.com/user-attachments/assets/5f060c35-c697-432c-8e22-bc942bb28dc5) |
| 6 | How many days have passed since the user recorded their progress on their tasks on the app? | 2 | Shows how often users record the progress of their tasks, and whether a reminder is needed to encourage them to keep tracking it. | Visualization only | Shaiel | ![Image](https://github.com/user-attachments/assets/45722c7c-85ee-44cf-a2f2-ecda483209cc) |
| 7 | Which task-management features are most frequently used in projects with a high number of completed tasks? | * | Helps identify which tools best support task management and collaboration in the most active projects. Aggregated insights can also help universities and edtech companies understand which digital tools are associated with more active project management. | Visualization only | Cristian | ![Image](https://github.com/user-attachments/assets/c141bd78-41ae-4d4b-a43e-03c11dae88aa) |
| 8 | How many loads take longer than three seconds per screen? | 1 | Complements the average screen-load question by counting the slow loads that exceed the three second threshold, which shows how often users actually wait instead of how long a screen takes on average. | Visualization only | Diego | ![Image](https://github.com/user-attachments/assets/d1c81ca7-3a45-4d06-b5cf-8909cad1b2b5) |
| 9 | How often does a user reopen the same task 3 or more times in a day without completing it? | 2 | A high rate shows that the task detail is not giving the user what they need to make progress, so the flow should be reviewed to help them close the task instead of returning to it. | Visualization only | Diego | ![Image](https://github.com/user-attachments/assets/45c75b4e-e35c-4ef5-b464-eebfe807862a) |
| 10 | How long do users spend in a specific feature before abandoning it? | 3 | Shows where users lose interest or get stuck, so the features with the shortest sessions can be reviewed and improved to keep users engaged. | Implemented in Create, Edit, View views | Valeria |![Image](https://github.com/user-attachments/assets/64b6fc09-f8d8-4b35-a2cc-9fa7eb6c4c1d) |
| 11 | Which features are opened frequently but rarely used afterward? | 3 | Identifies the features that attract attention but do not deliver value, which helps decide where to simplify the flow or remove it. | Implemented in Create, Edit, View views | Valeria | ![Image](https://github.com/user-attachments/assets/93913610-c9df-47ae-a27b-013d03fc9aea)|
| 12 | Which features have an average session time under 5 seconds? | 3 | Points to the features that users leave almost immediately, which suggests that their entry point or purpose is not clear enough. | Visualization only | Victoria | ![Image](https://github.com/user-attachments/assets/4ac2979f-ac2e-451d-b87d-27c2ed4a9f90)|
| 13 | What are the time periods with the highest concentration of task updates on the platform? | * | Reveals when users are most active, which helps schedule notifications, reminders and maintenance outside the hours with the highest load. | Visualization only | Manuela | ![Image](https://github.com/user-attachments/assets/f4c64ce9-f796-4891-8f7e-bebfbeabbdd2) |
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
| **Next task recommendation** | Home | Recommends the one pending task the user should work on next, prioritising overdue, due today, due tomorrow, priority and needs-help tasks within a 14-day horizon, and explains the reason. | Smart Feature | Valeria & Cristian | Diego & Shaiel |
| **Shake to reset forms** | Sign in, sign up, create group, edit group, create project, create task, edit task| Allows the user to shake the device to trigger a confirmation dialog before clearing all form fields. If confirmed, the form is reset; otherwise, the entered information is preserved. | Sensor-Based Functionality | Valeria & Victoria | Shaiel & Manuela |
| **Notification of pending tasks based on saved hour preference** | Notifications drawer| Based on a saved hour preference by the user, the app notifies them of their pending tasks for the day. | Context-Aware Functionality | Valeria & Victoria | Diego & Manuela |
---

## Eventual Connectivity

### Authentication

#### Email and password sign-in while offline

- **Eventual connectivity scenario:** The user submits the sign-in form with no connection and the request cannot reach Firebase.
- **Anti-patterns avoided:** Blocked Application (partially blocked), Stuck Progress Notification, Non-informative Message (message with exception trace).
- **How the system responds:** It checks connectivity first, blocks the submit button and asks the user to reconnect before trying again.
- **Strategies used:**
  - Flutter: The sign-in screen watches the connectivity provider and shows the global banner. While there is no connection the Sign In button is disabled, so no request is sent to Firebase. If a request still fails because the connection is lost, the app turns the error into a short message asking the user to check the connection, instead of the raw exception, and the loading indicator is cleared so the form stays usable.
  - Kotlin: SignInScreen reads the connection from the shared ConnectivityObserver and disables both sign-in buttons while it is offline, keeping the form editable. A failed request goes through toUserMessage, which maps Firebase errors to short messages and clears the spinner in the failure branch.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="auth-signin-offline" src="images/sprint3/ec/auth-signin-offline.png" />

  - Flutter:

    <img width="30%" alt="auth-signin-offline-flutter" src="https://github.com/user-attachments/assets/35dc38a8-18a0-49c9-8d1a-01532c29e7c3" />


#### Google sign-in while offline or hanging

- **Eventual connectivity scenario:** The user taps Google sign-in without a connection or the external flow never returns.
- **Anti-patterns avoided:** Redirection without Connectivity Check, Stuck Progress Notification.
- **How the system responds:** It checks connectivity before opening the Google UI and applies a timeout that closes the modal.
- **Strategies used:**
  - Flutter: The Google button is disabled while there is no connection, and the global banner explains why, so the Google window is never opened offline. Once online, asking Google for the account waits up to 60 seconds, because the user needs time to choose the account, and the call to Firebase with that credential waits up to 20 seconds. If a limit is reached, the loading state is cleared and a short message under the form says that sign in took too long, instead of leaving the spinner or showing an exception.
  - Kotlin: requestGoogleIdToken wraps the CredentialManager flow in withTimeout, so a flow that never returns is cancelled and surfaced as a timeout message instead of leaving the loading state on screen.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="auth-google-timeout" src="images/sprint3/ec/auth-google-timeout.png" />

  - Flutter:

    <img width="30%" alt="auth-google-offline-flutter" src="https://github.com/user-attachments/assets/72656059-fa46-46ab-b394-c67b2e4ac07d" />


#### Cold start offline without cached data

- **Eventual connectivity scenario:** The app opens with no connection and no locally stored data to fall back on.
- **Anti-patterns avoided:** Lost Content (lost text), Non-informative Message (message with exception trace), Blocked Application.
- **How the system responds:** Home shows an explicit offline state with the last known greeting and a dash in place of the counters, instead of an empty screen or a raw error.
- **Strategies used:**
  - Flutter: 
  - Kotlin: FirebaseAuth restores the persisted account at launch, so the app opens on Home. Until the first request succeeds the counters have no data and render a dash, and NetworkFirstCache has no metadata yet, so the banner shows no sync time.
- **Evidence screenshots:**
  - Kotlin:
    
    <img width="30%" alt="cold-start-home-offline" src="images/sprint3/ec/cold-start-home-offline.png" />

  - Flutter:

    <p>
    <img width="30%" alt="cold-start-home-flutter" src="https://github.com/user-attachments/assets/8e94abe5-da0e-4dd4-a853-ed81226d2399" />
    <img width="30%" alt="cold-start-calendar-flutter" src="https://github.com/user-attachments/assets/b670ac1b-70e8-4be0-8f1d-e7ea3d931873" />
    </p>


#### Home offline with cached data

- **Eventual connectivity scenario:** The user opens Home with no connection after having loaded it before.
- **Anti-patterns avoided:** Lost Content (lost text, blank image), Blocked Application.
- **How the system responds:** It shows the last known user, tasks and notifications, and the banner keeps the time of the last successful sync.
- **Strategies used:**
  - Flutter: Home asks the network for the user's tasks and notifications with a 10 second limit and saves them in Drift. When the request fails or there is no connection, it reads the saved copy, so the counters, the upcoming tasks and the recent activity are still shown. The greeting uses the user that Firebase keeps on the device. The global banner shows the time of the last connection ("Last synced at 00:11"), and Home refreshes by itself when the connection returns.
  - Kotlin: Each call in HomeViewModel resolves on its own, so one failure does not blank the others. User and notifications come from the profile and notifications JSON caches, tasks come from Room through NetworkFirstCache, the greeting falls back to UserCache, and RefreshOnReconnect reloads once.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="home-offline" src="images/sprint3/ec/home-offline.png" />

  - Flutter:

    <img width="30%" alt="home-offline-flutter" src="https://github.com/user-attachments/assets/83ce2cad-d293-4a02-a1e2-2233a5cdd4fc" />



#### Tasks screen offline

- **Eventual connectivity scenario:** The user opens Tasks or switches groups with no connection.
- **Anti-patterns avoided:** Lost Content (lost text), Non-informative Message (inconsistent message).
- **How the system responds:** It keeps the lists already loaded for the current group and hides the actions that need the network.
- **Strategies used:**
  - Flutter: Tasks reads the network first and saves the answer in Drift. When the request fails or there is no connection, it reads the saved groups and tasks and shows the same "No internet connection" banner used in the other views. The groups are kept in the order of the backend, and a table remembers which groups were loaded, so the drawer marks the ones never loaded as "Not available offline" and does not let the user open them. Switching to one of them keeps the list on screen.
  - Kotlin: getGroupTasksCached and getOwnTasksCached read through NetworkFirstCache, which writes each response to Room and returns a Stale result on IOException. TasksViewModel also merges PendingTaskStore into the list, marks the queued rows and disables the actions that need the server.
- **Evidence screenshots:**
  - Kotlin:

   <p>
   <img width="30%" alt="tasks-offline" src="images/sprint3/ec/tasks-offline.png" />
   <img width="30%" alt="pending-task-detail" src="images/sprint3/ec/pending-task-detail.png" />
   </p>

  - Flutter:

    <p>
    <img width="30%" alt="edit-group-disabled-flutter" src="https://github.com/user-attachments/assets/a8ce9750-58c7-480a-8434-fc36fec89744" />
    <img width="30%" alt="drawer-new-group-offline-flutter" src="https://github.com/user-attachments/assets/8fc841dc-18b4-4a2a-a0b8-51513904ec6f" />
    </p>



#### Task detail offline

- **Eventual connectivity scenario:** The user opens a task detail with no connection.
- **Anti-patterns avoided:** Lost Content (lost text, blank image), Lost Functionality, Stuck Progress Notification.
- **How the system responds:** It shows the cached task and a photo placeholder, and disables network actions with an explanation.
- **Strategies used:**
  - Flutter: The task is rebuilt from the Drift row, which now stores the owner, assignees, project, related tasks and the photo flag. The photo is replaced by a placeholder that says it is not available offline, and the edit buttons, the reminder switch and the actions menu are disabled. Tapping an action shows the same message, "No connection. Reconnect to ...".
  - Kotlin: ViewTaskViewModel reads the task through Room, which falls back to the cached row on IOException, and getTaskPhoto reads EvidenceCache when the request fails. The FAB and the edit buttons are gated by isOffline or a negative, still queued id.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="task-detail-offline" src="images/sprint3/ec/task-detail-offline.png" />

  - Flutter:

    <img width="30%" alt="task-detail-offline-flutter" src="https://github.com/user-attachments/assets/ef31ac67-789e-4463-a7fa-b583e716538b" />



#### Calendar offline

- **Eventual connectivity scenario:** The user opens the calendar or moves to another date with no connection.
- **Anti-patterns avoided:** Lost Content (lost text), Non-informative Message (inconsistent message).
- **How the system responds:** It serves the cached range and shows a message for dates that were never loaded.
- **Strategies used:**
  - Flutter:
  - Kotlin: fetchTasksAround calls getAllTasksCached for the visible window and only expands the persisted calendar_window when the result is Fresh. A Stale result leaves the range untouched and sets dayNotLoaded for any date outside it.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="calendar-not-loaded" src="images/sprint3/ec/calendar-not-loaded.png" />

  - Flutter:
    
    <img width="30%" alt="calendar-offline-flutter" src="https://github.com/user-attachments/assets/5dca10f0-f6ee-43ab-87ce-8276035aec60" />


#### Project detail offline

- **Eventual connectivity scenario:** The user opens a project detail with no connection.
- **Anti-patterns avoided:** Lost Content (lost text), Non-informative Message (inconsistent message).
- **How the system responds:** It shows the cached project and tasks and marks the pace prediction as unavailable offline.
- **Strategies used:**
  - Flutter: Project information and its associated tasks are stored locally in Drift after they have been loaded from the backend. When the user opens a project without an internet connection, the application can retrieve the cached project and task information instead of relying exclusively on a network request. If the project has not been cached previously, its information cannot be retrieved offline. The pace prediction is not available without a successful backend response, so the screen must indicate that it cannot be displayed while offline.
  - Kotlin: ProjectDetailViewModel reads the project from Room and the tasks from the cache, while the deadline prediction request is skipped when it fails. The screen renders a caption when the prediction is null and the device is offline.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="project-offline" src="images/sprint3/ec/project-offline.png" />

  - Flutter:

    <img width="30%" alt="project-offline-flutter" src="https://github.com/user-attachments/assets/ae7cd9da-6919-4f99-ba7d-afb9481a0daa" />

#### Groups and group detail offline

- **Eventual connectivity scenario:** The user opens the groups list or a group detail with no connection.
- **Anti-patterns avoided:** Lost Content (lost text), Lost Functionality.
- **How the system responds:** It shows the cached groups, members and projects, and disables the edit actions.
- **Strategies used:**
  - Flutter: The Groups and Group Detail screens use Drift to retrieve previously loaded group information. The local cache includes the group list, the groups that have been loaded, and the associated project information. This allows users to access previously retrieved groups and their details while offline. Actions that require communication with the backend, such as creating, editing or leaving a group, are blocked while there is no connection. If a group has not been loaded previously, it cannot be opened from the offline list.
  - Kotlin: GroupRepository reads groups, members and related projects through NetworkFirstCache, and the group screens derive enabled from rememberIsOnline, so create, edit and leave cannot reach the API while offline.
- **Evidence screenshots:**
  - Kotlin:

    <p>
    <img width="30%" alt="groups-offline" src="images/sprint3/ec/groups-offline.png" />
    <img width="30%" alt="group-detail-offline" src="images/sprint3/ec/group-detail-offline.png" />
    </p>

  - Flutter:
    
    <p>
    <img width="30%" alt="groups-offline-flutter" src="https://github.com/user-attachments/assets/533e5117-48f7-48df-9b3f-ec2a22e60fc3" />
    <img width="30%" alt="group-detail-offline-flutter" src="https://github.com/user-attachments/assets/c9ed7e60-03ee-40cf-b44d-7874e315b04e" />
    </p>



#### Notifications feed offline

- **Eventual connectivity scenario:** The user opens the notifications feed with no connection.
- **Anti-patterns avoided:** Lost Content (lost text), Blocked Application.
- **How the system responds:** It shows the last known notifications with an offline indicator and refreshes on reconnect.
- **Strategies used:**
  - Flutter: Notifications are read from the network first and saved in Drift. Offline, the screen shows the saved list with the global banner, and the delete buttons are disabled because deleting needs the Backend. Deleting a notification online also removes it from the saved copy, so it does not come back offline. When nothing was saved, the screen says "You're offline. Reconnect to load your notifications." with a retry button, instead of an exception.
  - Kotlin: NotificationRepository is network-first with a NotificationsCache JSON file. When the request fails it returns the stored list, and an empty file is treated as a miss so the screen never fabricates an empty feed.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="notifications-offline" src="images/sprint3/ec/notifications-offline.png" />

  - Flutter:

    <img width="30%" alt="notifications-offline-flutter" src="https://github.com/user-attachments/assets/7065fef1-c8ae-4cc3-b8ce-aaffaaedf6fa" />




#### Profile information offline

- **Eventual connectivity scenario:** The user opens profile information with no connection.
- **Anti-patterns avoided:** Lost Content (lost text).
- **How the system responds:** It shows the cached profile or a clear message when nothing was stored.
- **Strategies used:**
  - Flutter: The profile comes from the user that Firebase Auth keeps on the device, so the name, last name and email are filled without a request. The screen shows the global banner and, when there is nothing stored, a message saying the profile is not available offline yet instead of empty fields.
  - Kotlin: UserRepository stores the current user in ProfileCache and reads it back on IOException, so ProfileInformationViewModel keeps the name and email without a request. When no file exists, loaded stays false and the screen explains the profile is not available offline.
- **Evidence screenshots:**
  - Kotlin:

    <p>
    <img width="30%" alt="profile-info-offline" src="images/sprint3/ec/profile-info-offline.png" />
    <img width="30%" alt="profile-offline" src="images/sprint3/ec/profile-offline.png" />
    </p>

  - Flutter:

    <img width="30%" alt="profile-info-offline-flutter" src="https://github.com/user-attachments/assets/2ba777e0-b69b-4cf5-b6da-432840eb3a48" />

#### Location reminders offline

- **Eventual connectivity scenario:** The user opens location reminders with no connection.
- **Anti-patterns avoided:** Lost Content (blank map, blurred map), Lost Functionality.
- **How the system responds:** It replaces the map with a short message and disables saving until the connection returns.
- **Strategies used:**
  - Flutter: The saved place is cached in Drift when it is loaded, and read from there when there is no connection. A message over the map says it is unavailable offline and shows the coordinates, but the map can still be used. Saving is allowed: the place is stored on the device, queued in Hive, and shown as "Waiting to sync" until the connection returns. The local arrival reminder is enabled at once, since it does not need the network.
  - Kotlin: LocationMap is only composed when rememberIsOnline reports true. Offline the screen renders a placeholder instead, keeps the radius field editable and disables Save location.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="location-offline" src="images/sprint3/ec/location-offline.png" />

  - Flutter:

    <p>
    <img width="30%" alt="location-offline-flutter" src="https://github.com/user-attachments/assets/7ce3a22e-8708-468d-8b30-1d4c5bd2309d" />
    <img width="30%" alt="location-save-offline-flutter" src="https://github.com/user-attachments/assets/15972766-ad80-4108-a71d-bd386ac1a7b5" />
    </p>


#### Creating a task offline

- **Eventual connectivity scenario:** The user tries to save a new task with no connection.
- **Anti-patterns avoided:** Lost Content (user content), Non-existent Result Notification (no notification of the problem when performing an action), Stuck Progress Notification.
- **How the system responds:** The system queues up the task to upload it to the backend when a connection is re-established.
- **Strategies used:**
  - Flutter: The form opens offline with the groups, projects and tasks saved in Drift. When the task is saved without connection it goes to a queue in Hive, the photo is copied to the app folder, and a notice says it was saved on this device. The task appears inside its group list as "Waiting to upload", with a button to discard it. It is sent oldest first when the connection returns, with a waiting time that grows after each failure. The task is created first and its photo after, so a failed photo never creates the task twice, and after an unclear failure the app checks if the task already exists before trying again.
  - Kotlin: createTask catches IOException, writes the request and the evidence bytes to PendingTaskStore (a JSON file plus photos under filesDir) and returns a task with a negative id. PendingTaskStore schedules PendingTaskWorker under a connected constraint, so the job posts the request and the photo when the network returns.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="tasks-offline" src="images/sprint3/ec/tasks-offline.png" />

  - Flutter:

    <p>
    <img width="30%" alt="create-task-form-offline-flutter" src="https://github.com/user-attachments/assets/e03a372d-a02a-4fe0-90ef-2efced6cc2ff" />
    <img width="30%" alt="create-task-offline-flutter" src="https://github.com/user-attachments/assets/2b610691-5dda-4e87-9819-804693895c7b" />
    </p>
    

#### Editing a task, its status or a reminder offline

- **Eventual connectivity scenario:** The user changes a task, its status or a reminder with no connection.
- **Anti-patterns avoided:** Non-existent Result Notification (no notification of the problem when performing an action), Stuck Progress Notification.
- **How the system responds:** It blocks the change, keeps the previous state and asks the user to reconnect before retrying.
- **Strategies used:**
  - Flutter: These changes are not queued, because they depend on the current state of the server and could overwrite what another member changed. The actions are disabled, the task keeps its previous values and a message asks the user to reconnect. Opening the edit form offline shows the same message.
  - Kotlin: onEditTask derives the enabled state from rememberIsOnline and the fields keep the loaded values. For a queued task it writes the updated request to PendingTaskStore instead of calling the API.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="edit-task-offline" src="images/sprint3/ec/edit-task-offline.png" />

  - Flutter:

    <img width="30%" alt="edit-task-offline-flutter" src="https://github.com/user-attachments/assets/ba066768-57b9-4dd6-be51-096138ef948d" />


#### Deleting a task offline

- **Eventual connectivity scenario:** The user tries to delete a task with no connection.
- **Anti-patterns avoided:** Non-existent Result Notification (no notification of the problem when performing an action), Unclear Behavior (random actions).
- **How the system responds:** It hides the actions menu while offline, so a delete cannot be triggered and the task stays visible.
- **Strategies used:**
  - Flutter: The delete is cancelled before any request is sent. The task stays visible and the message "No connection. Reconnect to delete this task." is shown.
  - Kotlin: The actions menu is not composed while offline, so onDeleteTask is unreachable and the task remains in the list.
- **Evidence screenshots:**
  - Kotlin:

    <img width="30%" alt="task-detail-offline" src="images/sprint3/ec/task-detail-offline.png" />

  - Flutter:

    <img width="30%" alt="delete-task-offline-flutter" src="https://github.com/user-attachments/assets/4e6d6182-b7a7-4d79-b7d1-226f67a9224b" />

   

#### Creating or editing a group offline

- **Eventual connectivity scenario:** The user tries to save a group or change its members with no connection.
- **Anti-patterns avoided:** Lost Content (user content), Non-informative Message (generic message), Non-existent Result Notification (no notification of the problem when performing an action).
- **How the system responds:** It blocks the submission, keeps the form and member selection intact, and asks the user to reconnect.
- **Strategies used:**
  - Flutter: The application checks the connectivity state before submitting group creation or editing requests. When the device is offline, the operation is blocked instead of being sent to the backend. The form and the selected members remain in the screen, allowing the user to preserve their input and retry after reconnecting. The application displays a message explaining that an internet connection is required to complete the operation.
  - Kotlin: CreateGroup and EditGroup derive enabled from rememberIsOnline. The edit entry in Tasks and the leave action in group detail are disabled, while the member selection stays in the ViewModel state.
- **Evidence screenshots:**
  - Kotlin:
    
    <img width="30%" alt="create-group-offline" src="images/sprint3/ec/create-group-offline.png" />

  - Flutter:

    <p>
    <img width="30%" alt="create-group-offline-flutter" src="https://github.com/user-attachments/assets/f39bb6b6-26ad-499f-8ab6-65b09379c54c" />
    <img width="30%" alt="create-group-offline-button-flutter" src="https://github.com/user-attachments/assets/16fa177c-be7f-4da2-8b5f-03d0dac9d831" />
    </p>

#### Connection recovered

- **Eventual connectivity scenario:** The connection returns after an offline period or a failed action.
- **Anti-patterns avoided:** Unavailable Functionality after Connection Recovery, Unexpected Result from Background Process.
- **How the system responds:** It dismisses the offline indicator and refreshes the visible screen once, without duplicating actions.
- **Strategies used:**
  - Flutter: When the connection returns, the app sends the queue of pending work once, oldest first, and then refreshes the screens that show tasks and the saved place. Home also refreshes by itself, and the banner and the "Waiting to sync" label disappear. The "Up next" card is refreshed too.
  - Kotlin: RefreshOnReconnect watches the shared ConnectivityObserver and calls the loader only on the false to true transition, so the screen refreshes once. AppTopBar recomputes the avatar initial from UserCache in the same pass.
- **Evidence screenshots:**
  - Kotlin:

    <p>
    <img width="30%" alt="recovered-before" src="images/sprint3/ec/recovered-before.png" />
    <img width="30%" alt="recovered-after" src="images/sprint3/ec/recovered-after.png" />
    </p>

  - Flutter:

    <p>
    <img width="30%" alt="recovered-before-flutter" src="https://github.com/user-attachments/assets/3072caf0-6376-41d4-9384-c1846554db49" />
    <img width="30%" alt="recovered-after-flutter" src="https://github.com/user-attachments/assets/983fbf2b-de27-415c-99e1-54b53a757e6b" />
    </p>


#### Signing out while offline

- **Eventual connectivity scenario:** The user signs out without a connection.
- **Anti-patterns avoided:** None of the listed anti-patterns applies directly; this is a privacy requirement.
- **How the system responds:** It clears cached data, local drafts and the registered geofence so the next user starts clean.
- **Strategies used:**
  - Flutter: Signing out empties every Drift table, the queue of pending work and the photos copied for it, so the next user starts clean. If something is still waiting to upload, the app asks for confirmation and says how many changes would be discarded.
  - Kotlin: onSignOut cancels the reminder worker and clears ScheduledReminderStore, GeofenceManager, LastSync, UserCache, EvidenceCache and PendingTaskStore, then clearCachedData deletes the Room rows and the cache metadata for the current uid.
- **Evidence screenshots:**
  - Kotlin:

    <p>
    <img width="30%" alt="signout-offline" src="images/sprint3/ec/signout-offline.png" />
    <img width="30%" alt="signed-out" src="images/sprint3/ec/signed-out.png" />
    </p>

  - Flutter:

    <p>
    <img width="30%" alt="signout-offline-flutter" src="https://github.com/user-attachments/assets/2d38d50d-6983-4d70-a2a7-e2e18f4ad2ca" />
    <img width="30%" alt="signed-out-flutter" src="https://github.com/user-attachments/assets/4f5ed54a-3613-4e3f-9507-d877c762b21b" />
    </p>


#### Backend unavailable versus device offline

- **Eventual connectivity scenario:** The device is connected but the backend does not answer or returns a server error.
- **Anti-patterns avoided:** Non-informative Message (generic message).
- **How the system responds:** It reports the service as unavailable instead of blaming the connection.
- **Strategies used:**
  - Flutter: The repositories report two different errors, no connection and service not responding. When the device is online but the Backend fails or does not answer, the offline banner stays hidden. Home keeps the saved information and shows "The service is unavailable right now. Try again later." with a Retry button, and Tasks keeps the saved list. A rejection of the Backend (4xx) is not retried: the queued item is marked as failed and the user can retry or discard it.
  - Kotlin: toUserMessage maps HttpException to its own copy, and NetworkFirstCache only falls back to Room on IOException, so a 500 reaches the screen as an error while the offline banner stays hidden.
- **Evidence screenshots:**
  - Kotlin:

    <p>
    <img width="30%" alt="backend-500-home" src="images/sprint3/ec/backend-500-home.png" />
    <img width="30%" alt="backend-500-tasks" src="images/sprint3/ec/backend-500-tasks.png" />
    </p>

  - Flutter:

    <p>
    <img width="30%" alt="backend-500-home-flutter" src="https://github.com/user-attachments/assets/936571d3-14aa-4e51-be4e-1e641ce0b14b" />
    <img width="30%" alt="backend-500-tasks-flutter" src="https://github.com/user-attachments/assets/a12f70dc-dbd3-470d-bfe5-67f397fe2a2a" />
    </p>



## Local Storage

### Kotlin

#### Strategy 1: Room database for the cached entities

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/0ed82719-1474-4183-a6a2-614dba2126c8" />


Juggle keeps a local copy of every group, project and task that has been loaded in a Room database. Each resource has its own entity, DAO and mapper, and every row is keyed by the user id plus the resource id, so two accounts on the same device never read each other's data. Writes happen inside the same transaction that records the sync time, and the DAOs replace data per scope, so refreshing one group does not touch the rest of the cache. Room was chosen over plain files because the lists are queried by user, group, project and date, and doing that against a table is simpler and faster than filtering a file in memory. Signing out deletes the user's rows.

#### Strategy 2: SharedPreferences for the small user state

<img width="90%" alt="image" src="https://github.com/user-attachments/assets/1c4130d4-0cff-43d9-9aac-54c6c74e4c15" />

The values that are small, read on every start and never shared between accounts live in SharedPreferences. That covers the daily reminder settings, the timestamp the banner shows as the last sync, the calendar window that was already loaded and the cached first name used by the greeting and the avatar. They are plain key-value pairs, so reading them costs nothing at startup, and they survive the process being killed, which is exactly what a cold start offline needs. Keeping them out of Room avoids a table and a migration for a handful of values that never grow.

#### Strategy 3: Files for photos and queued work

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/bb065576-0ab5-4e34-9e10-2b19226c5524" />

Two things do not fit a table, image bytes and a request that has not reached the server yet. Evidence photos are stored as one file per task under filesDir/evidence, and operations created offline are kept as a small JSON list in filesDir/pending_tasks.json, with their photos in a folder next to it. The JSON is written with kotlinx.serialization, which the project already uses, so there is no new format to maintain. Files are removed when the work completes or the task is deleted, and the whole set is deleted on sign out, so the next account starts clean.

### Flutter

#### Strategy 1: Drift as a relational database for cached application data

<img width="700" alt="WhatsApp Image 2026-10-31 at 2 28 48 AM" src="https://github.com/user-attachments/assets/3e3bd080-215c-47da-a76c-1f4e2b76f7ae" />
<img width="361" alt="image" src="https://github.com/user-attachments/assets/a729d630-aaaa-45c2-8381-2f709f3f57bc" />

Juggle uses Drift, a SQL-based local database, to store structured application data retrieved from the backend, including groups, projects and tasks. These entities are stored locally in relational tables, allowing the application to retrieve previously loaded information without having to request it from the server every time. This is particularly useful when displaying group and project information, as well as task lists associated with them.

Drift was chosen because these resources have relationships and need to be retrieved according to different criteria. Unlike a simple key-value store, a relational database supports structured queries and makes it easier to work with related entities. Its generated database code also provides type-safe access to stored data, reducing errors when reading and updating records. This approach provides a persistent local data layer that supports access to previously retrieved information when the device temporarily loses connectivity.

#### Strategy 2: SharedPreferences for user settings and lightweight application state

<img width="700" alt="WhatsApp Image 2026-10-31 at 2 37 27 AM" src="https://github.com/user-attachments/assets/16634718-6a8e-4842-b479-9871b6c3c9a5" />
<img width="361" height="178" alt="image" src="https://github.com/user-attachments/assets/d1321a66-249f-46c8-81f4-280ff51149d6" />

Juggle uses SharedPreferences to persist small user preferences that do not require a relational database. Specifically, it stores the daily reminder configuration through two key-value pairs: daily_reminders_enabled, which indicates whether daily reminders are enabled, and daily_reminder_time, which stores the selected reminder time. When the user disables daily reminders, the application updates the corresponding boolean preference and removes the stored reminder time, since it is no longer needed. These values remain available across application restarts, allowing Juggle to restore the user's reminder configuration without requiring them to set it up again.

SharedPreferences was chosen because these settings are small, independent values that do not require relationships or complex queries. A lightweight key-value store is sufficient for retrieving and updating them, avoiding unnecessary database tables and keeping frequently accessed preferences separate from the application's structured data.

#### Strategy 3: Hive for the queue of pending work

<img width="700" alt="WhatsApp Image 2026-10-31 at 2 30 58 AM" src="https://github.com/user-attachments/assets/bf055aa9-4a96-4cd7-9592-92847f96b624" />

Juggle uses Hive, a key-value store, to keep the work the user did without connection until it can be sent. Each pending item, a task or a saved place, is stored as JSON under its own id, with the number of attempts, the time of the next attempt and its state. This is all the queue needs, so no schema or generated adapter is required. Hive was chosen over the Drift database because the Drift cache is deleted when the schema changes and when the user signs out, while a pending item is content that does not exist on the server yet. Items are removed as soon as they are uploaded, and signing out asks for confirmation if something is still waiting.

---

## Multi-threading and Concurrency

### Kotlin

#### Strategy 1: The use of a worker thread to send a telemetry request
<img width="852" height="414" alt="image" src="https://github.com/user-attachments/assets/41c1f01c-8d51-456b-9f24-3575c95375f9" />
<img width="574" height="183" alt="image" src="https://github.com/user-attachments/assets/cf61b9c1-04b0-4106-acae-08eb98316448" />

TelemetryReporter owns a CoroutineScope(SupervisorJob() + Dispatchers.IO) and launches every telemetry request there. reportScreenLoad and reportTaskDetailSession return immediately after starting the request, so the coroutine that loads a screen never waits for analytics and the main thread only paints the UI. The SupervisorJob keeps one failed report from cancelling the others, and runCatching prevents a telemetry exception from reaching the screen. Because the work is fire and forget, losing a report when the process dies is acceptable, because the app's functionality does not depend on telemetry.

#### Strategy 2: Parallel loading of independent API calls
##### Before:
<img width="758" height="196" alt="image" src="https://github.com/user-attachments/assets/a22ef93c-20ce-4b22-b962-acdfc1a079d0" />

##### After:
<img width="697" height="140" alt="image" src="https://github.com/user-attachments/assets/556fb064-eb60-40b1-873b-3242e0542130" />

When a screen needs several independent resources, the ViewModel starts them together inside viewModelScope.launch and combines the results with await(). Home loads the current user, the upcoming tasks, the notifications and the groups concurrently. For example, the project detail loads the project, its tasks and the pace prediction, edit task loads the groups, projects, related tasks and evidence after the task itself. That way, the screen only waits for the slowest response instead of the sum.

#### Strategy 3: Use of a worker thread for image decoding

<img width="766" height="281" alt="image" src="https://github.com/user-attachments/assets/3178b33d-6960-4d25-974d-e6fcf62ad3a5" />

Evidence photos come from the camera at full resolution, so decoding one on the main thread would take too long and make the UI unresposive. Both previews (EvidencesField and EvidenceView) use produceState<ImageBitmap> and call decodeEvidencePreview, which decodes inside withContext(Dispatchers.Default), the CPU-bound pool, keeping the UI responsive. ImageDecoder also applies the EXIF orientation, and setTargetSampleSize(previewSampleSize(...)) caps the longest side at 1080 px, so it decodes a compressed preview instead of the whole size image, saving time and memory.

### Flutter

#### Strategy 1: Background processing of task photos using an isolate

<img width="431" height="274" alt="image" src="https://github.com/user-attachments/assets/e3abb78d-b68b-4cf5-90aa-33d5e41ff5dd" />
<img width="413" height="402" alt="image" src="https://github.com/user-attachments/assets/d2e3043a-a83c-444b-9982-b399cc0c9d0e" />

Juggle uses Flutter's compute() function to process task photos in a separate isolate before uploading them to the backend. Image processing operations, such as resizing and compression, can be computationally expensive and may affect the responsiveness of the user interface if executed on the main isolate. When uploadTaskPhoto() is called, the application uses compute(_processTaskPhoto, ...) to execute the image-processing function independently of the main isolate. The function resizes the image while preserving its aspect ratio, limits its longest dimension to 1600 pixels, and compresses it into JPEG format. Once processing is complete, the resulting file is uploaded through the task repository using Dio. 

This approach keeps CPU-intensive image processing away from the main UI isolate, reducing the risk of frame drops and maintaining a responsive interface while photos are prepared for upload. This strategy improves the user experience by separating computationally intensive work from UI operations without requiring the application to manage isolates manually.

#### Strategy 2: Parallel loading of independent requests

<img width="446" height="289" alt="image" src="https://github.com/user-attachments/assets/929a812c-3638-4119-a263-e13d3def5d3d" />
<img width="476" height="154" alt="image" src="https://github.com/user-attachments/assets/791a9905-a19e-4eb6-b66e-1171ba9bd1d7" />

Dart runs the code of an isolate on one thread, so this strategy is asynchronous work on the event loop. Several screens waited for requests that do not depend on each other. The repository now starts the own and group tasks together, and the task or task list together with the group names. Edit task loads the task and the groups first, and then the photo and the projects, and create task loads the projects and the candidate tasks together. The screen waits only for the slowest request instead of the sum. A small helper, waitBoth, wraps the combined wait of Dart 3 and rethrows the original error, because the combined wait hides it in another type and the app needs the original one to tell that the connection was lost.

The photo is loaded with a handler, catchError, so a failed photo returns an empty result and the task still opens. In the task detail the handler is used inside an async function with await, while the task is also saved in the cache.

Furthermore, the store of the queue emits its list every time the Hive box changes, and the sync service publishes its status through a broadcast stream. The screens listen to both with Riverpod providers, so the "Waiting to upload" and "Waiting to sync" labels, the retry button and the confirmation when signing out update by themselves, without polling.

#### Strategy 3: Reactive synchronization updates using Streams

<img width="281" height="104" alt="image" src="https://github.com/user-attachments/assets/4110080e-a1c1-455f-aa8a-d93f363cbb9d" />
<img width="366" height="176" alt="image" src="https://github.com/user-attachments/assets/03668570-80ef-4542-aec5-81d9877e46d4" />
<img width="386" height="370" alt="image" src="https://github.com/user-attachments/assets/533d4e8c-476c-43f6-8cd3-397cc06e452d" />

Juggle uses Dart Streams, specifically regular and broadcast streams, to communicate changes in the offline operation queue and synchronization process to the user interface. The Hive queue exposes a stream that emits an updated list whenever the contents of its box change, while the synchronization service uses a broadcast stream to publish its current synchronization status. These streams are consumed through Riverpod providers, allowing screens to listen for updates and react whenever new information is emitted.

This mechanism is used to keep the interface synchronized with pending offline operations. For example, the "Waiting to upload" and "Waiting to sync" labels update when operations are added, removed or synchronized. The retry button and the confirmation displayed when a user attempts to sign out while operations are still pending also respond to changes in the underlying state. 

Using Streams provides an event-driven approach in which the interface receives updates automatically instead of repeatedly checking the queue or synchronization status through polling. This keeps the user informed about background synchronization activity and ensures that the displayed state reflects the current status of pending operations.

---

## Caching

### Kotlin

#### Strategy 1: Online first with a Room fallback

NetworkFirstCache wraps every read of a cached resource. It calls the API first, writes the response to Room inside a transaction that also stamps cache_metadata, and returns the fresh data to the screen. If the call fails with an IOException, it reads the same scope from Room and returns it as stale together with the time of the last sync, so the list keeps its content instead of showing an error. HTTP errors are not swallowed, because a 500 or a 401 is a real answer from the server and the user should see it. Keeping the decision in one class means every resource follows the same order and no screen has to know about caching.

<img width="90%" alt="image" src="https://github.com/user-attachments/assets/ae4befc8-286b-4ecf-8266-57657d413788" />
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/20631617-2d13-4129-becf-49b604858770" />


#### Strategy 2: Per user and per scope keys with sync timestamps

Every cache entry is identified by three values, the user, the resource and the scope, so the same task list for two groups lives in different rows and a new account never sees the previous one. cache_metadata stores that key with the time of the last successful write, which is what the banner shows as the last sync. The same time tells a stale read apart from a miss, since a stale result with no metadata at all means nothing was ever stored for that scope. That is the only case where a screen shows the error card, and it is also what keeps an empty cached list from being reported as an error.

#### Strategy 3: Evidence photo cache with an LRU limit of 50 files

Task photos come from an authenticated endpoint that returns bytes, not a public URL, so they are cached as one file per task id under filesDir/evidence instead of using an image loading library. The cache holds at most fifty photos and evicts them in least recently used order, using each file's last modification time as the access marker and deleting the oldest file whenever a new one pushes the folder past the limit, the same policy the Flutter app applies to the same images. The repository asks the network first and only reads the file when the request fails, so a photo replaced by another member appears the next time the task is opened online while an offline open still shows the saved copy. Uploads and deletes keep the entry in sync, and signing out empties the folder.

<img width="753" height="179" alt="image" src="https://github.com/user-attachments/assets/c06eefc5-0716-42e3-9dc5-bdc57ee83337" />


<img width="30%" alt="evidence-cached" src="images/sprint3/ec/evidence-cached.png" />



### Flutter

#### Strategy 1: Persistent LRU (Least Recently Used) caching for task photos

<img width="274" height="260" alt="image" src="https://github.com/user-attachments/assets/397315f2-9376-4f9f-b4ce-4ed049a56f32" />
<img width="468" height="410" alt="image" src="https://github.com/user-attachments/assets/7dcd1df6-cac0-40af-91cc-744b5c3cf883" />

Juggle implements a persistent disk cache for task photos using path_provider. Each cached image is stored as a separate file associated with its task ID. The cache has a maximum capacity of 50 images and follows the Least Recently Used (LRU) eviction policy. The implementation uses each file's last-modified timestamp to track its access order. When getTaskPhoto() is called, the repository first checks whether the image exists in the local cache. If it does, the image bytes are returned and its timestamp is updated to the current time, marking it as the most recently used item. Otherwise, the image is downloaded from the backend and stored locally.

When the cache exceeds its capacity, the repository retrieves the cached files, sorts them by their last-modified timestamps in ascending order, and deletes the oldest ones first. This ensures that the least recently accessed images are evicted while frequently used images remain available. The task ID is used to identify each cached image, and the image is invalidated when a new photo is successfully uploaded or its task is deleted.

A disk-based implementation was chosen instead of an in-memory cache because task photos should remain available across app restarts. The limit of 50 images also helps control local storage usage, while the timestamp-based approach provides a simple way to implement LRU eviction without requiring an additional data structure or dependency. This strategy reduces repeated network requests, improves image-loading times, and allows previously downloaded photos to remain accessible when the device temporarily loses connectivity.

#### Strategy 2: In-memory LRU cache for place names

In the location picker, finding the name of a point needs the network and was repeated every time the pin moved or the picker was reopened. Juggle keeps the names in an LRU cache built on a LinkedHashMap. When an entry is used it moves to the end, and when the cache is full the first entry, the least recently used, is removed. The cache holds 64 entries, enough for the places a user compares in a session. Each entry lives for 7 days. The key is the coordinates rounded to 4 decimals, about 11 meters, so pins that are close share the same name. Empty or failed lookups are not saved, because a failure would stay as the answer, and two requests for the same place at the same time share one lookup. It is in memory and not on disk because a name is cheap to find again, so it is lost when the app restarts.


<img width="30%" alt="place-name-picker-flutter" src="https://github.com/user-attachments/assets/fdb8afd5-686d-4e99-955b-85329aa948ac" />

<img width="1083" height="111" alt="Captura de pantalla 2026-10-31 a la(s) 2 59 14 a m" src="https://github.com/user-attachments/assets/78739f2f-ffce-417b-840c-aace2b4bce9f" />

#### Strategy 3: Online first + Network falling back to cache

Juggle follows an online-first approach when loading groups, projects, and tasks. The application first attempts to retrieve the latest data from the backend. When the network request fails, it falls back to the data previously stored locally in the Drift database. This allows users to access information they have already loaded, even when the device is temporarily offline.

This strategy is used across the Groups screen, Group Detail screen, and Project Detail screen. For example, previously loaded groups and their associated projects, as well as project tasks, remain available when the application cannot reach the backend. When connectivity is restored, the application requests the data from the backend again, allowing the screens to retrieve updated information.

An online-first approach was chosen to prioritize up-to-date information while still providing access to previously retrieved data during network failures. Unlike the LRU caches used for task photos and place names, Drift stores structured application data that can be queried locally. This improves the application's resilience to connectivity issues without requiring users to reload all their data manually.

<p>
<img width="30%" alt="groups-offline-flutter" src="https://github.com/user-attachments/assets/63bbcbe5-a4f7-45ad-b203-933b30667255" />
<img width="30%" alt="project-offline-flutter" src="https://github.com/user-attachments/assets/c2c208c7-cb92-41ce-b272-2f017d1711fe" />
<img width="30%" alt="tasks-offline-flutter" src="https://github.com/user-attachments/assets/eab43de6-4210-4d9e-95c2-3dd602a5e07d" />
</p>

<img width="534" height="244" alt="Captura de pantalla 2026-10-31 a la(s) 3 04 02 a m" src="https://github.com/user-attachments/assets/bdd16669-c764-436c-b909-ab63a7673641" />


---



## Ethics Video

https://youtu.be/6Cntf7Ippfg

---

## Releases

### Kotlin
https://github.com/ISIS3510-Team12/Kotlin/releases/tag/Sprint-3
### Flutter
https://github.com/ISIS3510-Team12/Flutter/releases/tag/3
