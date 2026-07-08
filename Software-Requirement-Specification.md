 


# 1. Introduction
---

### 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) document is to define the functional and non-functional requirements for SmartQuestionBank, a question bank and exam management system. This document is being completed incrementally by team members, with each functional requirement (FR) section added as it is completed.

### 1.2 Intended Audience
- **Developers:** To understand the functional requirements needed to build the system.
- **Testers:** To design test cases based on the specified requirements.
- **Project Supervisor:** To verify that the SRS reflects the intended scope of the project.

### 1.3 Intended Use
This SRS will guide the design, implementation, and testing of SmartQuestionBank, and will be updated as each team member completes their assigned functional requirement section.

### 1.4 Product Scope
SmartQuestionBank is a platform for managing and delivering exam questions, supporting user authentication, subscription-based access, and question bank management.

### 1.5 Risk Definition
- **Data Security and Privacy:** User account and exam data must be protected from unauthorized access.
- **User Authentication and Access Control:** Unauthorized access could lead to data tampering or misuse.

---

# 2. Overall Description

### 2.1 User Classes and Characteristics

#### Student
- Registers, logs in, and manages their account.
- Subscribes to Basic or Premium plans.
- Accesses question bank content based on their subscription.

#### Admin
- Manages subscription plans and pricing.
- Manages question bank content.
- Has full control over the system.

<!--
### 2.2 User Needs
TODO: Write user needs here
-->

### 2.2 Operating Environment
The system shall be a web-based application, accessible through standard modern web browsers, with a backend server and database.

### 2.3 Constraints
- Passwords must be stored using secure hashing methods.
- Access to features must be restricted according to user role and subscription plan.

### 2.4 Assumptions
- Users have consistent internet access while using the system.
- Subscription plan features are defined and maintained by the Admin.

---

# 3. Requirements

### 3.1 Functional Requirements

### Module 1: Authentication & Authorization

### SRS-1.1 Registration
**User Story:** As a new user, I want to register an account with my role-appropriate details, so that I can access SmartQuestionBank according to my role (Admin, Teacher, or Student).

**Success Criteria:**
 - (a) The registration form validates all required fields (name, email, password, role) before submission.
  - (b) The system checks that the email is not already registered.
  - (c) A verification email/OTP is sent to confirm the account before it becomes active.
  - (d) Upon successful verification, a confirmation message is displayed and the user is redirected to login.

**Failure:** Display message
- (a) "Email already registered."
- (b) "Invalid or incomplete registration details."
- (c) "Verification failed -- please try again."
- (d) "System error -- unable to complete registration."

### SRS-1.2 Login and Lockout
**User Story:** As a registered user, I want to log in securely and have my account temporarily locked after repeated failed attempts, so that my account is protected against brute-force attacks.

**Success Criteria:**
- (a) Valid credentials grant access to the role-specific dashboard.
- (b) After a defined number of consecutive failed login attempts, the account is temporarily locked.
- (c) The user is notified of the remaining attempts before lockout occurs.
- (d) A lockout notification (with unlock time or recovery option) is shown once locked.

**Failure:** Display message
- (a) "Incorrect email or password."
- (b) "Account temporarily locked due to multiple failed attempts. Try again after [time]."
- (c) "System error -- unable to process login."

### SRS-1.3 Forgot Password and Recovery
**User Story:** As a user, I want to reset my forgotten password through a secure recovery process, so that I can regain access to my account without compromising its security.

**Success Criteria:**
- (a) The user can request a password reset link/OTP via their registered email.
- (b) The reset link/OTP expires after a limited time window.
- (c) The user can set a new password meeting the system's password policy.
- (d) A confirmation is shown and the user can log in with the new password.

**Failure:** Display message
- (a) "Email not found."
- (b) "Reset link/OTP expired -- please request a new one."
- (c) "Password does not meet security requirements."
- (d) "System error -- unable to reset password."

### SRS-1.4 Setup Verification (Inactivity)
**User Story:** As a user, I want my session to require re-verification after a period of inactivity, so that an idle, unattended session cannot be misused by someone else.

**Success Criteria:**
- (a) After a defined period of inactivity, the session is automatically locked or logged out.
- (b) The user is prompted to re-authenticate to resume the session.
- (c) Any unsaved work is preserved where possible before the session locks.

**Failure:** Display message
- (a) "Session expired due to inactivity. Please log in again."
- (b) "Re-authentication failed."
- (c) "System error -- unable to verify session."

### SRS-1.5 Setup Verification (New Device)
**User Story:** As a user, I want to verify my identity when logging in from a new or unrecognized device, so that my account stays protected even if my password is compromised.

**Success Criteria:**
- (a) The system detects logins from a previously unrecognized device.
- (b) The user receives a verification prompt (email/OTP) before access is granted.
- (c) Upon successful verification, the device may optionally be marked as trusted.
- (d) The user is notified by email of the new-device login attempt.

**Failure:** Display message
- (a) "Device verification failed."
- (b) "Verification code expired or incorrect."
- (c) "System error -- unable to verify device."

### SRS-1.6 Admin Mandatory 2FA
**User Story:** As an Admin, I want to be required to use two-factor authentication (2FA) to log in, so that administrative access to the system is protected by an additional security layer.

**Success Criteria:**
- (a) 2FA setup is mandatory for all admin accounts and cannot be skipped.
- (b) Admin login requires both password and a valid 2FA code before access is granted.
- (c) Admins can regenerate backup codes in case they lose access to their 2FA device.

**Failure:** Display message
- (a) "2FA setup required before continuing."
- (b) "Invalid or expired 2FA code."
- (c) "System error -- unable to verify 2FA."

### SRS-1.7 View and Manage Session
**User Story:** As a user, I want to view and manage all my active sessions across devices, so that I can detect and terminate any session I don't recognize.

**Success Criteria:**
- (a) The user can view a list of active sessions with device, location, and last-active time.
- (b) The user can terminate any individual session remotely.
- (c) The user can terminate all sessions except the current one with a single action.
- (d) A confirmation message is shown after a session is terminated.

**Failure:** Display message
- (a) "Unable to load active sessions."
- (b) "Failed to terminate session."
- (c) "System error -- please try again later."

### SRS-1.8 Exam Session and Access Protection During Active Test
**User Story:** As a student taking an exam, I want my exam session to be continuously protected against interruptions, disconnects, and unauthorized access, so that my progress is never lost and the exam's integrity is maintained.

**Success Criteria:**
- (a) The system performs continuous, proactive auto-save of exam progress at short, regular intervals (not only on manual submission).
- (b) If the connection drops or the browser/app crashes, the student can resume the exam from the last auto-saved state without data loss.
- (c) Access to the exam is restricted to the enrolled, authenticated student only; concurrent logins to the same exam session are blocked.
- (d) Any attempt to access exam content from an unauthorized session or after the exam window closes is denied and logged.

**Failure:** Display message
- (a) "Unable to save progress -- retrying automatically."
- (b) "Session conflict detected -- this exam is already active on another device."
- (c) "Exam access denied -- session expired or unauthorized."
- (d) "System error -- please contact your exam committee."

### SRS-1.9 Restricted Access by Role
**User Story:** As a system, I want to restrict access to features, pages, and data strictly according to the user's assigned role, so that users can only perform actions they are authorized for.

**Success Criteria:**
- (a) Each user is assigned exactly one role (e.g. Admin, Teacher, Student) at any given time.
- (b) Role-based access control restricts navigation, API access, and data visibility according to the user's role.
- (c) Attempts to access restricted resources are blocked and logged.
- (d) Role changes take effect immediately without requiring re-login.

**Failure:** Display message
- (a) "Access denied -- insufficient permissions."
- (b) "Unauthorized action attempted."
- (c) "System error -- unable to verify access rights."
---

## Module 2: Subscription & Plan Management

### SRS-2.1 Plan Display & Comparison
**User Story:** As a user, I want to view and compare the available subscription plans side by side, so that I can choose the plan that best fits my needs.

**Success Criteria:**
- (a) All available plans are displayed with their features, limits, and pricing.
- (b) Plans are shown in a comparison layout highlighting differences between tiers.
- (c) The user's current plan is clearly marked.

**Failure:** Display message
- (a) "Unable to load plan details."
- (b) "Plan comparison unavailable."
- (c) "System error -- please try again later."

### SRS-2.2 Default Plan Auto-Assignment
**User Story:** As a new user, I want to be automatically assigned a default (free) plan upon registration, so that I can start using the system immediately without manual setup.

**Success Criteria:**
- (a) Upon successful registration, the default plan is assigned automatically with no extra steps.
- (b) The assigned plan and its limits are visible on the user's dashboard immediately after signup.

**Failure:** Display message
- (a) "Unable to assign default plan."
- (b) "System error -- please contact support."

### SRS-2.3 Feature Gating Engine
**User Story:** As a system, I want to restrict access to premium features based on the user's current plan, so that only entitled users can use paid features.

**Success Criteria:**
- (a) Every premium feature checks the user's active plan before granting access.
- (b) Access is revoked immediately if a plan is downgraded or expires.
- (c) Attempts to bypass gating are blocked and logged.

**Failure:** Display message
- (a) "This feature requires a higher plan."
- (b) "Unable to verify plan entitlement."
- (c) "System error -- please try again later."

### SRS-2.4 Plan Attribute Storage
**User Story:** As a system, I want to store and manage plan attributes (limits, features, pricing) in a structured, centralized way, so that plan details can be updated and enforced consistently across the platform.

**Success Criteria:**
- (a) Plan attributes are stored in a single structured source used by all modules that need to check plan limits.
- (b) Updates to plan attributes propagate consistently without requiring a full redeploy.
- (c) Historical plan attribute changes are logged for auditing.

**Failure:** Display message
- (a) "Unable to load plan configuration."
- (b) "Plan update failed."
- (c) "System error -- please try again later."

### SRS-2.5 Premium Content Lock Indicators
**User Story:** As a user, I want to see a clear visual indicator on locked premium content, so that I understand which features require an upgrade before I try to use them.

**Success Criteria:**
- (a) Locked content is visually marked (e.g. lock icon or badge) wherever it appears.
- (b) Hovering or tapping the locked indicator shows which plan is required.
- (c) Locked indicators update immediately if the user's plan changes.

**Failure:** Display message
- (a) "Unable to determine content access status."
- (b) "System error -- please try again later."

### SRS-2.6 Upgrade Prompt / Nudge
**User Story:** As a user on a free or lower-tier plan, I want to receive a contextual prompt when I try to access a premium feature, so that I am aware of the option to upgrade.

**Success Criteria:**
- (a) An upgrade prompt is shown when the user attempts to access a feature beyond their current plan.
- (b) The prompt clearly states which plan unlocks the feature and offers a direct upgrade action.
- (c) The user can dismiss the prompt and continue browsing without being forced to upgrade.

**Failure:** Display message
- (a) "Unable to load upgrade options."
- (b) "System error -- please try again later."
---

### 3.2 Non-Functional Requirements

#### Performance Requirements
 

#### Safety Requirements


#### Security Requirements
 

#### Software Quality Attributes
 