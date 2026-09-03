# Sprint 1 - Solution Context and Design

## Useful Links
- Functional & Quality Scenarios: [Excel Sheets](https://uniandes-my.sharepoint.com/:x:/r/personal/v_caro_uniandes_edu_co/Documents/ISIS-3510-Team-12/Sprint%201/SPRINT1/Sprint-1-Scenarios.xlsx?d=w550b0560fe8f40fd86c8fd37b53f5f47&csf=1&web=1&e=Itpc1t)
- VD MAP: https://canva.link/k9esfnh9hn42eul
- Personas: https://canva.link/dyggdkzml3l8fvf
- Kanban Board: https://github.com/orgs/ISIS3510-Team12/projects/4/views/1
---

## Table of Contents

- [Problem Description](#problem-description)
- [Proposed Solution](#proposed-solution)
  - [Revenue Model](#revenue-model)
  - [Value Proposition](#value-proposition)
- [Problems, Alternatives and Solutions (PAS)](#problems-alternatives-and-solutions-pas)
- [Context Canvas](#context-canvas)
- [Personas](#personas)
  - [Prospective Personas](#prospective-personas)
  - [Analytics Persona](#analytics-persona)
- [Empathy Maps](#empathy-maps)
- [Business Questions](#business-questions)
  - [Additional Business Questions](#additional-business-questions)
    - [Type 1 Question](#type-1-question)
    - [Type 3 Question](#type-3-question)
    - [Type 4 Question](#type-4-question)
    - [Type * Question](#type-question)
- [VD Map](#vd-map)
- [Functional Scenarios](#functional-scenarios)
- [Quality Scenarios](#quality-scenarios)
- [Ethics Video](#ethics-video)

---

## Problem Description

---

## Proposed Solution

### Revenue Model

The mobile app is based on a Freemium revenue model that combines a free, ad-supported tier with a paid subscription tier.

**Free tier**

The free tier users can access to most core features of the app at no cost, although with some limitations in their usage. This tier is monetized mainly by in-app video an interstitial adds, which would generate advertising revenue form the user base.

**Paid Subscription tier**

The paid users have unlimited access to all app features. They also may access premium features (that may be developed at a later date one the core features are in place) that users can't access on the free tier. Revenue in this tier is generated from the subscriptions the users pay.

This will help the app to gradually built its user base by offering access to free users to the core functionalities of the app to get them engaged, and offering an upgrade to their experience through the paid tier.

**Done by:** Manuela

### Value Proposition

**Done by:**

---

## Problems, Alternatives and Solutions (PAS)

---

## Context Canvas

---

## Personas

### Prospective Personas

- [ ] TODO: Make Andrés and Ernesto more distinct by clarifying the differences in their goals, needs, and pain points.


### Analytics Persona

---

## Empathy Maps

---

## Business Questions

### Additional Business Questions

#### Type 1 Question

**Done by:**

#### Type 3 Question

**Done by:**

#### Type 4 Question

**Done by:**

#### Type * Question

**Done by:**

---

## VD Map

---

## Functional Scenarios

| Persona Action | System Reaction | Execution Context | Done by |
| --- | --- | --- | --- |
| A student creates a task with their name, due date and prefered priority | The app creates and saves the task on their workspace and organizes it automatically on the tasks view according to the date and priority given by the user | The student is logged on the app | Manuela |
| A student marks a task as complete | The app changes the status of the tasks to completed and updates the user's task and progress view | The student is logged on the app, the task exists on his task list and is currently incompleted | Manuela |
| The student opens an existing task and changes its assignee to another team member | The app updates the assignment, reflects the change on the team board, and notifies the affected teammates | The student is logged on the app and is viewing the group project board | Valeria |
| The student opens a task they still need to do, chooses a time to work on it, and confirms the time | The app creates a calendar entry containing the tasks information and deadline and associates the scheduled time with the task | The student is logged on the app and is reviewing their pending tasks and deadlines | Valeria |
---

## Quality Scenarios

| Scenario Name | Quality Attributes Involved | App Status and Context | Changes in the Context | System Reaction to the Changes in the Context | Done by |
| --- | --- | --- | --- | --- | --- |
| Poor internet connection while the user is making changes | Eventual Connectivity, Availability, Resilience | The mobile app is currently in use with unsaved changes as the user is currently creating/editing personal anf group tasks on their workspace | The user loses the internet connection on their device and the app is unable to save the new changes to the server storage | The mobile  app allows the user to continue viewing and editing offline the availlable information that the app already had before the connection lost, saves changes locally and synchronizes changes automatically once the connection is restablished | Manuela |
| Multiple team members editing at the same time | Performance, Scalability | A shared workspace in the mobile app is currently in use by all team members | Multiple team members start creating an editing group tasks at the same time | As long as the mobile app has an internet connection, the system should synchronize the changes for all active users within 2-3 seconds without overwriting updates (notifiying users that there have been changes to the element they are currently editing to avoid this)  | Manuela |
| Unauthorized access to a group project | Security, Data Protection | The app has an authenticated session and the requested project contains tasks, attachments, assignments, and information restricted to its group members | An authenticated student attempts to access a project for which they are not a member | The backend verifies the student's permissions and rejects the request. No project information, tasks, attachments, or member information is returned to the unauthorized student | Valeria |
| Scheduling a task without calendar permission | Usability, Resilience | The app is open on the task scheduling feature and is attempting to access the device calendar | The operating system reports that calendar permission has not been granted or was previously revoked. | The app explains why calendar access is needed and allows the student to continue using the rest of the task-management functionality. It does not crash or repeatedly request permission without user action. | Valeria |

---

## Ethics Video

**Done by:**
