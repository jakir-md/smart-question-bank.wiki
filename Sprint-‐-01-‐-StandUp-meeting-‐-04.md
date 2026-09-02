# Daily Standup Notes

## 1. Meeting Details

| Attribute | Details |
| :--- | :--- |
| **Sprint** | Sprint 01 |
| **Date** | Day 04 |
| **Facilitator** | Scrum Master |
| **Timebox** | 15 Minutes (10:00 AM – 10:15 AM) |
| **Attendance** | Full Engineering Team |

---

## 2. Sprint Goal Alignment

> **Sprint Goal:** Continue strengthening the academic content and exam-building foundation of the platform by completing rich content and question discovery enhancements, while implementing class-based subject configuration and personalized subject display for students.

- **Status:** On Track 🟢
- **Focus Area Today:** Complete the recently finished question management enhancements and continue development of class-level subject configuration, student class identification, and class-based subject display.

---

## 3. Sprint Board Status Snapshot

```text
[To Do] ──> [In Progress] ──> [In Review / QC] ──> [Done]
                  │                                      │
                  ├── QB-SP1-09 (Configure Subjects for Class Levels)
                  ├── QB-SP1-10 (Identify Student's Class Level)
                  └── QB-SP1-11 (Display Class-Based Subjects) 
                                                         
                                      ├── QB-SP1-07 (Rich Text & Formula/Image Support)
                                      └── QB-SP1-08 (Question Search & Filter for Exam Builder)
```

| Ticket ID | Work Item | Type | Assigned To | Status | Timeline |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **QB-SP1-07** | Rich Text & Formula/Image Support | Enhancement | Dev Team | Done | 28 Aug – 2 Sept |
| **QB-SP1-08** | Question Search & Filter for Exam Builder | Enhancement | Dev Team | Done | 28 Aug – 2 Sept |
| **QB-SP1-09** | Configure Subjects for Class Levels | Enhancement | Dev Team | In Progress | 31 Aug – 2 Sept |
| **QB-SP1-10** | Identify Student's Class Level | Enhancement | Dev Team | In Progress | 1 Sept – 2 Sept |
| **QB-SP1-11** | Display Class-Based Subjects | Enhancement | Dev Team | In Progress | 1 Sept – 2 Sept |

---

## 4. Team Updates (3-Question Format)

### Ticket Group A: Completed

#### 1. Rich Text & Formula/Image Support — `QB-SP1-07`
- **Yesterday:** Completed the implementation and validation of rich text formatting, mathematical formula support, and image handling for question content.
- **Today:** No active development required. The feature has been completed and moved to Done after verification.
- **Blockers / Risks:** None.

#### 2. Question Search & Filter for Exam Builder — `QB-SP1-08`
- **Yesterday:** Completed question search and filtering functionality for the Exam Builder, including filtering based on relevant question information and metadata.
- **Today:** No active development required. The feature has been completed and moved to Done after verification.
- **Blockers / Risks:** None.

---

### Ticket Group B: In Progress

#### 3. Configure Subjects for Class Levels — `QB-SP1-09`
- **Yesterday:** Started configuring the subject structure according to different class levels and established the required relationship between classes and their available subjects.
- **Today:** Continue implementing subject configuration for each class level, verify subject mappings, and ensure administrators can manage class-specific subjects correctly.
- **Blockers / Risks:** No major blockers. Subject mapping requires validation against the defined academic structure.

#### 4. Identify Student's Class Level — `QB-SP1-10`
- **Yesterday:** Started implementing the mechanism for identifying the student's current class level from their academic profile and preference information.
- **Today:** Complete the class-level identification logic and test it with different student profiles to ensure the correct class level is determined consistently.
- **Blockers / Risks:** Depends on accurate student academic profile data being available.

#### 5. Display Class-Based Subjects — `QB-SP1-11`
- **Yesterday:** Started development of the class-based subject display functionality using the student's identified class level.
- **Today:** Continue integrating class-level identification with the subject display system and ensure that students see only the subjects configured for their respective class level.
- **Blockers / Risks:** Depends on `QB-SP1-09` subject configuration and `QB-SP1-10` class-level identification.

---

## 5. Impediments & Action Items

| Action Item | Owner | Target Completion | Status |
| :--- | :--- | :--- | :--- |
| Finalize subject configuration for each class level | Dev Team | 2 Sept | In Progress |
| Complete student class-level identification | Dev Team | 2 Sept | In Progress |
| Complete class-based subject display | Dev Team | 2 Sept | In Progress |
| Validate class-to-subject mappings | QA / Dev Team | 2 Sept | Pending |
| Test student-specific subject display | QA / Dev Team | 2 Sept | Pending |
| Prepare new enhancements for Review / QC | Dev Team | 2 Sept | Pending |
```