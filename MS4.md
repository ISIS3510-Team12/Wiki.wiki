# MS4 - Integrating Analytics

## Useful Links:
- Analytic Persona: https://canva.link/9brnun9thhqf786
- Context Canvas: https://canva.link/riak5ytdvpb5lxr
- VD Map: https://canva.link/x8ifs84l9cv0oaf
- Kanban Board: https://github.com/orgs/ISIS3510-Team12/projects/4/views/1

## Table of Contents

- [Problem and Solution](#problem-and-solution)
- [Analytics Persona](#analytics-persona)
- [Problems-Alternatives-Solutions (PAS)](#problems-alternatives-solutions-pas)
- [Context Canvas](#context-canvas)
- [Business Questions](#business-questions)
  - [Type 1 Questions](#type-1-questions)
  - [Type 2 Questions](#type-2-questions)
  - [Type 3 Questions](#type-3-questions)
  - [Type 4 Questions](#type-4-questions)
  - [Type * Question](#type-question)
- [VD Map](#vd-map)

---

## Problem and Solution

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

## Analytics Persona

**Done by: Everyone** 

<img width="100%" alt="Persona 1" src="https://github.com/user-attachments/assets/faf48bc8-0cc5-4e63-ad4f-7c363e6fa4f3" />

---

## Problems-Alternatives-Solutions (PAS)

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

## Context Canvas

**Done by: Everyone** 

<img width="100%" alt="Context Canvas" src="https://github.com/user-attachments/assets/0209b512-1250-4a2f-babc-f875368c1616" />

---

## Business Questions

### Type 1 Questions

**Done by: Victoria** 

1. What is the average processing time for generating a personalized task?
   - This helps us measure how quickly the app can process the user's data and generate a personalized task plan, allowing us to identify performance issues and improve the responsiveness of the app.

---

### Type 2 Questions

**Done by: Diego and Manuela** 

1. How many days have passed since the user recorded their progress on their tasks on the app?
   - This helps us know how often our users use that functionality and if it is necessary to make a reminder for the user to continue tracking.

2. Which upcoming tasks does the user have due in the next week?
   - We can send reminders so that the user doesn't miss out on the deadlines and complete them as he had planned

3. How often does a user reopen the same task 3 or more times in a day without completing it? 
   - If frequency is high, we can suggest splitting the task into subtasks to make workload feel manageable.

4. How many times per week does a user open a task detail and close it without updating its progress?
   - If rate is high, we can simplify the update flow so the group has a clearer view of progress
 
---

### Type 3 Questions

**Done by: Shaiel and Valeria** 

1. What tasks are most likely to be delayed based on the user's previous performance, task difficulty, and current progress?
   - This helps us identify tasks that have a higher probability of being delayed, allowing the app to warn the user early and recommend which tasks should receive more attention.

2. How likely is a group to complete a project on time based on its current progress, remaining tasks, and previous performance?
   - This helps us predict whether the group is at risk of missing the deadline, allowing the app to alert the members and suggest actions to get back on track.

3. Which features are opened frequently but rarely used afterward?
   - This helps us see which features people use but don't actually get much value from, so we can check whether those features need to be prioritized or removed.

---

### Type 4 Questions

**Done by: Valeria** 

1. Which types of tasks are created most frequently by students?
   - Identifying which types of tasks students create most often can provide useful data about the kinds of academic work they manage regularly, which could be valuable to educational or productivity platforms interested in student work habits.

---

### Type * Question

**Done by: Cristian** 

1. What are the time periods with the highest concentration of task updates on the platform?
   - Identifying when students are most productive helps the platform detect natural periods of concentration and provide smarter reminders and prioritization suggestions. In addition, these patterns can also help universities and edtech companies better align deadlines, workloads, and study tools with students’ actual work habits.

---

## VD Map

**Done by: Everyone** 

<img width="100%" alt="VDM (3)" src="https://github.com/user-attachments/assets/a91bc295-05c3-4e1f-bb74-1c93b0b81cf6" />


---