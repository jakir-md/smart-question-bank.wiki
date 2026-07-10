# Software Requirements Specification (SRS)

## Feature: Homepage Subject Display Based on Class Level

### Requirement ID
**SRS-HMP-001**

---

## 1. Introduction

### 1.1 Purpose
The purpose of this feature is to provide Students, Teachers, and Moderators with a homepage that displays only the subjects applicable to their selected or assigned class level according to the **Bangladesh National Curriculum (NCTB)**. This enables users to quickly access the appropriate subject question banks while preventing access to irrelevant subjects.

### 1.2 Scope
This feature applies to the **Smart Question Bank System** and supports the Bangladesh education system, including:

- Primary Education (Class 1–5)
- Secondary Education (Class 6–10)
- Secondary School Certificate (SSC)
- Higher Secondary Certificate (HSC)

The homepage shall dynamically display subjects based on curriculum configuration.

---

## 2. User Story

**As a** Student, Teacher, or Moderator

**I want** the homepage to display all subjects based on my selected or assigned class level

**So that** I can quickly access the relevant subjects and their question banks according to the Bangladesh National Curriculum.

---

## 3. Actors

| Actor | Description |
|--------|-------------|
| Student | Accesses subjects for the enrolled class level. |
| Teacher | Accesses subjects for assigned class levels. |
| Moderator | Reviews and manages question banks for assigned class levels. |

---

## 4. Functional Requirements

### FR-1: User Authentication
The system shall require users to authenticate before accessing the homepage.

**Priority:** High

---

### FR-2: Class Level Identification
The system shall determine the user's class level using one of the following methods:

- Assigned during registration
- Selected by the user
- Assigned by an administrator
- Determined by role permissions

Supported class levels include:

- Class 1
- Class 2
- Class 3
- Class 4
- Class 5
- Class 6
- Class 7
- Class 8
- SSC (Class 9–10)
- HSC (Class 11–12)

---

### FR-3: Display Subjects
The homepage shall display only the subjects configured for the selected or assigned class level.

---

### FR-4: Subject Card
Each subject shall be displayed as a clickable card containing:

- Subject Name
- Subject Icon (Optional)
- Subject Image (Optional)
- Subject Code (Optional)
- "Open Question Bank" action

---

### FR-5: Subject Navigation
When a user selects a subject, the system shall navigate to the corresponding Question Bank page.

---

### FR-6: Curriculum Mapping
The system shall maintain a configurable mapping between class levels and subjects according to the Bangladesh National Curriculum (NCTB).

Example:

| Class Level | Sample Subjects |
|--------------|----------------|
| Class 5 | Bangla, English, Mathematics, Science, Bangladesh & Global Studies, Religion, ICT |
| Class 6–8 | Bangla, English, Mathematics, Science, ICT, Bangladesh & Global Studies, Religion |
| SSC | Bangla, English, Mathematics, Physics, Chemistry, Biology, ICT, Higher Mathematics, Accounting, Finance, Business Entrepreneurship |
| HSC | Bangla, English, ICT, Physics, Chemistry, Biology, Higher Mathematics, Accounting, Finance, Management, Economics |

---

### FR-7: Dynamic Configuration
The homepage shall automatically reflect any changes made by administrators to the curriculum or subject mappings without requiring application updates.

---

## 5. Business Rules

| Rule ID | Business Rule |
|----------|---------------|
| BR-01 | A class level shall contain one or more subjects. |
| BR-02 | A subject may belong to multiple class levels. |
| BR-03 | Students shall only access subjects for their enrolled class. |
| BR-04 | Teachers and Moderators may access multiple class levels based on permissions. |
| BR-05 | Subject visibility shall be controlled through administrator configuration. |

---

## 6. Non-Functional Requirements

### Performance

- Homepage shall load within **2 seconds** under normal network conditions.
- Subject data shall be retrieved in less than **1 second**.

### Usability

- Responsive design for desktop, tablet, and mobile devices.
- Subject names shall support:
  - Bengali
  - English
  - Bilingual display (configurable)

### Reliability

- The displayed subjects shall always match the configured curriculum.

### Security

- Only authenticated users may access the homepage.
- Users shall only view subjects permitted for their assigned class level.
- Unauthorized access shall be denied.

---

## 7. Preconditions

- User is registered.
- User has successfully logged in.
- A class level has been assigned or selected.
- Subjects have been configured for that class level.

---

## 8. Postconditions

- Homepage displays only the relevant subjects.
- User can access the selected subject's Question Bank.

---

## 9. Acceptance Criteria

| ID | Acceptance Criteria |
|----|---------------------|
| AC-01 | **Given** a user has logged into the Smart Question Bank system, **When** the system identifies the user's selected or assigned class level, **Then** the homepage shall display only the subjects configured for that class level. |
| AC-02 | **Given** a user belongs to Class 5, **When** the homepage loads, **Then** only Class 5 subjects shall be displayed. |
| AC-03 | **Given** a Teacher has access to multiple class levels, **When** the Teacher selects a class, **Then** the homepage shall display subjects for the selected class only. |
| AC-04 | **Given** a Moderator is assigned to SSC, **When** the homepage loads, **Then** only SSC subjects shall be displayed. |
| AC-05 | **Given** a subject is selected, **When** the user clicks the subject card, **Then** the system shall navigate to the corresponding Question Bank. |
| AC-06 | **Given** no subjects are configured for a class level, **When** the homepage loads, **Then** the system shall display the message: **"No subjects are currently available for this class level."** |

---

## 10. Error Handling

| Scenario | Expected System Response |
|----------|--------------------------|
| User is not authenticated | Redirect to Login page |
| Invalid class level | Display "Invalid class level selected." |
| No subjects configured | Display "No subjects are currently available for this class level." |
| Database unavailable | Display "Unable to load subjects. Please try again later." |

---

## 11. Homepage Flow

```text
User Login
     │
     ▼
Determine User Role
     │
     ▼
Determine Assigned/Selected Class Level
     │
     ▼
Retrieve Subjects for Class
     │
     ▼
Display Homepage

+---------------------------+
| Bangla                    |
+---------------------------+
| English                   |
+---------------------------+
| Mathematics               |
+---------------------------+
| Science                   |
+---------------------------+
| ICT                       |
+---------------------------+

     │
     ▼
User Selects Subject
     │
     ▼
Open Question Bank
```

---

## 12. Dependencies

- Authentication Module
- User Management Module
- Role Management Module
- Class Level Management Module
- Subject Management Module
- Question Bank Module
- Bangladesh National Curriculum (NCTB) Configuration Module

---

## 13. Future Enhancements

- Support multiple curriculum versions (e.g., NCTB 2021, NCTB 2025).
- Filter subjects by education board or medium.
- Display recently accessed subjects.
- Show learning progress on subject cards.
- Recommend frequently used question banks.