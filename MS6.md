# MS6 - Value Proposition & UI/UX Design

## Useful Links:

- UI/UX Figma: https://www.figma.com/design/6Mcb1OWzjhx3vTDsBddTSn/Android-App?node-id=0-1&t=jUXJJM9xloqksRL6-1
- Kanban Board: https://github.com/orgs/ISIS3510-Team12/projects/4/views/1

## Table of Contents

- [Value Proposition](#value-proposition)
- [Name of the app](#name-of-the-app)
- [UI/UX Design](#uiux-design)
  - [Color Palette](#color-palette)
  - [Typography](#typography)
  - [Icons](#icons)
  - [Images & Illustrations](#images--illustrations)
  - [UI Prototype](#ui-prototype)
  - [Navigational Patterns](#navigational-patterns)

---

## Value Proposition

**Done by:**

Our value proposition is to give students their time back by taking the burden of group-project coordination off their shoulders. Our app provides an automatic, self-organizing tool that simplifies the management of tasks, deadlines, responsibilities, and progress. By automating part of the coordination process, it reduces the stress and time students spend distributing tasks, organizing activities, and having long or potentially unproductive conversations. This allows students to spend less time coordinating and more time actually working, while maintaining a healthier balance between their academic responsibilities and personal lives. Ultimately, the app promotes more efficient and collaborative teamwork.

Our solution differs from existing alternatives through its specific focus on accessible group-work coordination for students. While tools such as Notion, Trello, and Spond provide useful features for organization and collaboration, they are designed around broader or different use cases. Notion is a powerful productivity and collaboration platform that includes note-taking, task management, and collaborative workspaces, but it is not primarily focused on automatically coordinating academic group projects. Trello allows users to organize personal and group tasks through visual boards, but its general focus on team and workflow management does not specifically address the coordination needs of students. Spond allows users to coordinate activities, create events, communicate with members, and set reminders, but it is primarily designed for clubs and sports teams and does not provide the task-management functionality specifically needed for academic group projects.

Therefore, our solution differentiates itself by combining task management, deadline organization, responsibility distribution, progress tracking, and automatic coordination in a tool specifically designed around students' group-project needs. Rather than simply providing another place to store tasks, our app actively helps students organize their collaborative work, reducing the coordination effort required from the group.


---

## Name of the app

We decided to name our app Juggle because students often have to juggle multiple tasks, deadlines, and responsibilities at the same time. Our app helps make that juggling easier by organizing and coordinating group work, allowing students to focus more on getting their work done and less on managing it.

At the same time, “Juggle” gives the app a playful and approachable personality. Instead of presenting group-project management as another stressful responsibility, the name makes the experience feel more dynamic and student-friendly. This playful tone is reflected in our overall design approach, making Juggle feel less like a traditional productivity tool and more like a friendly companion for navigating group work.

---

## UI/UX Design

**Done by:**

### Color Palette

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/346c227c-7a1b-4c51-af42-84ac6936c357" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/0237a091-7c6c-437f-9b16-fa9a192f9359" />

This image applies the Material Design 3 color system, mapping a custom brand palette (indigo, teal, orange, grey) onto Material's standard color roles (Primary, Secondary, Tertiary, Error, Surface, etc.) rather than using Material's default color scheme.

**Purple (#5455A9) / Primary (P):**
Purple communicates creativity, intelligence, and innovation, which fits an app designed to provide a smarter approach to organizing group projects. Its deeper tone also gives the interface a sense of trust and structure, making it suitable as the main brand color and for important actions.

**Teal (#397376) / Secondary (S):**
Teal creates a sense of calmness, balance, and collaboration. Since the app aims to reduce the stress associated with group-project coordination, this color supports a more relaxed experience. It also contrasts with the purple, helping distinguish secondary actions and information.

**Orange (#DF6835) / Tertiary (T):**
Orange introduces energy, motivation, and attention to the palette. It can be used strategically for elements that require attention, such as deadlines, recommendations, or important task states. This makes it appropriate for an app that encourages students to take action and stay on top of their work.

**Gray (#78767D) / Neutral (N):**
This medium gray provides a balanced and neutral foundation for the interface. It can be used for secondary text, borders, inactive elements, or supporting information without competing with the primary colors.

**Light gray (#948F99) / Neutral Variant (NV):**
This lighter neutral provides visual hierarchy and subtle contrast while maintaining the overall calm appearance of the interface. It can be used for backgrounds, disabled states, dividers, or less prominent interface elements.

During the creation of our prototype, we used the [Material 3 Design Kit](https://m3.material.io/develop/foundation/tools/figma-m3-design-kit) directly inside Figma, so all screens are built with standard Material components, tokens and styles. Because we used the Material 3 Design Kit, we had to use the [Material Theme Builder](https://m3.material.io/theme-builder) tool to import the colors inside our project. We entered Purple #5455A9 as Primary, Teal #397376 as Secondary and Orange #DF6835 as Tertiary as seed colors, and the tool generated the full tonal palettes with light and dark roles plus the matching on colors. We then imported those tokens and styles into Figma and applied minor modifications to fit the Juggle brand, such as tuning the neutrals Gray #78767D and Light gray #948F99 for backgrounds and secondary text and keeping Orange reserved for deadlines and key actions. This workflow keeps the prototype consistent with Material 3 guidelines while giving Juggle its own calm and student friendly look.

---

### Typography

In terms of Typography, we decided on using Space Grotesk for headlines and larger display texts, along with Rubik for the body text. We chose Space Grotesk for headlines because its modern and slightly technical shapes give structure and personality to titles, which fits Juggle as a smart coordination tool while staying friendly. We chose Rubik for body, labels and secondary information because its rounded shapes stay highly readable at small sizes and in long task lists, which is key when students check tasks quickly between classes. We avoided serif fonts to improve readability, since sans serif shapes stay clearer on small phone screens and at a glance. Both fonts are mapped to the Material 3 type scale in our Figma file, so Space Grotesk covers Display and Headline roles while Rubik covers Body and Label roles with consistent sizes, weights and line heights across screens.

<img width="90%" alt="image" src="https://github.com/user-attachments/assets/ca9ba61c-e135-4319-9b5a-c1ac133e41d9" />

---

### Icons

For the icons in our app, we're utilising the [Material symbols & icons](https://fonts.google.com/icons) from Google fonts, that are directly integrated in the Material Design system to maintain consistency on the appearance of the app, rather than using other external sources of icons.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/efab7909-5514-43fb-91b1-eb79400ef784" />

---

### Images & Illustrations

First of all, the Juggle logo is derived from the app’s name itself. In addition, the two "g"s have a loop, and that loop became two little balls that seem to be floating in the air, connected by a curved line, which captures the idea of juggling tasks without dropping any of them. The text is in lowercase, with simple, clean shapes, so it blends in with the rest of the app. The purple conveys a sense of seriousness and focus, which makes sense since it’s an app designed for college work, and the orange of the little balls adds a touch of energy, the same color used for important buttons and deadline notifications.

<img width="100%" alt="Brand" src="https://github.com/user-attachments/assets/dac6abca-1d75-4d57-a174-a4c5f1cb3cb5" />

---

### UI Prototype

- [Prototype Figma](https://www.figma.com/proto/6Mcb1OWzjhx3vTDsBddTSn/Android-App?node-id=168-2734&p=f&t=PJKvDScJaZzLVhJx-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=168%3A2734)

- [Video Prototype](https://youtu.be/XD4iKViKcDU)

---

### Navigational Patterns

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/24a03b81-b0c3-4027-9579-bab82accac6c" />

**1. Navigation Drawer:**
The Navigation Drawer is a side menu that gives access to sections that do not need to be constantly visible. We chose it, for example, to organize the user's different groups and projects without taking up permanent space in the interface. Since students may participate in several group projects at the same time, the drawer makes it easy to switch between groups and see relevant information, such as pending tasks, while keeping the main screen clean and focused.

**2. Navigation Bar:**
The Navigation Bar is a persistent menu at the bottom of the screen that provides quick access to the app's main destinations. We chose it for Juggle's four main sections Home, Tasks, Groups, and Calendar because these are areas students are likely to access frequently. Keeping them always available makes it easier to move between personal tasks, group work, and deadlines, reducing the effort required to manage different aspects of a project.

**3. App Bar:**
The App Bar is the top section of the interface that provides consistent access to important information or actions. We use it mainly to display the Juggle identity and the user's profile, creating a consistent point of reference throughout the app without taking attention away from the student's work. This helps maintain a simple and recognizable interface while still giving users quick access to their account.

**4. Tabs:**
Tabs allow related content to be divided into different views within the same screen. We chose them for Upcoming Tasks and Recent Activity because students need both to plan their work and understand what has happened in their groups, but this type of information does not need separate screens. This allows users to quickly switch between planning and monitoring their group activity without adding unnecessary navigation.

**5. Bottom Sheet:** 
A Bottom Sheet is a panel that appears from the bottom of the screen to provide additional actions or information without leaving the current context. We use it for Juggle's Quick Actions, such as adding a task or creating a new group, because these are frequent actions that should be easy to access but do not need to permanently occupy space on the Home screen. This allows students to quickly perform common group-work actions while keeping the main interface clean and focused.


---