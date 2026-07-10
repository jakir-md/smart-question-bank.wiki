# Software Requirements Specification (SRS)

## Feature: Exam Evaluation Timeframe Management

---

## 1. Introduction

### 1.1 Purpose

This feature enables teachers or exam evaluators to evaluate students' examination scripts only within a predefined evaluation timeframe. The system ensures that evaluations are completed according to the institution's examination schedule and prevents unauthorized evaluation outside the approved period.

This feature is designed for educational institutions in Bangladesh, including schools, colleges, madrasas, and universities.

### 1.2 Scope

The Exam Evaluation Timeframe Management module shall allow:

- Administrators to configure evaluation start and end times.
- Teachers to evaluate assigned student examination scripts during the active evaluation period.
- The system to restrict evaluation outside the configured timeframe.
- Teachers to submit marks and automatically calculate final results.
- Administrators to reopen an expired evaluation period when necessary.

---

# 2. Stakeholders

| Stakeholder | Responsibility |
|-------------|----------------|
| Administrator | Configure and manage evaluation periods, reopen evaluation periods |
| Teacher / Exam Evaluator | Evaluate assigned examination scripts and submit marks |
| Student | Receive evaluated results (outside the scope of this feature) |

---

# 3. Business Rules

| Rule ID | Business Rule |
|----------|---------------|
| BR-01 | Every examination must have one evaluation timeframe. |
| BR-02 | Only administrators can configure evaluation start and end times. |
| BR-03 | Teachers may evaluate examinations only during the active evaluation period. |
| BR-04 | Teachers cannot modify or submit marks after the evaluation period expires. |
| BR-05 | Administrators may reopen the evaluation period by defining a new end date and time. |
| BR-06 | All evaluation and reopening activities must be recorded in the audit log. |
| BR-07 | All system date and time values shall use Bangladesh Standard Time (BST, UTC+6). |

---

# 4. Functional Requirements

## FR-1 Configure Evaluation Timeframe

### Description

The system shall allow an administrator to configure the evaluation schedule for an examination.

### Actors

- Administrator

### Preconditions

- Administrator is authenticated.
- Examination exists.

### Inputs

- Examination
- Evaluation Start Date & Time
- Evaluation End Date & Time

### Process

1. Administrator selects an examination.
2. Administrator enters the evaluation start date and time.
3. Administrator enters the evaluation end date and time.
4. The system validates:
   - End date/time must be later than the start date/time.
   - The timeframe does not conflict with existing configurations for the same examination.
5. The system saves the evaluation schedule.

### Postconditions

- Evaluation timeframe is created successfully.

---

## FR-2 Evaluate Examination During Active Period

### Description

The system shall allow teachers to evaluate assigned examination scripts during the active evaluation period.

### Actors

- Teacher / Exam Evaluator

### Preconditions

- Teacher is authenticated.
- Teacher is assigned to the examination.
- Evaluation timeframe is active.

### Process

1. Teacher opens the assigned examination.
2. The system verifies the current date and time.
3. If the evaluation period is active:
   - The evaluation form is displayed.
   - Teacher enters marks.
   - Teacher may save progress.
   - Teacher submits the evaluation.

### Postconditions

- Evaluation is completed successfully.

---

## FR-3 Restrict Evaluation Outside the Timeframe

### Description

The system shall prevent teachers from evaluating examinations before the evaluation period starts or after it ends.

### Actors

- Teacher / Exam Evaluator

### Preconditions

Current date and time is either:

- Before the evaluation start time, or
- After the evaluation end time.

### Process

1. Teacher attempts to access an examination.
2. The system checks the current date and time.
3. If outside the permitted period:
   - Evaluation form remains read-only or inaccessible.
   - Editing is disabled.
   - Submission is blocked.

### System Message

> **"The evaluation period for this examination is currently closed. Please contact the administrator for assistance."**

---

## FR-4 Submit Evaluation

### Description

The system shall save submitted marks and calculate the student's final result.

### Actors

- Teacher / Exam Evaluator

### Preconditions

- Evaluation period is active.
- Marks have been entered.

### Process

1. Teacher reviews the marks.
2. Teacher clicks **Submit**.
3. The system validates:
   - Required marks are entered.
   - Marks are within the permitted range.
4. The system saves the evaluation.
5. The system calculates:
   - Total marks
   - Percentage
   - Grade (if applicable)
6. Evaluation status changes to **Evaluated**.

### Postconditions

- Marks are saved successfully.
- Final result is calculated.

---

## FR-5 Reopen Evaluation Period

### Description

The system shall allow an administrator to reopen an expired evaluation period.

### Actors

- Administrator

### Preconditions

- Evaluation period has expired.

### Inputs

- New Evaluation End Date
- New Evaluation End Time

### Process

1. Administrator selects the examination.
2. Administrator chooses **Reopen Evaluation**.
3. Administrator enters the new end date and time.
4. The system validates the new timeframe.
5. The system updates the evaluation schedule.
6. Assigned teachers regain evaluation access.

### Postconditions

- Evaluation period is reopened successfully.

---

# 5. Non-Functional Requirements

## Performance

- Permission validation shall complete within **2 seconds**.
- Evaluation submission shall complete within **5 seconds**.

### Security

- Only authenticated users may access the system.
- Only assigned teachers can evaluate examination scripts.
- Only administrators can configure or reopen evaluation periods.
- All evaluation activities shall be logged.

### Availability

- The module shall be available 24 hours a day except during scheduled maintenance.

### Reliability

- The system shall prevent duplicate evaluation submissions.

### Audit Trail

The system shall log:

- Teacher ID
- Student ID
- Examination ID
- Submission timestamp
- Marks submitted
- Updated marks after reopening
- Administrator reopening actions

---

# 6. Validation Rules

| Rule ID | Validation Rule |
|----------|-----------------|
| VR-01 | Evaluation end date/time must be later than the start date/time. |
| VR-02 | Marks must be within the configured maximum marks. |
| VR-03 | Only assigned teachers can evaluate examination scripts. |
| VR-04 | Evaluation cannot be submitted after the evaluation deadline unless the period has been reopened. |
| VR-05 | The new evaluation end date must be later than the previous end date when reopening. |

---

# 7. Acceptance Criteria

## AC-01 Configure Evaluation Timeframe

**Given**

An administrator has configured an evaluation start time and end time.

**When**

The evaluation period becomes active.

**Then**

- Teachers can access assigned examination scripts.
- Teachers can evaluate students.
- Teachers can save and submit marks.

---

## AC-02 Restrict Evaluation Outside the Timeframe

**Given**

The evaluation period has not started or has already ended.

**When**

A teacher attempts to evaluate an examination.

**Then**

- The system prevents access to the evaluation form.
- Editing is disabled.
- Submission is blocked.
- The system displays an appropriate notification.

---

## AC-03 Submit Evaluation

**Given**

The teacher has completed the evaluation.

**When**

The teacher submits the marks.

**Then**

- The system validates the entered marks.
- Marks are saved successfully.
- Final marks and grades are calculated.
- Evaluation status changes to **Evaluated**.
- A confirmation message is displayed.

---

## AC-04 Reopen Evaluation

**Given**

The evaluation period has ended.

**When**

An administrator reopens the evaluation period by defining a new end date and time.

**Then**

- Authorized teachers can continue evaluating assigned examination scripts.
- Teachers can submit evaluations until the revised deadline.
- The system records the reopening activity in the audit log.

---

# 8. Error Messages

| Scenario | Message |
|----------|---------|
| Evaluation period has not started | The evaluation period has not started yet. |
| Evaluation period has ended | The evaluation period has ended. Please contact the administrator. |
| Unauthorized teacher | You are not authorized to evaluate this examination. |
| Invalid marks | Entered marks are outside the allowable range. |
| Successful submission | Evaluation submitted successfully. |
| Evaluation reopened | Evaluation period has been reopened successfully. |

---

# 9. Bangladesh-Specific Considerations

- The feature supports educational institutions in Bangladesh, including schools, colleges, madrasas, and universities.
- Evaluation schedules follow the institution's approved academic calendar and examination routine.
- All timestamps use **Bangladesh Standard Time (BST, UTC+6)**.
- The system should support institutional grading policies, including GPA, CGPA, or custom grading schemes where applicable.