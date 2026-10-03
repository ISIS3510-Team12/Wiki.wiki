# Sprint 2 - App Implementation

## Useful Links

- Power BI Dashboard: [BQ Dashboard](https://uniandes-my.sharepoint.com/:u:/r/personal/v_caro_uniandes_edu_co/Documents/ISIS-3510-Team-12/Sprint%202/BQ%20Dashboard.pbix?d=wdb6982b9baa04dafac66c67f4ded4f47&csf=1&web=1&e=ZaRSDh)

## Table of Contents

- [Business Questions](#business-questions)
- [Analytics Pipeline](#analytics-pipeline)
- [Architectural Design](#architectural-design)
  - [General Architecture](#general-architecture)
  - [Kotlin Architecture](#kotlin-architecture)
  - [Flutter Architecture](#flutter-architecture)
- [Implemented Views](#implemented-views)
- [Implemented Features](#implemented-features)
- [Ethics Video](#ethics-video)
- [App Demonstration](#demos)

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

## Analytics Pipeline

The analytics pipeline follows five steps: Data Source, Ingestion & Integration, Storage, Computation, and Presentation. It is used to collect and analyze  app data in order to answer business questions.

### Diagram

<img width="100%" alt="Juggle Flutter Architecture - Analytics Pipeline" src="https://github.com/user-attachments/assets/00e09769-896f-4254-9c13-3ed7cfa11406" />

### **1. Data Source**

The pipeline collects application data from Juggle, including:

- **Tasks:** User-created task data.
- **Screen Load Time:** Performance data related to how long screens take to load.

### **2. Data Ingestion & Integration**

The app collects user and application data and sends it through the REST API to the database.

### **3. Data Storage**

The pipeline uses **Supabase PostgreSQL** as its storage layer.

- **Supabase Database:** Stores the structured records collected by the application.

### **4. Data Computation**

The computation layer uses **FastAPI analytics and telemetry endpoints** to query and process the stored data.

- These endpoints perform analytics queries and calculate the metrics required to answer business questions.

### **5. Data Presentation**

The processed results are exported as **CSV data** and displayed in a dashboard for analysis.

- **BQ1**
  - **Type:** 4
  - **Question:** Which types of tasks are created most frequently by students?
  - **Chart:** Bar Chart
  ---
  <img width="800" alt="BQ Dashboard" src="https://github.com/user-attachments/assets/e21118b9-a27c-4f6c-99b0-e4b006b8981b" />


- **BQ2**
  - **Type:** 1
  - **Question:** On average, how many hours before students complete their tasks?
  - **Chart:** Histogram

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2d0fe20c-8791-413f-bdcb-28f77e12d1f0" />

- **BQ3**
  - **Type:** 1
  - **Question:** What is the average screen-load time for each major screen?
  - **Chart:** Bar graph
  ---
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/afab9a7e-73fd-473e-b9df-940f974accc7" />

- **BQ4**
  - **Type:** 2
  - **Question:** How many times per week does a user open a task detail and closes it without updating its progress?
  - **Chart:** Bar Chart / Distribution
   ---
   <img width="800" alt="BQ4" src="https://github.com/user-attachments/assets/b4a5ed24-8727-4b01-82e2-88db1e2ed02d" />


- **BQ5**
  - **Type:** 3
  - **Question:** How long it takes for users to complete a task after first opening?
  - **Chart:** Histogram
  ---
   <img width="800" alt="BQ Dashboard (1)" src="https://github.com/user-attachments/assets/86376f08-5973-4f99-ac81-e3f54f8cab1e" />

  
- **BQ6**
  - **Type:** 2
  - **Question:** Which upcoming tasks does the user have due in the next week?
  - **Chart:** Task List

  ---
   <img width="800" alt="BQ Dashboard (2)" src="https://github.com/user-attachments/assets/b02937b7-c41e-46b8-9c7f-03335cd40e11" />


---

## Architectural Design

### General Architecture

<img width="100%" alt="Juggle Flutter Architecture - General" src="https://github.com/user-attachments/assets/5a27e20e-1ceb-4897-afad-0922e0d3277c" />


#### Description
 
The mobile application architecture uses two Android versions of **Juggle** that provide the same functionality but are implemented with different technologies, supported by backend services.

#### 1. Frontend

- **Kotlin App:** Android version of Juggle implemented in Kotlin.
- **Flutter App:** Android version of Juggle implemented in Flutter using Dart.
- Both applications communicate with the backend through REST API requests.

#### 2. Authentication

- **Firebase Authentication:** Handles sign-up and sign-in using email/password or Google.
- After authentication, Firebase returns an **ID token**, which is included in requests sent to the backend.

#### 3. Backend / REST API

- **FastAPI:** Provides the REST API and is deployed on **Vercel**.
- The backend is organized into separate layers:
  - **Routers:** Define the API endpoints and receive requests from the applications.
  - **Core Services:** Handle business logic and authorization.
  - **Analytics:** Handles logic related to answering business questions.
  - **Telemetry:** Collects technical and operational information about the application.
  - **Repositories:** Provide the data-access layer.

#### 4. Database and Storage

- **Supabase Database:** Stores the application's structured data.
- **Supabase Storage:** Handles files and uploaded assets.
- The repositories perform the required database queries and storage operations.
## Kotlin Architecture

### Overall Structure and Components

#### Diagram

<img width="70%" alt="Structure Diagram - Kotlin" src="https://github.com/user-attachments/assets/e17b2c62-4be3-4e59-adac-0064b0f1613c" />

#### Rationale

The diagram shows how a request travels through the app and how the layers depend on each other. The idea is to separate responsibilities, so each layer only knows the one directly below it.

We start at the UI, built with Jetpack Compose. The screens hold no business logic. They render state and report user events such as a tap or a search. When the state changes, the screen updates by itself because it observes the ViewModel. Shared components, such as the task card or the text fields, are reused across screens so the same visual element does not have to be written twice.

The ViewModels hold that state and the logic that produces it. Each feature has its own ViewModel, and when the user does something it asks for data or sends a change. It exposes an immutable state that the UI observes, which keeps the screens simple and prevents the same logic from being duplicated in several places. If the logic changes, it changes in one place only.

The Repositories are the boundary between the ViewModels and the data. The ViewModel works with domain objects and never deals with HTTP directly. The repository is the only layer that talks to the API and maps the responses into usable objects. This is why we could later replace the data source by changing only the repositories and leaving the rest of the app untouched.

Below that, JuggleApi, the Retrofit interface, sends the requests, and the AuthInterceptor attaches the Firebase token before they reach the backend. Authentication is handled through Firebase.

Finally, Dependencies is a Singleton that builds the repositories and the API once and provides them to the ViewModels, so the whole app shares one HTTP client and one authentication source.

### Component Interaction

#### Diagram

<img width="70%" alt="Components Diagram - Kotlin" src="https://github.com/user-attachments/assets/4b97ecfc-e2b4-4b48-bd6a-f2263b840680" />

#### Rationale

The diagram shows how the app is built and how the pieces fit together. Each part has one job and only talks to the part directly below it.

At the top sits AppRoot, which decides which screen appears. Every screen the app can show is listed in one place, called NavigationDestination, so adding a new one means adding it to that list and nowhere else.

Below that are the screens, grouped by feature, so each column is a complete piece of the app. Screens are deliberately simple. They show what is happening and report what the user did, such as a tap, a filter, or a form.

That deciding happens in the ViewModels, one set per feature. When the user taps something, the ViewModel works out what it means and produces the new state, and the screen redraws to match. Because screens keep nothing of their own, there is only ever one version of what the user is looking at, and the logic for a feature stays gathered in one place.

Underneath sit the repositories, where everything above them works with ordinary things like tasks and groups and knows nothing about the internet. They are the only part that makes requests, turning the answers back into something the app can use. JuggleApi handles those requests. Before any is sent, the AuthInterceptor adds the user's identity, so login is dealt with in one place and never by a screen. The request then travels to the backend.

### Design Patterns and Architectural Tactics

#### Diagram

<img width="70%" alt="Design Patterns" src="https://github.com/user-attachments/assets/4a8730ca-dc7f-4a8f-bd9f-359d6b5b3c6c" />

#### Explanation

Here is the explanation of each of our Design Patterns:

| # | Architectural Contribution | Design Pattern or Tactic | Rationale | Done by | Example |
|---|---|---|---|---|---|
| 1 | Centralized creation of the shared services (one HTTP client, one authentication source, one instance of each repository) | Singleton | We used it so the app builds a single FirebaseAuth, HTTP client, and set of repositories in Dependencies.kt and reuses them everywhere. This avoids re-creating connections on every request and guarantees that every feature works with the same state. | Diego | <img alt="image" src="https://github.com/user-attachments/assets/2bfbc2bf-0eeb-4fe7-a22e-7d42a4406d65" /> |
| 2 | A simple entry point into a fairly complex data layer | Facade | We used it so Dependencies hides how Firebase, Retrofit, serialization, and the repositories are assembled behind a few properties, while each repository offers high level calls such as taskRepository.getAllTasks(...). This keeps our business logic separate from the data logic, so a change in an underlying detail stays behind the facade instead of spreading through the codebase. | Manuela | <img alt="image" src="https://github.com/user-attachments/assets/9f0b838c-22e5-4305-ba10-a51a3d79af2f" /> |
| 3 | Abstraction of data querying and mapping between the domain and the data layers | Repository | We used it so the ViewModels work with domain objects instead of the JSONs themselves, where the repositories sit between them and JuggleApi with its DTOs. As a result, we could replace the data source by changing only the repository classes and leaving the rest of the app untouched. | Shaiel | <img alt="image" src="https://github.com/user-attachments/assets/76fb7439-0470-470d-8112-93368dc0e043" /> |

### Architecture Implementation (MVVM)

We chose MVVM because it is the architecture Google recommends for Android and the one Jetpack, its official UI toolkit, is designed around. Separating the user interface, the logic and the data keeps each piece small on its own, and it makes features easier to work on in parallel, which matters for a project with several people contributing to it at once like this case.

| # | Implemented Component | Description | Done by |
|---|---|---|---|
| 1 | View | The screens the user sees and touches, built with Jetpack Compose and grouped by feature. They render the current state and report user actions such as taps, filters and form input, without making any decisions of their own | Everyone |
| 2 | ViewModel | The logic layer between the screens and the data. Each feature has its own, and it receives the user's actions, works out what they mean, and produces the state that the screens redraw from. Keeping it separate means the logic for a feature is written once instead of being repeated across its screens | Everyone |
| 3 | Model | The data layer, made up of the repositories, the Retrofit API and the serializable models. This is the only part that talks to the internet, and its job is to bring the answers back and turn them into objects the app can use. Everything above it works with ordinary things such as tasks, groups and projects | Everyone |

## Flutter Architecture

### Overall Structure and Components

#### Diagram

<img width="70%" alt="Juggle Flutter Architecture - Overall" src="https://github.com/user-attachments/assets/f46aed91-6c45-4c3d-b2a1-4d6d88c1f624" />

#### Rationale

The diagram shows how the app is put together and how information moves between its different parts.

At the top are the screens Home, Tasks, Calendar, Projects, and the other pages. They display information and pass user actions, like taps or filter changes, to the app logic. Reusable widgets such as the task card and navigation bar can be shared across screens. GoRouter handles moving between pages and responds when the app’s state changes.

The ViewModels manage the state behind each feature. They use Riverpod AsyncNotifiers to load or update data when a user takes an action. They also apply things like schedule views and task filters. The screens observe this state and update when it changes, without needing to handle the underlying logic themselves.

When a ViewModel needs data, it calls a repository. Repositories handle things like tasks, projects, users, notifications, and settings. They decide where the data comes from: Firebase Auth, local storage, or the backend. This keeps the ViewModels from needing to know the details of those services.

For requests to the FastAPI backend, the app uses Dio. A token interceptor adds the user’s Firebase ID token to each request, so the backend can verify who is making the call. The repositories can also save data locally using shared preferences or check the current user through Firebase Auth.

The Providers set up and share these Dio, Firebase Auth, and the repositories so features use the same configured dependencies throughout the app.

### Component Interaction

#### Diagram

<img width="70%" alt="Juggle Flutter Architecture - Interaction" src="https://github.com/user-attachments/assets/0ad40b0e-9acd-4641-b986-93ee1c7ed565" />

#### Rationale


The diagram shows how the app is organized by layers. Each view talks to its own ViewModel, and the ViewModels talk to a shared set of repositories. The views never reach the backend, Firebase, or device services directly.

At the top is AppRoot. It wraps the app in a ProviderScope and a MaterialApp whose navigation is driven by GoRouter. That is the entry point, it provides dependencies to the rest of the app and decides which screen is shown.

The View layer is the Flutter UI, grouped by feature. Auth has the landing, signin, and signup screens. Home and Calendar, Tasks, Projects, Groups, and Profile each have their own screens. Beside them sit the shell components the custom navigation bar, the custom app bar, the theme, and other shared widgets which are reused across screens instead of being written once per feature. A screen only renders state and reports what the user did.

The ViewModel layer mirrors those features. Auth, Home, Calendar, Tasks, Projects, Groups, and Profile each have a ViewModel that holds the state and the logic for that screen. RouterNotifier tells GoRouter when navigation should change, and ArrivalReminderSync, which keeps arrival reminders in step with the rest of the app. A ViewModel does not know how data is fetched. It asks a repository and exposes the result for the screen to observe.

The Model layer is where data actually lives. The repositories, exposed as Riverpod providers, cover auth, user, task, group, project, notifications, settings, telemetry, location, device location, and arrival reminders. They are the only layer that talks to the API. Dio, with the UserTokenInterceptor, sends requests to the FastAPI backend and attaches the Firebase ID token first. Firebase Auth is the source of that token. Domain models Task, Project, Group, User are the objects the rest of the app works with. Device services cover GPS, geofencing, and notifications, which the repositories use for location and reminders.

### Design Patterns and Architectural Tactics

#### Diagram

<img width="70%" alt="Juggle Flutter Architecture - Patterns" src="https://github.com/user-attachments/assets/a76b5d7f-53ba-4848-a1cb-d4bafb67f2f5" />

#### Explanation

| # | Architectural Contribution | Design Pattern or Tactic | Rationale | Done by | Example |
|---|---|---|---|---|---|
| 1 | One shared instance of Firebase Auth and Google Sign-In is used by the whole app, so every feature sees the same signed-in user. | Singleton, exposed through a Riverpod Provider | Auth is a shared resource, not something each screen should own. Creating it once avoids opening a new connection to Firebase from every feature, and putting it behind a provider lets us replace it in tests. | Valeria | <img alt="Singleton" src="https://github.com/user-attachments/assets/5caac33e-1bd6-4d77-be2e-b389419a0ad8" /> |
| 2 | Day and week views can be swapped without the ViewModel knowing how each one selects its tasks. | Strategy | Day and week filter tasks differently, but the screen should not care which one is active. An abstract getSchedule lets us add another view later by writing a new class instead of changing the ones that already work. | Victoria | <img alt="Strategy 1" src="https://github.com/user-attachments/assets/e5d4011a-1374-4368-b85c-68c4a32e1c27" /> <img alt="Strategy 2" src="https://github.com/user-attachments/assets/3cd3e494-8467-4659-b4c7-e687f3266d17" /> |
| 3 | Data access is hidden behind repositories, so ViewModels work with domain objects and never see HTTP, JSON, or endpoint paths. | Repository | The screens should not depend on how the backend is shaped. If the API changes, only the repository has to change. | Cristian | <img alt="Repository" src="https://github.com/user-attachments/assets/0870dd74-8e04-4d82-86bc-d653b3c7b32a" /> |

### Architecture Implementation (MVVM)

#### Explanation

We chose MVVM (Model-View-ViewModel) because it separates the user interface from the logic that manages each feature and from the data access layer. In our Flutter application, this separation makes the code easier to maintain and allows different team members to work on different features without having to modify the same parts of the application. We use Riverpod to manage the ViewModels and their state, while repositories handle communication with the backend.

#### Architecture Implementation

| # | Implemented Component | Description | Done by |
|---|---|---|---|
| 1 | View | The screens and widgets the user sees and interacts with, built with Flutter and organized by feature. They display the current state provided by the ViewModel and report user actions such as taps, searches, form input, and navigation. The Views do not contain the business or data-access logic. | Everyone |
| 2 | ViewModel | The logic layer between the Views and the data. Each feature has its own ViewModel, implemented with Riverpod's AsyncNotifier and AsyncValue to manage loading, success, and error states. ViewModels process user actions, request data from repositories, and expose the state that the Views use to render the interface. | Everyone |
| 3 | Model | The data layer that represents the application's entities and handles communication with the backend through repositories and Dio. It includes models such as tasks, groups, users, and projects, as well as repositories responsible for sending requests to the FastAPI backend and converting the responses into objects the application can use. | Everyone |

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
| 11 | Location reminders | Lets the user pick a place on a map and a radius to be reminded of pending tasks when nearby. |  Cristian | Shaiel |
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
|Take evidence of a task|Task creation and Task Detail  | Allows the user to use the camera to take a photo of an evidence in the completition of a task if needed.| Sensor-Based Functionality | Cristian | Diego |
|Due soon tasks|All view tasks  |Allows the user to answer the question of "Which upcoming tasks does the user have due in the next week?"  | Type 2 Business Question Functionality | Cristian | Diego |
|Notification of pending tasks based on saved location|Notifications drawer |Based on a saved location by the user, the app notifies them of their pending tasks for the day| Context-Aware Functionality | Cristian | Shaiel |
|Prediction of risk in task completition based on pace|Project detail|Based on the pace the group has had in completing tasks, the app estimates if the current rate is not enough to mark all tasks as completed taking into account the deadline.| Smart Feature | Victoria | Manuela |
| User Authentication | Signup and Signin | Allows the user to register and login using Firebase email/password authentication and the OAuth2 Google provider. | User Authentication | Valeria | Diego |
|Connection to Map API|Preferred Location selection|Allows the user to search for and select a preferred location using a map API, which can then be used to provide location based task notifications. | External Services | Valeria | Shaiel |
---

## Ethics Video
Here you can find our Ethics video:
https://youtu.be/eDBalcmK3J0

## Demos
### Kotlin
https://www.youtube.com/watch?v=LFA7VD-WpQc

### Flutter
https://youtu.be/Wb9te7efo-U

## Releases
### Kotlin
https://github.com/ISIS3510-Team12/Kotlin/releases/tag/Sprint-2
### Flutter
https://github.com/ISIS3510-Team12/Flutter/releases/tag/1.1
