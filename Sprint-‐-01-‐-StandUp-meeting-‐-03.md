# Daily Standup Notes

## 1. Meeting Details

| Attribute | Details |
| :--- | :--- |
| **Sprint** | Sprint 01 |
| **Date** | Day 03 |
| **Facilitator** | Scrum Master |
| **Timebox** | 15 Minutes (10:00 AM – 10:15 AM) |
| **Attendance** | Full Engineering Team |

---

## 2. Sprint Goal Alignment

**Sprint Goal:** Enhance the question management and exam-building capabilities of the platform by supporting rich text, mathematical formulas, and images in questions, while providing efficient search and filtering functionality for selecting questions during exam creation.

**Status:** On Track 🟢  
**Focus Area Today:** Continue development and validation of the rich content support and question search/filter functionality, ensure compatibility with existing question data, and prepare the completed components for review and QC.

---

## 3. Sprint Board Status Snapshot

```text
[To Do] ──> [In Progress] ──> [In Review / QC] ──> [Done]
                  │
                  ├── QB-SP1-07 (Rich Text & Formula/Image Support)
                  └── QB-SP1-08 (Question Search & Filter for Exam Builder)
```

| Ticket ID | Work Item | Type | Assigned To | Status | Timeline |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **QB-SP1-07** | Rich Text & Formula/Image Support | Enhancement | Dev Team | In Progress | 28 Aug – 2 Sept |
| **QB-SP1-08** | Question Search & Filter for Exam Builder | Enhancement | Dev Team | In Progress | 28 Aug – 2 Sept |

---

## 4. Team Updates (3-Question Format)

### Ticket Group A: In Progress

#### 1. Rich Text & Formula/Image Support — QB-SP1-07
* **Yesterday:** Started implementation of rich text support for question content and answer fields. Worked on integrating formatting capabilities and preparing support for mathematical formulas and image insertion within question content.
* **Today:** Continue implementing formula and image rendering, validate formatting consistency between the question creation interface and question display, and test different combinations of text, formulas, and images.
* **Blockers / Risks:** No major blockers. Integration and rendering consistency across different question types require additional testing.

#### 2. Question Search & Filter for Exam Builder — QB-SP1-08
* **Yesterday:** Started development of the question search and filtering functionality for the Exam Builder. Defined the required search parameters and filtering criteria to help users quickly find suitable questions.
* **Today:** Implement search by question text and relevant metadata, add filters such as subject, chapter, topic, question type, difficulty, and marks, and integrate the filtering functionality with the Exam Builder question-selection workflow.
* **Blockers / Risks:** No major blockers. Performance and filter accuracy need to be validated with a larger question dataset.

---

## 5. Impediments & Action Items

| Action Item | Owner | Target Completion | Status |
| :--- | :--- | :--- | :--- |
| Complete rich text formatting implementation | Dev Team | 2 Sept | In Progress |
| Implement mathematical formula support | Dev Team | 2 Sept | In Progress |
| Implement image upload/insertion and rendering | Dev Team | 2 Sept | In Progress |
| Complete question search functionality | Dev Team | 2 Sept | In Progress |
| Implement question metadata filters | Dev Team | 2 Sept | In Progress |
| Test search and filtering with sample question data | QA / Dev Team | 2 Sept | Pending |
| Prepare completed features for Review / QC | Dev Team | 2 Sept | Pending |

---