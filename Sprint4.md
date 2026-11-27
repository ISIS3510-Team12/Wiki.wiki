# Sprint 4 - App Implementation and Definition

## Useful Links

- Data Studio Dashboard: https://datastudio.google.com/reporting/7e033688-f737-4798-a6f4-c6a687a7eb3b/page/ZSUCG
- Figma Prototype: https://www.figma.com/design/6Mcb1OWzjhx3vTDsBddTSn/Android-App?node-id=0-1&t=3GBpzQp8RaCzSe36-1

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
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |

---

## Implemented Views

| # | View | Description | Flutter name | Kotlin name |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

---

## Implemented Features

| Feature | View | Description | Feature Type | Responsible in Flutter | Responsible in Kotlin |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

---

## Eventual Connectivity

### [Feature name]

#### [Eventual connectivity scenario]

- Eventual connectivity scenario:
- Anti-patterns avoided:
- How the system responds:
- Strategies used:
  - Flutter:
  - Kotlin:
- Justification:
- Evidence screenshots:
  - Kotlin:
  - Flutter:

---

## Local Storage

### [Feature or strategy name]

- Description:
- Data stored:
- Strategy used:
  - Flutter:
  - Kotlin:
- Justification:
- Evidence:
  - Kotlin:
  - Flutter:

---

## Multi-threading and Concurrency

### [Feature or strategy name]

- Description:
- Problem addressed:
- Strategy used:
  - Flutter:
  - Kotlin:
- Justification:
- Evidence:
  - Kotlin:
  - Flutter:

---

## Caching

### [Feature or strategy name]

- Description:
- Cached data:
- Strategy used:
  - Flutter:
  - Kotlin:
- Cache invalidation:
- Justification:
- Evidence:
  - Kotlin:
  - Flutter:

---

## Micro-optimization Strategies

### Flutter

#### [Optimization name]

- Responsible:
- Associated feature:
- Performance problem:
- Micro-optimization strategy:
- Justification:
- Profiling tool:
- Testing conditions:

##### Before Optimization

- Code:
- Profiling screenshots or logs:
- Performance metrics:

##### After Optimization

- Code:
- Profiling screenshots or logs:
- Performance metrics:

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
|---|---|---|---|

### Kotlin

#### [Optimization name]

- Responsible:
- Associated feature:
- Performance problem:
- Micro-optimization strategy:
- Justification:
- Profiling tool:
- Testing conditions:

##### Before Optimization

- Code:
- Profiling screenshots or logs:
- Performance metrics:

##### After Optimization

- Code:
- Profiling screenshots or logs:
- Performance metrics:

##### Results and Analysis

| Metric | Before | After | Improvement (%) |
|---|---|---|---|

---

## Ethics Video

- Video link:

---

## Releases

### Flutter

- GitHub Release:

### Kotlin

- GitHub Release:
