# Usage

The **Smart Question Bank** is designed to help Bangladeshi students prepare for academic and competitive examinations through intelligent question management, practice, and performance analysis.

The system supports two primary user roles:

* **Student**
* **Administrator**

Each role has its own set of features and responsibilities.

---

# Student Workflow

## 1. User Registration and Login

A student begins by creating an account or logging in with existing credentials.

### Registration

* Create a new account using a valid email address and password.
* Complete the registration process.

### Login

* Enter registered email and password.
* The system validates the credentials.
* Upon successful authentication, the user is redirected to the **Student Dashboard**.
* If authentication fails, an appropriate error message is displayed.

### Result

* Access to personalized practice sessions.
* Saved progress and history.
* Performance statistics and recommendations.

---

## 2. Dashboard

After logging in, students can:

* View available subjects.
* Browse chapters and topics.
* Access recent practice history.
* Monitor overall performance.
* Receive recommendations for weak topics.

---

## 3. Selecting a Subject and Topic

Students configure their practice session by selecting:

* **Subject** (e.g., Mathematics, Physics, ICT)
* **Chapter/Topic**
* **Difficulty Level**

  * Easy
  * Medium
  * Hard
* **Number of Questions**

The system retrieves matching questions from the database.

### Result

A customized question set is generated for practice.

---

## 4. Solving Questions

Students answer questions one at a time.

During the session, the system:

* Records selected answers.
* Tracks time (optional timed mode).
* Prevents invalid submissions.
* Allows navigation between questions (if enabled).

---

## 5. Submitting the Practice Session

Once the student submits the practice session, the system:

* Evaluates all answers.
* Calculates the total score.
* Displays correct and incorrect answers.
* Shows explanations (when available).
* Saves the attempt in the student's history.

### Result

Students receive immediate feedback on their performance.

---

## 6. Performance Analysis

The application analyzes previous practice sessions and displays:

* Overall accuracy
* Topic-wise performance
* Frequently incorrect topics
* Progress over time

This helps students identify weak areas and improve their preparation.

---

# Administrator Workflow

## 1. Administrator Login

Administrators log in using authorized credentials.

After successful authentication, they gain access to the **Administration Panel**.

---

## 2. Managing Questions

Administrators can:

* Add new questions
* Edit existing questions
* Delete outdated questions
* Upload questions in bulk
* Assign:

  * Subject
  * Chapter
  * Difficulty Level
  * Correct Answer

Before saving, the system validates all required fields.

---

## 3. Managing Subjects and Topics

Administrators can:

* Create new subjects
* Add chapters and topics
* Update existing information
* Remove obsolete entries

All changes are reflected immediately in the student interface.

---

## 4. Monitoring System Usage

Administrators can monitor:

* Total registered students
* Number of practice sessions
* Most attempted subjects
* Overall system statistics

These analytics help improve question quality and evaluate system usage.

---

# System Rules

The Smart Question Bank follows these rules:

* Only registered users can access personalized features.
* Authentication is required to access protected pages.
* Every question must belong to a valid subject and topic.
* Each question has exactly one correct answer.
* Student responses are saved only after successful submission.
* Administrators have permission to create, edit, and delete questions.
* Invalid login attempts are rejected with appropriate error messages.

---

# Typical User Flow

```text
Start
   │
   ▼
Login / Register
   │
   ▼
Student Dashboard
   │
   ▼
Select Subject
   │
   ▼
Select Topic & Difficulty
   │
   ▼
Generate Question Set
   │
   ▼
Answer Questions
   │
   ▼
Submit Answers
   │
   ▼
View Score & Explanations
   │
   ▼
Performance Analysis
   │
   ▼
End
```

---

# Summary

| Role              | Main Responsibilities                                          |
| ----------------- | -------------------------------------------------------------- |
| **Student**       | Register, practice questions, view scores, analyze performance |
| **Administrator** | Manage questions, subjects, topics, and monitor system usage   |

---

## Features at a Glance

### Student

* User Registration & Login
* Personalized Dashboard
* Subject & Topic Selection
* Practice Sessions
* Instant Evaluation
* Performance Analytics

### Administrator

* Secure Login
* Question Management
* Subject & Topic Management
* Bulk Question Upload
* System Monitoring
* Usage Statistics
