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

---

## Business Questions

| # | Business Question | Type | App | Rationale | Changes After Feedback | Done by |
|---|---|---|---|---|---|---|
| 1 | Which types of tasks are created most frequently by students? | 4 |  |  |  | Valeria |
| 2 | On average, how much time before deadline do students complete their tasks? | 4 |  |  |  | Manuela |
| 3 | What is the average screen-load time for each major screen? | 1 |  |  |  | Victoria |
| 4 | How many times per week does a user open a task detail and closes it without updating its progress? | 2 |  |  |  | Shaiel |
| 5 | How long it takes for users to complete a task after first opening? | 3 |  |  |  | Diego |
| 6 | Which upcoming tasks does the user have due in the next week? | 2 |  |  |  | Cristian |

---

## Analytics Pipeline

### Design Diagram

### Implementation

### Rationale and Business Question Connection

**Done by:**

---

## Architectural Design

### General Architecture

<img width="100%" alt="Juggle Flutter Architecture - General" src="https://github.com/user-attachments/assets/5a27e20e-1ceb-4897-afad-0922e0d3277c" />


#### Description
 
The mobile application architecture uses two Android versions of **Juggle** that provide the same functionality but are implemented with different technologies, supported by cloud-based backend services.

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

### Kotlin Architecture

#### Overall Structure and Components

##### Diagram
<img width="70%" alt="Structure Diagram - Kotlin" src="https://github.com/user-attachments/assets/e17b2c62-4be3-4e59-adac-0064b0f1613c" />

##### Rationale
The diagram shows how a request travels through the app and how the layers depend on each other. The idea is to separate responsibilities, so each layer only knows the one directly below it.

We start at the UI, built with Jetpack Compose. The screens hold no business logic. They render state and report user events such as a tap or a search. When the state changes, the screen updates by itself because it observes the ViewModel. Shared components, such as the task card or the text fields, are reused across screens so the same visual element does not have to be written twice.

The ViewModels hold that state and the logic that produces it. Each feature has its own ViewModel, and when the user does something it asks for data or sends a change. It exposes an immutable state that the UI observes, which keeps the screens simple and prevents the same logic from being duplicated in several places. If the logic changes, it changes in one place only.

The Repositories are the boundary between the ViewModels and the data. The ViewModel works with domain objects and never deals with HTTP directly. The repository is the only layer that talks to the API and maps the responses into usable objects. This is why we could later replace the data source by changing only the repositories and leaving the rest of the app untouched.

Below that, JuggleApi, the Retrofit interface, sends the requests, and the AuthInterceptor attaches the Firebase token before they reach the backend. Authentication is handled through Firebase.

Finally, Dependencies is a Singleton that builds the repositories and the API once and provides them to the ViewModels, so the whole app shares one HTTP client and one authentication source.

#### Component Interaction

##### Diagram

##### Rationale

#### Design Patterns and Architectural Tactics

<img width="70%" alt="Design Patterns" src="https://github.com/user-attachments/assets/4a8730ca-dc7f-4a8f-bd9f-359d6b5b3c6c" />

Here is the explanation of each of our Design Patterns:


| # | Architectural Contribution | Design Pattern or Tactic | Rationale | Done by | Example| 
| --- | --- | --- | --- | --- | --- |
| 1 | Centralized creation of the shared services (one HTTP client, one authentication source, one instance of each repository) | Singleton | We used it so the app builds a single FirebaseAuth, HTTP client, and set of repositories in Dependencies.kt and reuses them everywhere. This avoids re-creating connections on every request and guarantees that every feature works with the same state. |Diego|<img alt="image" src="https://github.com/user-attachments/assets/2bfbc2bf-0eeb-4fe7-a22e-7d42a4406d65" />|
| 2 | A simple entry point into a fairly complex data layer | Facade | We used it so Dependencies hides how Firebase, Retrofit, serialization, and the repositories are assembled behind a few properties, while each repository offers high level calls such as taskRepository.getAllTasks(...). This keeps our business logic separate from the data logic, so a change in an underlying detail stays behind the facade instead of spreading through the codebase. |Manuela|<img alt="image" src="https://github.com/user-attachments/assets/9f0b838c-22e5-4305-ba10-a51a3d79af2f" />|
| 3 | Abstraction of data querying and mapping between the domain and the data layers | Repository | We used it so the ViewModels work with domain objects instead of the JSONs themselves, where the repositories sit between them and JuggleApi with its DTOs. As a result, we could replace the data source by changing only the repository classes and leaving the rest of the app untouched. |Shaiel|<img alt="image" src="https://github.com/user-attachments/assets/76fb7439-0470-470d-8112-93368dc0e043" />|

#### Architecture Implementation

| # | Implemented Component | Description | Done by |
|---|---|---|---|
| 1 |  |  |  |

### Flutter Architecture

#### Overall Structure and Components

##### Diagram

##### Rationale

#### Component Interaction

##### Diagram

##### Rationale

#### Design Patterns and Architectural Tactics

| # | Architectural Contribution | Design Pattern or Tactic | Rationale | Done by |
|---|---|---|---|---|
| 1 |  |  |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |

#### Architecture Implementation

| # | Implemented Component | Description | Done by |
|---|---|---|---|
| 1 |  |  |  |

---

## Implemented Views

| # | View | Description | App | Done by |
|---|---|---|---|---|
| 1 |  |  |  | Valeria |
| 2 |  |  |  | Manuela |
| 3 |  |  |  | Victoria |
| 4 |  |  |  | Shaiel |
| 5 |  |  |  | Diego |
| 6 |  |  |  | Cristian |

---

## Implemented Features

| Feature | View | Description | Feature Type | Responsible in Flutter | Responsible in Kotlin |
|---|---|---|---|---|---|
|Take evidence of a task|Task creation and Task Detail  | Allows the user to use the camera to take a photo of an evidence in the completition of a task if needed.| Sensor-Based Functionality | Cristian | Person |
|Due soon tasks|All view tasks  |Allows the user to answer the question of "Which upcoming tasks does the user have due in the next week?"  | Type 2 Business Question Functionality | Cristian | Diego |
|Notification of pending tasks based on saved location|Notifications drawer |Based on a saved location by the user, the app notifies them of their pending tasks for the day| Context-Aware Functionality | Person | Person |
|Prediction of risk in task completition based on pace|Project detail|Based on the pace the group has had in completing tasks, the app estimates if the current rate is not enough to mark all tasks as completed taking into account the deadline.| Smart Feature | Person | Person |
| User Authentication | Signup and Signin | Allows the user to register and login using Firebase email/password authentication and the OAuth2 Google provider. | User Authentication | Valeria | Diego |
|Connection to Map API|Preferred Location selection|Allows the user to search for and select a preferred location using a map API, which can then be used to provide location based task notifications. | External Services | Person | Person |
---

## Ethics Video
