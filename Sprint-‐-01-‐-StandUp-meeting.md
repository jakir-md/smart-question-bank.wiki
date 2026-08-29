# Daily Standup Notes

## 1. Meeting Details

| Attribute | Details |
| :--- | :--- |
| **Sprint** | Sprint 01 |
| **Date** | Day 01 |
| **Facilitator** | Scrum Master |
| **Timebox** | 15 Minutes (10:00 AM – 10:15 AM) |
| **Attendance** | Full Engineering Team |

---

## 2. Sprint Goal Alignment

> **Sprint Goal:** Establish the end-to-end foundation of the platform by enabling secure user onboarding, initial curriculum discovery on the home screen, and core administrative capabilities to ingest questions and organize them into an exam paper.

* **Status:** On Track 🟢
* **Focus Area Today:** Clear the PR review and QA pipeline so completed core stories can move to **Done**, while advancing the remaining Sprint Backlog items (Home Subjects & Exam Builder).

---

## 3. Sprint Board Status Snapshot

```text
[To Do] ──> [In Progress] ──> [In Review / QA] ──> [Done]
                                  │
                                  ├── QB-SP1-01 (Auth & RBAC)
                                  ├── QB-SP1-02 (User Onboarding)
                                  └── QB-SP1-03 (MCQ & CQ Ingestion)
```

| Ticket ID | Work Item | Assigned To | Status | Story Points |
| :--- | :--- | :--- | :--- | :--- |
| `QB-SP1-01` | Auth & Authorization (RBAC) | Dev Team | **In Review / QA** | 5 |
| `QB-SP1-02` | User Onboarding Flow | Dev Team | **In Review / QA** | 3 |
| `QB-SP1-03` | Question Ingestion (MCQ & CQ) | Dev Team | **In Review / QA** | 8 |
| `QB-SP1-04` | Display Subjects on Home Screen | Dev Team | In Progress | 3 |
| `QB-SP1-05` | Exam Builder Engine (MVP) | Dev Team | In Progress / Next Up | 8 |

---

## 4. Team Updates (3-Question Format)

### Ticket Group A: In Review / QA Pipeline

#### 1. Authentication & Authorization (RBAC) — `QB-SP1-01`
* **Yesterday:** Completed JWT access/refresh token handling, password hashing, and role-based route middleware..
* **Today:** Address incoming review comments from peer review; assist QA in verifying role-based redirects (`STUDENT` vs `ADMIN`).
* **Blockers / Risks:** None. Waiting on final PR approval and staging verification.

#### 2. User Onboarding Flow — `QB-SP1-02`
* **Yesterday:** Implemented academic selection wizard (Class, NCTB Version, Group) and route guard integration. Created PR `#15`.
* **Today:** Verify edge cases with QA (e.g., handling uncompleted onboarding state after page refresh).
* **Blockers / Risks:** Depends on `QB-SP1-01` merge into staging for combined end-to-end testing.

#### 3. Question Ingestion System (MCQ & CQ) — `QB-SP1-03`
* **Yesterday:** Finished both MCQ (single correct answer + marks) and CQ (Uddipok + ক, খ, গ, ঘ sub-question breakdown) creation endpoints and admin input UI. Opened PR `#16`.
* **Today:** Run tests on staging with sample NCTB question sets; verify input validation (e.g., CQ marks tallying up to 10).
* **Blockers / Risks:** Need QA verification for rich-text/formula rendering in Uddipok stems.

---

## 5. Impediments & Action Items

| Action Item | Owner | Target Completion | Status |
| :--- | :--- | :--- | :--- |
| Complete peer code reviews | Reviewers | Today by 2:00 PM | Open |
| Deploy merged branches to staging environment | DevOps / Lead | Today by 3:30 PM | Pending PR Approval |
| Seed sample Class 9–10 Physics CQ & MCQ test data in staging for QA | Content / Dev | Tomorrow morning | Scheduled |