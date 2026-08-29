
## 1. Sprint Overview

| Metric | Details |
| :--- | :--- |
| **Sprint Number** | Sprint 01 |
| **Sprint Duration** | 5 Days |
| **Sprint Span** | 28 August - 01 September |
| **Status** | Active |
| **Primary Framework** | Scrum / Agile |

---

## 2. Sprint Goal

> **Establish the end-to-end foundation of the platform by enabling secure user onboarding, initial curriculum discovery on the home screen, and core administrative capabilities to ingest questions and organize them into an exam paper.**

---

## 3. Team Capacity & Velocity

* **Total Engineers:** 5 Full-Stack / Backend / Frontend
* **Estimated Available Hours:** ~50 - 60 hrs
* **Target Committed Story Points:** ~26–30 Points

---

## 4. Sprint Backlog & Deliverables

### Item 1: Authentication & Authorization (RBAC)
* **Ticket ID:** `QB-SP1-01`
* **Type:** Feature / Core Foundation
* **Story Points:** 5
* **Assignee(s):** TBD (Self-Assigned)
* **Branch Pattern:** `feat/authentication-authorization`
* **Description:** As a user (Student, Teacher, Admin), I want to register, log in, and receive secure role-based session tokens so that access to platform resources is strictly protected.
* **Key Tasks:**
  * [ ] Setup Auth tables / schemas (Users, Roles, RefreshTokens).
  * [ ] Implement registration and login API endpoints with password hashing (bcrypt).
  * [ ] Issue JWT access tokens + HTTP-only secure refresh cookie strategy.
  * [ ] Implement RBAC middleware for protected routes (`ROLE_ADMIN`, `ROLE_STUDENT`, `ROLE_TEACHER`).
  * [ ] Build responsive Login & Sign-up forms with client-side validation.

---

### Item 2: User Onboarding Flow
* **Ticket ID:** `QB-SP1-02`
* **Type:** Feature
* **Story Points:** 3
* **Assignee(s):** TBD (Self-Assigned)
* **Branch Pattern:** `feat/QB-SP1-02-user-onboarding`
* **Description:** As a newly registered student, I want to select student's name + my class/grade, during my first session so that the platform personalizes my academic content.
* **Key Tasks:**
  * [ ] Add `isOnboarded` flag and academic profile fields to User schema.
  * [ ] Build `PATCH /api/v1/users/me/onboarding` endpoint.
  * [ ] Implement frontend route-guard redirecting un-onboarded users to `/onboarding`.
  * [ ] Build onboarding form wizard (Class -> Group/Track -> Confirmation).

---

### Item 3: Question Ingestion System (MVP: Taxonomy & Questions)
* **Ticket ID:** `QB-SP1-03`
* **Type:** Feature / Administrative Engine
* **Story Points:** 8
* **Assignee(s):** TBD (Self-Assigned)
* **Branch Pattern:** `feat/QB-SP1-03-question-ingestion`
* **Description:** As a Content Admin, I want to create and store curriculum taxonomy (Class, Subject, Chapter, Topic) and input MCQ and CQ (Creative Questions with Uddipok) items with marks and answer keys so that they are available in the question bank.
* **Key Tasks:**
  * [ ] Create relational schemas for Taxonomy (`classes`, `subjects`, `chapters`, `topics`) and Questions (`mcq_questions`, `cq_questions`).
  * [ ] Implement CRUD APIs for taxonomy management.
  * [ ] Implement Question Ingestion API:
    * MCQ: Question stem, 4 options, correct answer key, marks, explanation.
    * CQ: Uddipok stem, sub-questions (ক, খ, গ, ঘ), marks distribution (1, 2, 3, 4).
  * [ ] Build Admin Question Ingestion UI form with tag selector (e.g., Board, Year).

---

### Item 4: Display Subjects on Home / Student Screen
* **Ticket ID:** `QB-SP1-04`
* **Type:** Feature / Frontend Discovery
* **Story Points:** 3
* **Assignee(s):** TBD (Self-Assigned)
* **Branch Pattern:** `feat/QB-SP1-04-home-subject-listing`
* **Description:** As an onboarded student, I want to view all relevant subjects mapped to my enrolled class and group on the dashboard/home screen so that I can easily navigate into topics.
* **Key Tasks:**
  * [ ] Expose `GET /api/v1/curriculum/subjects` filtered by the authenticated student's profile.
  * [ ] Build dashboard subject grid/cards with icons and progress indicators.
  * [ ] Handle loading, empty, and error fallback UI states.

---

### Item 5: Exam Builder Engine (Creation & Question Selection)
* **Ticket ID:** `QB-SP1-05`
* **Type:** Feature / Exam Module
* **Story Points:** 8
* **Assignee(s):** TBD (Self-Assigned)
* **Branch Pattern:** `feat/QB-SP1-05-exam-builder-mvp`
* **Description:** As an Admin / Teacher, I want to create an exam profile (Title, Subject, Total Marks, Duration) and pick ingested questions from the bank so that a customized exam paper is assembled.
* **Key Tasks:**
  * [ ] Create `exams` and `exam_questions` join schema.
  * [ ] Implement `POST /api/v1/exams` (create draft exam metadata).
  * [ ] Build searchable question-picker drawer/modal with filters (Class, Subject, Chapter, Type).
  * [ ] Implement endpoint to attach selected questions to the exam and compute total aggregated marks.
  * [ ] Build exam summary preview screen showing selected questions and total mark tally.

---

## 5. Definition of Ready (DoR) Checklist

Before a ticket is moved into **In Progress**, it must satisfy:
- [x] Clear business value statement (**As a... I want to... So that...**).
- [x] Testable Gherkin-style Acceptance Criteria defined.
- [x] Dependencies and DB schema modifications documented.
- [x] Estimated in story points by the development team.

---

## 6. Definition of Done (DoD) Checklist

A story is marked **Done** only when:
- [x] Peer code review completed with at least 1 approval.
- [x] Unit/integration tests written and passing in the CI pipeline.
- [x] No critical or high-severity linter/type errors.
- [x] Verified in the local or staging environment against all acceptance criteria.
- [x] Branch merged to `main` (or `develop`) and feature branch deleted.

---

## 7. Sprint Ceremonies Schedule

| Ceremony | Schedule | Duration | Purpose |
| :--- | :--- | :--- | :--- |
| **Daily Standup** | Mon–Fri, 10:00 AM | 15 mins | Sync on progress, identify blockers, protect Sprint Goal. |
| **Backlog Refinement** | Mid-Sprint (Day 03) | 45 mins | Clarify and size incoming items for Sprint 02. |
| **Sprint Review / Demo** | Final Day (Day 5), 10:00 PM | 45 mins | Demonstrate working increments to stakeholders. |
| **Sprint Retrospective**| Final Day (Day 5), 10:00 PM | 45 mins | Inspect team processes and commit to 1–2 action items. |