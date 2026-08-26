# Scrum Team Alignment & Project Setup Meeting

**Date & Time:** August 26, 2026 | 10:30 AM  
**Platform:** Online (Discord)  
**Meeting Chair:** Md. Jakir Hossain  
**Note Taker:** Maimuna Tasnim Nusaiba  
**Purpose:** Establish official Scrum role allocations, define workflow rules, set sprint guidelines, and confirm tool integration for Sprint 1 kickoff.  

### Attendance List
* **Product Owner:** Md. Jakir Hossain
* **Scrum Master:** Md. Rakibul Islam
* **Development Team:**
  * Maimuna Tasnim Nusaiba
  * Md. Abtahi Abid
  * Md. Mehedi Hasan

---

## Official Agile Role Allocation

* **Product Owner — Md. Jakir Hossain**
  * Responsible for maximizing product value, owning the Product Vision, managing and ordering the Product Backlog, defining acceptance criteria, and granting final feature acceptance.
* **Scrum Master — Md. Rakibul Islam**
  * Responsible for Agile facilitation, establishing Daily Stand-up cadences, removing development blockers, and guiding sprint management.
* **Development Team — Maimuna Tasnim Nusaiba, Md. Abtahi Abid, Md. Mehedi Hasan**
  * Responsible for system architecture, feature implementation, writing clean code, unit testing, and technical documentation.

---

## Meeting Agenda

1. **Role Confirmation & Responsibilities:** Clarifying the distinct duties of PO, SM, and Developers as per standard Scrum practices.
2. **Product Backlog Overview & Sprint Scope:** Setting the target to build one complete, fully functional feature during Sprint 1.
3. **Development Team Workflow & Git Branching Strategy:** Adopting the Model-View-Controller (MVC) architectural design pattern, establishing TypeScript coding conventions, TSDoc comments, and modular folder structure.
4. **Stand-up Cadence & Scrum Rules:** Setting up daily synchronization meetings and establishing communication protocols.

---

## Key Decisions & Workflow Standards

### Architectural Pattern & Technical Setup
* **MVC Consistency:** All mathematical and core feature classes must strictly follow the Model-View-Controller (MVC) folder structure to maintain separation of concerns and modularity.
* **Coding Standard & Documentation:** 
  * Source code must adhere to agreed TypeScript conventions with clean, descriptive naming.
  * Every class, constructor, and public method must include complete TSDoc (`typedoc`) comments.
* **Unit Testing:** Features must include unit test coverage before being marked ready for review.

### General Communication & Tools Protocol
* **Communication Channel:** All discussions, daily updates, and quick syncs must take place in designated Discord channels.
* **Task Tracking:** Task progress must be tracked dynamically across Trello and GitHub Boards.
* **Time Tracking:** Team members must log operational tasks using Toggl.
* **Documentation Hub:** SRS revisions and project setup notes will be maintained continuously on the GitHub Wiki.

---

## Stand-up Cadence & Scrum Rules

* **Frequency & Time:** Daily Stand-up occurs every working day at the same time and place (Discord).
* **Required Attendees:** Scrum Master and Development Team (Product Owner optional).
* **Format:** Brief, focused updates covering three points:
  1. What was completed yesterday?
  2. What will be completed today?
  3. Are there any blockers/impediments?

---

## Action Items / Task List

### Scrum Master Tasks
- [ ] Set up the official Sprint 1 board on Trello and link it to GitHub.
- [ ] Confirm daily Discord Stand-up schedule and send channel invites to all team members.
- [ ] Verify that Toggl time-tracking workspaces are configured for the team.

### Development Team Tasks
- [ ] Clone the repository locally and verify the base TypeScript/MVC directory structure.
- [ ] Review assigned user stories and SRS documentation on the GitHub Wiki.
- [ ] Set up local environments and test unit testing suites.
- [ ] Ensure TSDoc comment generators are active in IDE settings.

---

## Rules of Engagement

* **Communication:** Use designated Discord channels for general updates and technical discussion. Avoid fragmented communication off-platform.
* **Deadlines & Visibility:** Maintain real-time task status updates on Trello and log worked hours via Toggl.
* **Escalating Blockers:** If a developer encounters a technical or process blocker lasting more than 4 hours, notify the Scrum Master immediately during or outside the daily stand-up.
* **Scope Changes & Final Acceptance:** Any modifications to feature scope or acceptance criteria must be approved directly by the Product Owner (Md. Jakir Hossain).

---

## Meeting Outcome

The team unanimously agreed to adopt the MVC architectural pattern and approved the operational workflow across GitHub, Trello, Discord, and Toggl. Role allocations were confirmed, and Sprint 1 will officially proceed with building, testing, documenting, and committing one complete product feature.