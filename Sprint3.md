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
| **Next task recommendation** | Home | Recommends the one pending task the user should work on next, prioritising overdue, due today, due tomorrow, priority and needs-help tasks within a 14-day horizon, and explains the reason. | Smart Feature |  | Diego & Shaiel |
---

## Eventual Connectivity

### Authentication

#### Email and password sign-in while offline

- Eventual connectivity scenario: The user submits the sign-in form with no connection and the request cannot reach Firebase.
- Anti-patterns avoided: Blocked Application (partially blocked), Stuck Progress Notification, Non-informative Message (message with exception trace).
- How the system responds: It checks connectivity first, blocks the submit button and asks the user to reconnect before trying again.
- Strategies used:
  - Flutter:
  - Kotlin: The screen checks for a validated connection before enabling sign-in. If it's offline, it shows a short inline message and disables both sign-in buttons while leaving the form and back navigation usable. If connectivity drops during the request, the user sees a friendly network message instead of a raw error. The spinner is cleared on success or failure, and the buttons re-enable automatically when the connection returns.
- Evidence screenshots:
  - Kotlin: 
<img width="30%" alt="signin-email-password-offline" src="https://github.com/user-attachments/assets/fe0b2e49-fec2-4a5c-aae4-1fdc021e30dc" />


#### Google sign-in while offline or hanging

- Eventual connectivity scenario: The user taps Google sign-in without a connection or the external flow never returns.
- Anti-patterns avoided: Redirection without Connectivity Check, Stuck Progress Notification.
- How the system responds: It checks connectivity before opening the Google UI and applies a timeout that closes the modal.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

### Reading screens

#### Cold start offline without cached data

- Eventual connectivity scenario: The app opens with no connection and no locally stored data to fall back on.
- Anti-patterns avoided: Lost Content (lost text), Non-informative Message (message with exception trace), Blocked Application.
- How the system responds: Home shows an explicit offline state with a retry action instead of an empty screen or raw error.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Home offline with cached data

- Eventual connectivity scenario: The user opens Home with no connection after having loaded it before.
- Anti-patterns avoided: Lost Content (lost text, blank image), Blocked Application.
- How the system responds: It shows the last known user, tasks, notifications and groups from cache, labelled stale, and refreshes on reconnect.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Tasks screen offline

- Eventual connectivity scenario: The user opens Tasks or switches groups with no connection.
- Anti-patterns avoided: Lost Content (lost text), Non-informative Message (inconsistent message).
- How the system responds: It keeps the lists already loaded for the current group and names the groups that were never loaded.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Task detail offline

- Eventual connectivity scenario: The user opens a task detail with no connection.
- Anti-patterns avoided: Lost Content (lost text, blank image), Lost Functionality, Stuck Progress Notification.
- How the system responds: It shows the cached task and a photo placeholder, and disables network actions with an explanation.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Calendar offline

- Eventual connectivity scenario: The user opens the calendar or moves to another date with no connection.
- Anti-patterns avoided: Lost Content (lost text), Non-informative Message (inconsistent message).
- How the system responds: It serves the cached range and shows a message for dates that were never loaded.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Project detail offline

- Eventual connectivity scenario: The user opens a project detail with no connection.
- Anti-patterns avoided: Lost Content (lost text), Non-informative Message (inconsistent message).
- How the system responds: It shows the cached project and tasks and marks the pace prediction as unavailable offline.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Groups and group detail offline

- Eventual connectivity scenario: The user opens the groups list or a group detail with no connection.
- Anti-patterns avoided: Lost Content (lost text), Lost Functionality.
- How the system responds: It shows the cached groups, members and projects, and disables the edit actions.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Notifications feed offline

- Eventual connectivity scenario: The user opens the notifications feed with no connection.
- Anti-patterns avoided: Lost Content (lost text), Blocked Application.
- How the system responds: It shows the last known notifications with an offline indicator and refreshes on reconnect.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Profile information offline

- Eventual connectivity scenario: The user opens profile information with no connection.
- Anti-patterns avoided: Lost Content (lost text).
- How the system responds: It shows the cached profile or a clear message when nothing was stored.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Location reminders offline

- Eventual connectivity scenario: The user opens location reminders with no connection.
- Anti-patterns avoided: Lost Content (blank map, blurred map), Lost Functionality.
- How the system responds: It shows the saved location from cache, overlays a map message, and still allows saving the place.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

### Writes and user content (connection handling only)

#### Creating a task offline

- Eventual connectivity scenario: The user tries to save a new task with no connection.
- Anti-patterns avoided: Lost Content (user content), Non-existent Result Notification (no notification of the problem when performing an action), Stuck Progress Notification.
- How the system responds: The system queues up the task to upload it to the backend when a connection is re-established.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Editing a task, its status or a reminder offline

- Eventual connectivity scenario: The user changes a task, its status or a reminder with no connection.
- Anti-patterns avoided: Non-existent Result Notification (no notification of the problem when performing an action), Stuck Progress Notification.
- How the system responds: It blocks the change, keeps the previous state and asks the user to reconnect before retrying.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Deleting a task offline

- Eventual connectivity scenario: The user tries to delete a task with no connection.
- Anti-patterns avoided: Non-existent Result Notification (no notification of the problem when performing an action), Unclear Behavior (random actions).
- How the system responds: It cancels the deletion, keeps the task visible and asks the user to retry once connected.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Creating or editing a group offline

- Eventual connectivity scenario: The user tries to save a group or change its members with no connection.
- Anti-patterns avoided: Lost Content (user content), Non-informative Message (generic message), Non-existent Result Notification (no notification of the problem when performing an action).
- How the system responds: It blocks the submission, keeps the form and member selection intact, and asks the user to reconnect.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

### Connection handling

#### Connection lost while a request is in flight

- Eventual connectivity scenario: The connection drops while a request is running on any screen.
- Anti-patterns avoided: Stuck Progress Notification, Non-informative Message (message with exception trace), Blocked Application.
- How the system responds: It maps the failure to a human message, clears the loading state and offers a retry.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Connection recovered

- Eventual connectivity scenario: The connection returns after an offline period or a failed action.
- Anti-patterns avoided: Unavailable Functionality after Connection Recovery, Unexpected Result from Background Process.
- How the system responds: It dismisses the offline indicator and refreshes the visible screen once, without duplicating actions.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Signing out while offline

- Eventual connectivity scenario: The user signs out without a connection.
- Anti-patterns avoided: None of the listed anti-patterns applies directly; this is a privacy requirement.
- How the system responds: It clears cached data, local drafts and the registered geofence so the next user starts clean.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Repeated actions while offline

- Eventual connectivity scenario: The user taps a blocked action several times because nothing seems to happen.
- Anti-patterns avoided: Unexpected Result from Background Process, Unclear Behavior (unclear events sequence).
- How the system responds: It disables the action while offline and shows the same message instead of stacking requests.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

#### Backend unavailable versus device offline

- Eventual connectivity scenario: The device is connected but the backend does not answer or returns a server error.
- Anti-patterns avoided: Non-informative Message (generic message).
- How the system responds: It reports the service as unavailable and retries with backoff instead of blaming the connection.
- Strategies used:
  - Flutter:
  - Kotlin:
- Evidence screenshots:

---

## Local Storage

### Strategy

### Flutter

#### Strategy 1: Online first + Network falling back to cache



### Justification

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

When users upload task photos, the original images may be large and expensive to decode, resize, and encode. Performing this CPU-intensive work on the main isolate could delay UI rendering and make the application feel unresponsive. The TaskRepository uses Flutter's compute() function to execute _processTaskPhoto in a separate isolate. The function decodes the image, resizes it when necessary to limit its longest side to 1600 pixels, and encodes it in a supported format before the upload. This reduces the amount of image data that needs to be transferred to the backend and helps keep the interface responsive while the image is being processed.

The processing function runs independently of the main isolate, allowing the application to continue handling UI interactions while the image transformation takes place. Once processing finishes, the resulting file is uploaded to the backend using Dio. The temporary processing files are cleaned up afterward. This strategy is particularly useful when users select high-resolution camera photos, because image decoding and resizing can consume significant CPU time and memory. By moving this work to a separate isolate, Juggle reduces the risk of UI jank and improves the responsiveness of the photo-upload workflow.

---

## Caching

### Kotlin

### Strategy

### Justification

### Flutter

#### Strategy 1: Persistent local caching of task photos

#### Justification: 
Juggle implements a local disk cache for task photos to avoid downloading the same image from the backend every time it is requested. The cache uses the application's persistent support directory, accessed through path_provider, and stores each photo in a file associated with its task ID.

When getTaskPhoto() is called, the repository first checks whether a cached file exists. If the photo is available locally and can be read, its bytes are returned immediately without making a network request. If the photo is not cached, the repository downloads it from the backend and attempts to save the downloaded bytes for subsequent requests. The cache is also invalidated when a task photo is successfully uploaded or when its task is deleted. This prevents an outdated cached image from being displayed after the underlying task photo changes. If local caching fails, the repository can still return a successfully downloaded image, so a storage problem does not prevent the photo from being displayed.

This strategy reduces repeated network requests, can shorten image-loading times, and decreases network usage. It also allows previously cached task photos to be displayed when the device temporarily loses connectivity, provided the corresponding image is already stored locally.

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
