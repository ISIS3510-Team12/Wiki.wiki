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
### Problem
The problem we chose was coordination between people and tasks, something most of us have experienced during group projects at Uni. From our interviews with Jeronimo and Chu, we found that students often have trouble keeping track of who is responsible for each task. Most groups use WhatsApp to ask who is doing what, but this can become confusing as the project gets bigger.

Since there is no clear place to assign tasks and track progress, important information can easily get lost. People might do the same task twice, forget what they were supposed to do, or have trouble finding files that are spread across platforms like OneDrive, GitHub, and WhatsApp.

There is also a personal side to the problem. Some students do not feel comfortable saying they are falling behind, so they wait until the deadline is very close. This can leave other group members with extra work. While there are many collaboration apps available, most of them feel too complicated for simple student projects. We wanted to create something simpler and more focused on how students actually work.

### Solution
Our proposed solution is a smart task coordination platform designed for university students mainly focusing on those working on group projects, but also attending the needs of individual work. The platform would provide a single place where students can organize tasks, assign responsibilities, monitor progress, and keep track of deadlines, reducing the need to rely on scattered WhatsApp, slack, teams, email, conversations and other platforms.

The main difference from a traditional task-management application is that the system would learn from the user's previous activity and the group's progress. Based on information such as task difficulty, estimated completion time, previous performance, deadlines, available time, and completed tasks, the system could help students decide which tasks should receive attention first. It could also identify patterns in how the student works and use them to provide personalized recommendations and estimates.

For example, the system could estimate how long a task is likely to take, recommend which pending task should be prioritized, and predict whether the group is likely to finish a project on time based on its current progress. It could also use information from previous tasks to suggest similar tasks or help automatically organize a student's workload around their available time. This would allow the platform to support students not only by storing information, but by using the gathered data to make useful predictions and recommendations.

In this way the solution addresses the main problem of coordination between people and tasks while keeping the experience simple and focused mainly on student group projects. Instead of requiring students to constantly check different conversations, remember responsibilities, or manually determine what to work on next, the system would provide a centralized view of the project and intelligently assist them in keeping the work organized and on track.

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

Our value proposition is to give students their time back by taking the burden of group-project coordination off their shoulders. Our app provides an automatic, self-organizing tool that simplifies the management of tasks, deadlines, responsibilities, and progress. By automating part of the coordination process, it reduces the stress and time spent distributing tasks, organizing activities, and having long or potentially unproductive conversations. This allows students to spend less time coordinating and more time actually working, while maintaining a healthier balance between their academic responsibilities and personal lives. Ultimately, the app promotes more efficient and collaborative teamwork.

**Done by:** Victoria González Ch

---

## Problems, Alternatives and Solutions (PAS)

| #  | Problem | Alternative | Solution | Done by |
| -- | ------- | ----------- | -------- | ------- |
| 1  | When responsibilities are agreed verbally or through chat, they are easily misunderstood, so group members end up doing overlapping work without realizing it.|Students coordinate who does what through messages with tools like WhatsApp|A shared place where every task has an explicit owner, status and deadline, giving the whole group one place to see who is doing what at any moment.|Diego|
| 2  |Students are bad at estimating how long their tasks will actually take, so deadlines get planned with guessing.|People estimate by eye and plan with generic tools like Google Calendar, Notion, or Excel sheets |Use past activity data to suggest a realistic duration per task and warn the group if there's a risk of not completing it|Diego|
| 3  | Sometimes, students have a lot of tasks that need to be done, but they don't know where to start and which one to prioritize | They try to prioritize by one aspect only (like how long it may take, its deadline, its perceived importance, etc). It may be different each time, resulting in various outcomes | Use user input on all important aspects of the tasks and then use them to make a consistent to-do order of all tasks | Manuela |
| 4  | It's easy to lose track of which tasks are due, specially if there are tasks that have long due dates that may be forgotten if they are not prioritized and/or done when they are assigned | Students could keep an organized to-do list or write tasks in their calendars to try to not forget them, although they could get crowded if many tasks are being kept | Send constant notifications or daily reminders of which tasks are in their backlog. Daily suggestions to do them even if their due date is long from now  | Manuela |
| 5 | Some students do not say when they are falling behind on a task, so the rest of the group may only notice when the deadline is already close. | The group usually asks for updates through WhatsApp or during meetings, relying on each person to say if they are having trouble with their work. | Give students an easy way to indicate that they are having trouble with a task, so the group can notice it earlier and offer help when needed. | Valeria |
| 6 | Task progress is not always updated, which can make it hard for the rest of the group to know what has already been done and what is still pending. | Students usually keep track of progress through messages, personal notes, or by asking each other what has already been completed. | Remind students to update their tasks so the group always has a clearer view of the current project progress. | Valeria |
| 7  |    Students may feel stressed and overwhelmed by the amount of work they have due in a short period of time. As a result, they might feel blocked and lose motivation to start or continue working.     |      They stop working on the tasks they have due and instead distract themselves by using their phone to take a break. However, they often end up spending more time than expected on their phone, which leaves them with even less time to complete their work.  |  A feature that breaks down my workload into small, manageable tasks based on the estimated time required to complete them. This would allow me to stay productive when I feel overwhelmed or tired while making the workload feel more manageable.     |    Victoria     |
| 8  |    Students may not know whether a task they are about to start depends on another unfinished task from a teammate     |      They ask teammates through chat, who may not respond on time, or simply start working and discover dependencies later, creating future organization issues.      |     Show dependencies between tasks and indicate when a task is blocked by another member's unfinished work.    |    Victoria     |
| 9  | Files related to tasks are scattered across different platforms (OneDrive, GitHub, WhatsApp), so finding the right resource for a specific task takes up unnecessary time.  | Students share links in chat, but these get lost among other messages, and there's no way to tell which file corresponds to which assignment. | Allow resources (links, files, references) to be attached directly to each task, centralizing all relevant material in the same place where the responsibility lies. | Cristian |
| 10 | Students create tasks that are too vague (“write the introduction,” “review the code”) and don't describe what it actually takes to complete them, which leads to confusion about when a task is truly finished. | The student who creates the assignment assumes that everyone understands the scope the same way he does, or tries to clarify it in a WhatsApp message that gets lost among the others. | Include a field for acceptance criteria when creating a task, and automatically suggest breaking it down into subtasks if the description is deemed too broad.      |  Cristian  |
| 11 | Students may not realize that they are falling behind until the deadline is close, especially when they still have several unfinished tasks. | Students usually check the deadline themselves or wait until they realize they have too much work left, which can happen too late. | Use the user's progress, remaining workload, task difficulty, and available time to predict when they are at risk of falling behind and warn them early. | Shaiel |
| 12 | Students may not know when they are most likely to be productive, making it difficult to decide when to schedule demanding tasks. | Students usually choose when to work based on their free time or personal preference, without considering their previous work patterns. | Analyze previous task completion patterns and available time to recommend suitable periods for completing different types of tasks. | Shaiel |

---

---

## Context Canvas
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/62514368-f238-4299-a4de-2126a353a546" />


---

## Personas

### Prospective Personas

#### Persona 1

#### Andrés Gómez

Andrés Gómez is a Systems Engineering student from Bogotá who is independent and efficiency oriented. He is comfortable managing his own responsibilities and prefers to solve problems on his own rather than constantly coordinating with his group. After repeatedly having to cover for classmates who fell behind, he is now looking for a simple way to trust that the group is making progress without the need for constant messages or follow-ups.

<img width="100%" alt="Persona 1" src="https://github.com/user-attachments/assets/d4040fc1-4a0a-461d-889d-6540010571af" />

#### Persona 2
#### Catalina Ramírez

Catalina Ramírez is a Business Administration student from Bogotá who often feels lost during group projects, especially when responsibilities are not clearly defined. She is comfortable using everyday apps and can work independently when she knows exactly what is expected from her, but she struggles when tasks, priorities, or requirements are communicated informally or change along the way. After repeatedly having to ask teammates what she should do next or realizing too late that she misunderstood a task, she is looking for a simple way to clearly see her responsibilities, priorities, and expected outcomes without depending constantly on others for clarification.

<img width="100%" alt="Persona 2" src="https://github.com/user-attachments/assets/c9f2bf48-854f-4dd6-9ee4-d7e5d84140b7" />

#### Persona 3
#### Ernesto Pérez

Ernesto Pérez is an Industrial Engineering student from Bogotá who is helpful and independent. He likes staying organized and supporting his classmates, but group projects become difficult when responsibilities and progress are unclear. After experiencing poorly organized teamwork in his first semester, he now prefers clear coordination that helps everyone know what to do without constant reminders.


<img width="100%" alt="Persona 3" src="https://github.com/user-attachments/assets/cffac7ac-aa16-4b16-b1fb-0e42fa45a04f" />


### Analytics Persona

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/d3dee48e-a2f8-4245-af25-8caa464ccce2" />

---

## Empathy Maps

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/19c3a0c1-ace7-46ff-b24c-8c89627d0b5d" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/60a9b27b-ae76-4b3b-a009-a3f84fcd00b8" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/92cf295f-c4db-4d60-a902-38ea6c07c8b2" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/f4fda8fa-4318-456b-ac30-b3a6944e8362" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/359fd8dd-eab0-48bd-aac6-7736105c4700" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/62037ae7-64d3-4899-b6bd-d716bacd1fa9" />


---

## Business Questions

### Additional Business Questions

#### Type 1 Question

1. What is the average processing time for generating a personalized task?
     - This helps us measure how quickly the app can process the user's data and generate a personalized task plan, allowing us to identify performance issues and improve the responsiveness of the app.

2. What is the average screen-load time for each major screen (task list, task detail, group dashboard)?
   - This helps identify the slow screens that are dragging down the responsiveness, separating it from backend processing time.

**Done by:** Victoria 

#### Type 2 Question

1. How many days have passed since the user recorded their progress on their tasks on the app?
   - This helps us know how often our users use that functionality and if it is necessary to make a reminder for the user to continue tracking.

2. Which upcoming tasks does the user have due in the next week?
   - We can send reminders so that the user doesn't miss out on the deadlines and complete them as he had planned

3. How often does a user reopen the same task 3 or more times in a day without completing it?
   - If frequency is high, we can suggest splitting the task into subtasks to make workload feel manageable.

4. How many times per week does a user open a task detail and close it without updating its progress?
   - If rate is high, we can simplify the update flow so the group has a clearer view of progress

**Done by:** Manuela and Diego 


#### Type 3 Question

1. How long does it take users to complete a task after first opening it?
   - This helps us identify if the reminders being sent to the user are as effective as we'd hope or if changes in the phrasing need to be done.

2. How long do users spend in a specific feature before abandoning it?
   - This helps us predict whether the feature that was implemented was good enough or if users are abandoning it because it does not meet their needs.

3. Which features are opened frequently but rarely used afterward?
   - This helps us see which features people use but don't actually get much value from, so we can check whether those features need to be prioritized or removed.

4. Which features have an average session time under 5 seconds?
   - This helps us identify features that might be too empty or lack enough content, which might mean that they should be redesigned with more value in mind.

**Done by:** Valeria and Shaiel

#### Type 4 Question

1. Which types of tasks are created most frequently by students?
   - Identifying which types of tasks students create most often can provide useful data about the kinds of academic work they manage regularly, which could be valuable to educational or productivity platforms interested in student work habits.

2. On average, how much time before the deadline do students complete their tasks?
   - Understanding how much time students typically have left when completing tasks can help external enterprises, like universities, identify patterns in task completion and time management, allowing them to improve workload planning, task allocation, and deadline management for collaborative teams.

**Done by:** Valeria

#### Type * Question

1. What are the time periods with the highest concentration of task updates on the platform?
   - Identifying when students are most productive helps the platform detect natural periods of concentration and provide smarter reminders and prioritization suggestions. In addition, these patterns can also help universities and edtech companies better align deadlines, workloads, and study tools with students’ actual work habits.

2. Which task-management features are most frequently used in projects with a high number of completed tasks?
   - Identifying which features are most commonly used in highly active projects can help the platform evaluate which tools best support task management and collaboration. In addition, aggregated insights could help universities and edtech companies understand which digital tools are associated with more active project management.

**Done by:** Cristian

---

## VD Map
<img width="70%" alt="VDM (1)" src="https://github.com/user-attachments/assets/69275eba-2a46-42f4-96a0-1e07e9c9121f" />


---

## Functional Scenarios

| Persona Action | System Reaction | Execution Context | Done by |
| --- | --- | --- | --- |
| The student opens the board for an existing group project and scrolls through the tasks | The app displays each task with its owner, current status, and deadline, allowing the student to track the group's progress from the board.   | The student is logged into the app and is a member of the selected group project.                                   | Diego       |
| The student opens their personal task view and scrolls through their pending tasks      | The app displays all pending tasks and their corresponding deadlines in one place, allowing the student to get an overview of their workload. | The student is logged into the app and has pending tasks with upcoming deadlines.                                   | Diego       |
| The student searches for a specific task or project                                     | The app filters the available tasks or projects based on the student's search terms and displays the matching results.                        | The student is logged into the app and has multiple tasks or group projects stored in their account.                | Victoria    |
| The student opens a task to check what other tasks it depends on                        | The app displays the tasks that must be completed before the selected task can be started or finished, along with their current statuses.     | The student is logged into the app and the selected task has dependencies on tasks assigned to other group members. | Victoria    |
| A student creates a task with their name, due date and prefered priority | The app creates and saves the task on their workspace and organizes it automatically on the tasks view according to the date and priority given by the user | The student is logged on the app | Manuela |
| A student marks a task as complete | The app changes the status of the tasks to completed and updates the user's task and progress view | The student is logged on the app, the task exists on his task list and is currently incompleted | Manuela |
| The student opens an existing task and changes its assignee to another team member | The app updates the assignment, reflects the change on the team board, and notifies the affected teammates | The student is logged on the app and is viewing the group project board | Valeria |
| The student opens a task they still need to do, chooses a time to work on it, and confirms the time | The app creates a calendar entry containing the tasks information and deadline and associates the scheduled time with the task | The student is logged on the app and is reviewing their pending tasks and deadlines | Valeria |
| A student tries to start a task that depends on a teammate's unfinished task | The app blocks the task from being marked as "in progress" and shows which task and teammate it depends on | The student is logged in, viewing a group task marked as dependent on another task | Cristian |
| A student marks that they are struggling with a task | The app updates the task's status visibly for the rest of the group and notifies teammates that the task may need support | The student is logged in and has an assigned task that is not yet completed | Cristian |
| A student opens their task dashboard while several tasks are approaching their deadlines | The app calculates the student's current progress, remaining workload, and available time, then displays an early warning if they're at risk of not finishing on time | The student is logged in and has at least one incomplete task with an upcoming deadline | Shaiel |
| A student selects a demanding task and asks the app when they should work on it | The app analyzes the student's past task-completion patterns and current free time blocks, then recommends specific time slots that match their historical productivity | The student is logged in, has selected a task to schedule, and has enough activity history for the app to detect patterns | Shaiel |
---

## Quality Scenarios

| Scenario Name | Quality Attributes Involved | App Status and Context | Changes in the Context | System Reaction to the Changes in the Context | Done by |
| --- | --- | --- | --- | --- | --- |
| Poor internet connection while the user is making changes | Eventual Connectivity, Availability, Resilience | The mobile app is currently in use with unsaved changes as the user is currently creating/editing personal anf group tasks on their workspace | The user loses the internet connection on their device and the app is unable to save the new changes to the server storage | The mobile  app allows the user to continue viewing and editing offline the availlable information that the app already had before the connection lost, saves changes locally and synchronizes changes automatically once the connection is restablished | Manuela |
| Multiple team members editing at the same time | Performance, Scalability | A shared workspace in the mobile app is currently in use by all team members | Multiple team members start creating an editing group tasks at the same time | As long as the mobile app has an internet connection, the system should synchronize the changes for all active users within 2-3 seconds without overwriting updates (notifiying users that there have been changes to the element they are currently editing to avoid this)  | Manuela |
| Unauthorized access to a group project | Security, Data Protection | The app has an authenticated session and the requested project contains tasks, attachments, assignments, and information restricted to its group members | An authenticated student attempts to access a project for which they are not a member | The backend verifies the student's permissions and rejects the request. No project information, tasks, attachments, or member information is returned to the unauthorized student | Valeria |
| Insufficient device storage while uploading a task attachment | Usability, Resilience, Reliability | The student is creating or editing a task and is trying to attach a photo or document from the device | The device does not have enough available storage to complete the attachment process or save the required temporary data | The app prevents the upload from failing unexpectedly, keeps the task information already entered, and informs the student that more device storage is required before trying again | Valeria |  
| Simultaneous task status updates from multiple devices | Consistency, Performance | A student is logged into the app from two or more different phones | The student updates the same task's progress from both devices within a short time window | The system resolves the conflict using the most recent update (last write wins) and reflects the same final state on both devices without duplicating or losing data | Cristian |
| Push notification permission denied | Usability, Resilience | The app attempts to send a deadline reminder or teammate alert | The student has denied notification permissions at the OS level | The app relies on in-app alerts and a visible badge instead of push notifications | Cristian |
| Task history load time | Performance | A student has an existing history of completed and pending tasks | The student opens the analytics/history screen | The screen loads and displays the data within 2 seconds | Shaiel |
| Insufficient data for a productivity recommendation | Usability, Robustness | A new student with little or no completed-task history opens the scheduling recommendation feature | The student requests a suggested work time, but the system doesn't have enough history to detect a reliable pattern | The app explains that recommendations improve with use and falls back to a general suggestion instead of erroring or giving a low-confidence answer silently | Shaiel |
| The app generates a plan using outdated task information.               | Consistency, Reliability | The student has pending tasks with assigned priorities, deadlines, and estimated durations, and the app has generated a personalized task plan based on this information. | The student or another group member changes the information of one or more tasks, such as their deadline, priority, duration, or completion status, after the recommendation was generated. | The app detects that the information has changed and recalculates the plan using the most recent data.                  | Victoria |
| A user attempts to log in after multiple failed authentication attempts | Security                 | The user's account is registered in the application and authentication is enabled.                                                                                        | Multiple unsuccessful login attempts have occurred for the account within a short period.                                                                                                   | The application temporarily blocks further login attempts and informs the user that they must wait before trying again. | Victoria |
| The backend is not availiable or down. | Usability, Resilience | The user is currently using the mobile app and has a good and reliable internet connection. | There has been a failure in the backend service and it is not responding to any of the API requests. | The application informs the user that the service is temporarily unavailable and allows them to continue using locally available information where possible. | Diego |
| The input from the user is invalid     | Usability             | The user is entering a new task inside the application                                      | The user leaves required fields empty or enters information in an invalid format.                    | The application highlights the invalid fields and provides clear instructions about what needs to be corrected before allowing the task to be created.       | Diego |
---

## [Ethics Video](https://youtu.be/FopivSkfh8w)

Link here: https://youtu.be/FopivSkfh8w

**Done by: Everyone**

