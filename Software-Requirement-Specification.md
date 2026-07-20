 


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


### MODULE 3: USER ONBOARDING


#### FR-3.1: Onboarding Form Display

**User Story:**
As a newly registered Student, Teacher, or Moderator, I want to fill out an onboarding form so the system can create a complete profile for me.

**Success Criteria:**
- System displays an onboarding form after first login.
- Form fields include: Name, Age, Class Level, Role, Phone.
- All fields are clearly labeled.
- Class Level dropdown shows NCTB curriculum values.
- Role field shows: Student, Teacher, Moderator.
- Form is mobile-responsive.

**Failure Messages:**
- "Unable to load onboarding form. Please try again."
- "System error. Please try again later."

---

#### FR-3.2: Field Validation

**User Story:**
As a user, I want my inputs validated so only accurate and complete data is saved.

**Success Criteria:**
- All fields are required.
- Age must be between 5 and 100.
- Phone must be 11 digits starting with 01.
- Phone must be unique across all users.
- Validation runs on client side (instant feedback).
- Validation runs on server side (before saving).

**Failure Messages:**
- "Please fill in all required fields."
- "Age must be between 5 and 100."
- "Phone number is invalid. Must be 11 digits starting with 01."
- "This phone number is already registered."
- "System error. Please try again."

---

#### FR-3.3: Skip Onboarding for Existing Users

**User Story:**
As a returning user, I want to skip the onboarding form if I already completed it.

**Success Criteria:**
- System checks `is_onboarded` flag on every login.
- If true, skip form and redirect to dashboard.
- If false, show onboarding form.
- Flag becomes true after successful submission.

**Failure Messages:**
- "Unable to verify onboarding status. Please try again."
- "System error. Please contact support."

---

#### FR-3.4: Save Data to Profile

**User Story:**
As a user, I want my onboarding data saved to my profile.

**Success Criteria:**
- All fields saved to users table.
- Save operation is atomic (all or nothing).
- `is_onboarded` set to true after save.
- Data is immediately visible in profile.

**Failure Messages:**
- "Unable to save your information. Please try again."
- "Database error. Please contact support."

---

#### FR-3.5: Role-Based Redirection

**User Story:**
As a user, I want to go to my role-specific dashboard after onboarding.

**Success Criteria:**
- Student → `/student/dashboard`
- Teacher → `/teacher/dashboard`
- Moderator → `/moderator/panel`
- Redirection happens automatically.
- Welcome message is shown on dashboard.

**Failure Messages:**
- "Unable to determine your dashboard. Contact support."
- "Redirection failed. Please try again."

---

#### FR-3.6: Database Schema

**User Story:**
As an admin, I want onboarding data stored properly in the database.

**Success Criteria:**
- Users table has these columns:
  - name (string, required)
  - age (integer, 5-100)
  - class_level (string, required)
  - role (string, required)
  - phone (string, unique, required)
  - is_onboarded (boolean, default false)
- Phone column has unique constraint.
- Schema changes applied through migrations.

**Failure Messages:**
- "Unable to write to database."
- "Duplicate phone number detected."
- "System error."

---

### MODULE 4: PLAN ACTIVATION & AUTO DEACTIVATION

---

#### FR-4.1: Plan Purchase via Payment Gateway

**User Story:**
As a user, I want to purchase a plan through SSLCommerz or Stripe.

**Success Criteria:**
- System integrates SSLCommerz and Stripe.
- Plans and prices are shown clearly.
- User redirects to payment gateway.
- Payment status returns via callback and webhook.
- Payment session expires after 15 minutes.

**Failure Messages:**
- "Unable to initiate payment. Try again."
- "Payment declined."
- "Payment session expired."
- "Gateway unavailable."

---

#### FR-4.2: Plan Activation After Payment

**User Story:**
As a user, I want my plan activated immediately after payment.

**Success Criteria:**
- System activates plan upon payment confirmation.
- Activation happens within 5 seconds.
- User gains access to paid features.
- Notification shown on dashboard.

**Failure Messages:**
- "Payment succeeded but activation failed. Contact support."
- "Unable to confirm payment status."
- "System error during activation."

---

#### FR-4.3: Store Start Date & Due Date

**User Story:**
As a system, I want plan start and due dates stored.

**Success Criteria:**
- `start_date` = current time on activation.
- `due_date` = start_date + plan duration.
- Both stored in `user_plans` table.
- Duration stored in days.

**Failure Messages:**
- "Unable to save plan dates."
- "System error calculating due date."

---

#### FR-4.4: Auto Deactivation Using Cron Job

**User Story:**
As a system, I want expired plans deactivated automatically.

**Success Criteria:**
- Cron job runs every hour.
- Checks all active plans.
- If `due_date < NOW()`, status changes to 'expired'.
- Deactivation is logged in audit logs.

**Failure Messages:**
- "Cron job failed. Check logs."
- "Unable to update plan status."
- "Deactivation process failed."

---

#### FR-4.5: Show Plan Status on Dashboard

**User Story:**
As a user, I want to see my plan status and expiration date.

**Success Criteria:**
- Dashboard shows: plan name, status, expiration date.
- Status updates automatically.
- Expiring soon (7 days left) is highlighted.
- Information matches database.

**Failure Messages:**
- "Unable to load plan status."
- "Plan information unavailable."
- "System error. Please refresh."

---

#### FR-4.6: Admin Plan Management

**User Story:**
As an admin, I want to manage plans from the admin panel.

**Success Criteria:**
- Admin panel has Plan Management section.
- Can create, edit, disable plans.
- Configure price, duration, and features.
- Changes take effect immediately.
- Only admins can access.

**Failure Messages:**
- "Unable to save plan changes."
- "You are not authorized."
- "System error. Try again."

---




 ## Module 5: Homepage & Subject Navigation

### SRS-5.1 Homepage – Class-Based Subject Display
**User Story:** As a Student, Teacher, or Moderator, I want the homepage to display all subjects matching my class level, so I can quickly access relevant NCTB curriculum question banks.

### Success Criteria
* **(a)** Displays active, admin-configured subjects for the user's default class level immediately after login.
* **(b)** Automatically refreshes to show updated subjects when a permitted alternative class level is selected.
* **(c)** Displays each subject as a clickable card or tile that links directly to its Question Bank.

### Failure Messages
* **(a)** No subjects are currently available for the selected class.
* **(b)** Unable to load subjects. Please try again later.
* **(c)** You are not authorized to access this class level.
* **(d)** System error -- unable to retrieve subject information.


### SRS-5.2 Class Level Selection
 **User Story:** As a Student, Teacher, or Moderator, I want to select a class level from an authorized list to view its respective subjects and question banks.

### Success Criteria
* **(a)** Renders a list of available class levels filtered by the user's access permissions.
* **(b)** Highlights the active class and automatically refreshes the homepage upon selection.
* **(c)** Persists the selected class as active until explicitly changed or the user logs out.

### Failure Messages
* **(a)** Selected class is not available.
* **(b)** You do not have permission to access this class.
* **(c)** Unable to switch class. Please try again.
* **(d)** System error -- unable to load class information.



### SRS-5.3 Subject Card Display
 **User Story:** As a Student, Teacher, or Moderator, I want each subject presented as an individual card so that I can easily recognize and select it.

### Success Criteria
* **(a)** Each card displays the subject name in a responsive grid layout.
* **(b)** Cards are sorted strictly by the administrator-defined display order.
* **(c)** Clicking a card opens the corresponding Question Bank target view.

### Failure Messages
* **(a)** Subject information is unavailable.
* **(b)** Unable to open the selected subject.
* **(c)** System error -- unable to load subject.


### SRS-5.4 Question Bank Navigation
 **User Story:** As a Student, Teacher, or Moderator, I want to open a subject's Question Bank seamlessly from the homepage without re-authenticating.

### Success Criteria
* **(a)** Redirects the user to the correct Question Bank without requiring an additional login.
* **(b)** Displays the active subject name on the Question Bank page.
* **(c)** Filters and displays only questions mapped to the selected subject.

### Failure Messages
* **(a)** Question Bank not found.
* **(b)** Unable to load Question Bank.
* **(c)** Access denied.
* **(d)** System error -- unable to retrieve questions.


### SRS-5.5 Curriculum-Based Subject Filtering
 **User Story:** As a Student, Teacher, or Moderator, I want subjects strictly filtered by the selected class level so that I do not see curriculum data from other classes.

### Success Criteria
* **(a)** Fetches and shows subjects mapped to the active class, excluding all other levels.
* **(b)** Uses the admin's NCTB curriculum configuration for exact mappings.
* **(c)** Applies newly updated admin curriculum changes immediately upon session refresh.

### Failure Messages
* **(a)** No curriculum configuration found.
* **(b)** No subjects available for this curriculum.
* **(c)** Unable to retrieve curriculum information.
* **(d)** System error -- please try again later.


### SRS-5.6 Display Subject Availability
 **User Story:** As a Student, Teacher, or Moderator, I want to see if a subject has active learning materials so I know which question banks are ready to use.

### Success Criteria
* **(a)** Renders subjects with populated question banks as active and accessible.
* **(b)** Labels unpopulated subjects as "Coming Soon" and blocks access unless overridden by an admin.
* **(c)** Updates availability status dynamically when new question banks are published.

### Failure Messages
* **(a)** No questions are available for this subject.
* **(b)** Question Bank is under preparation.
* **(c)** Unable to retrieve question availability.
* **(d)** System error -- please try again.

### SRS-5.7 Homepage Loading and Refresh
 **User Story:** As a Student, Teacher, or Moderator, I want the homepage to load fast and synchronize class transitions instantly to avoid navigation delays.

### Success Criteria
* **(a)** Loads the homepage and retrieves subject configurations within standard system timeout limits.
* **(b)** Triggers a smooth layout refresh immediately following a class level change.
* **(c)** Keeps session-state data synchronized between the class level and the subject list.

### Failure Messages
* **(a)** Homepage failed to load.
* **(b)** Unable to retrieve subject information.
* **(c)** Connection lost. Please refresh the page.
* **(d)** System error -- homepage is temporarily unavailable.

## Module 6: Examination Evaluation & Marks Submission

### SRS-6.1 Configure Exam Evaluation Period
 **User Story:** As an Examination Administrator, I want to set the evaluation period for each examination and subject, so that teachers can assess students' answer scripts within the scheduled time set by the institution.

### Success Criteria
* **(a)** Allows the administrator to select an examination (e.g., First Term, Half-Yearly, Annual, SSC/HSC Test) and its corresponding subject.
* **(b)** Captures the specific evaluation start date and end date.
* **(c)** Validates that the end date is strictly later than the start date before saving the configuration.
* **(d)** Restricts script evaluation access for assigned teachers exclusively to this configured active period.

### Failure Messages
* **(a)** The evaluation end date must be later than the start date.
* **(b)** An evaluation period has already been configured for this examination.
* **(c)** Please complete all required information.
* **(d)** Unable to save the evaluation schedule. Please try again.


### SRS-6.2 Restrict Evaluation Outside Scheduled Period
 **User Story:** As a Teacher, I want to evaluate answer scripts only during the scheduled evaluation period, so that the examination process follows the institution's academic calendar.

### Success Criteria
* **(a)** System validates current system time against the configured evaluation period on every access attempt.
* **(b)** Blocks script entry and marks modification if the evaluation period is inactive (not started or expired).
* **(c)** Displays a contextual informational message when access is restricted due to timing constraints.

### Failure Messages
* **(a)** The evaluation period has not started yet.
* **(b)** The evaluation period has ended.
* **(c)** You are not assigned to evaluate this subject.
* **(d)** Unable to verify the evaluation schedule. Please try again.


### SRS-6.3 Submit Student Evaluation
 **User Story:** As a Teacher, I want to submit students' marks after completing the evaluation, so that the examination results are stored accurately and can be included in the final result.

### Success Criteria
* **(a)** Enforces input constraints ensuring entered marks are non-negative and do not exceed the subject's maximum mark ceiling.
* **(b)** Commits completed marks successfully to the secure examination record database.
* **(c)** Dynamically computes and updates the student's total marks, GPA, and letter grade per institutional rules upon submission.
* **(d)** Automatically logs full audit metadata including submission timestamp and evaluator credentials.

### Failure Messages
* **(a)** Marks cannot exceed the full marks.
* **(b)** Marks cannot be negative.
* **(c)** Please enter all required marks before submitting.
* **(d)** Unable to save the evaluation. Please try again.
* **(e)** An error occurred while calculating the student's result.


### SRS-6.4 Access Assigned Answer Scripts
 **User Story:** As a Teacher, I want to access only the subjects and answer scripts assigned to me, so that I can evaluate the correct students' examinations.

### Success Criteria
* **(a)** Filters the evaluation interface to show only examinations, subjects, and student rosters explicitly assigned to the logged-in teacher by the admin.
* **(b)** Blocks access to unauthorized class or subject panels.
* **(c)** Tracks all marks entry and viewing sessions within an immutable examination audit log.

### Failure Messages
* **(a)** You are not authorized to evaluate this subject.
* **(b)** Your session has expired. Please log in again.
* **(c)** Access denied.
* **(d)** Unable to verify your permissions. Please try again.
---


## Module 9: Performance Dashboard & Analytics

### SRS-9.1 High-Level Statistics
 **User Story:** As a Student, I want to view a summarized card deck of my overall test statistics on my dashboard, so that I can instantly grasp my high-level performance metrics.

### Success Criteria
* **(a)** The system computes and displays aggregate metrics: total exams taken, overall average score percentage, total active testing hours, and exam completion rate.
* **(b)** Dynamic calculations automatically exclude unsubmitted or active testing sessions.
* **(c)** The interface updates dynamically following a newly submitted exam evaluation without manual page reloads.

### Failure Messages
* **(a)** Unable to load aggregate statistics data.
* **(b)** Data synchronization delay -- metrics may be temporarily out of date.
* **(c)** System error -- dashboard metric calculation failed.

---

### SRS-9.2 Comparative Graphing
 **User Story:** As a User, I need a self-comparison graph so that I can compare myself with the average and the best, tracking when I was closest or farthest from them.

### Success Criteria
* **(a)** When a user navigates to their dashboard and scrolls to the graph section, the system renders an interactive multi-line chart tracking performance scores across time.
* **(b)** The chart displays three distinct visual lines: one showing the user's individual score across chronological exams, another showing the rolling statistical average score of all platform peers within that class level, and the final line showing the absolute top (best) score recorded.
* **(c)** Hovering over data points displays contextual tooltips revealing the explicit score gaps between the user, the average, and the best mark to easily identify proximity trends.

### Failure Messages
* **(a)** Failed to render longitudinal comparison graph components.
* **(b)** Peer trend synchronization timeout.
* **(c)** Graphing module failed to render -- please check browser compatibility.

---

### SRS-9.3 Exam-Wise Comparison
 **User Story:** As a User, I need a comparison marks section so that I can compare myself with others for that specific exam.

### Success Criteria
* **(a)** When a user accesses their dashboard and clicks on the dedicated "Exam-Wise Comparison" tab, the system renders an active exam selection menu.
* **(b)** Selecting a specific exam instance populates a layout showing exactly three marks: the user's own earned mark, the average mark achieved by all test-takers for that exact exam, and the best mark recorded in the system for that specific exam.
* **(c)** The interface dynamically applies visual indicators if the user's score matches or exceeds the average benchmark.

### Failure Messages
* **(a)** Unable to process exam-wise comparison data metrics.
* **(b)** Selected exam record not found.
* **(c)** Access denied -- you have not attempted this exam session.

---

## Module 10: Daily Random Challenge & Global Metrics

### SRS-10.1 Daily Challenge Engine
 **User Story:** As a Student, I want to access a single, daily updated random exam composed of questions matching my class level, so that I can build a consistent daily testing habit.

### Success Criteria
* **(a)** The system auto-generates a fixed-length exam at 00:00 UTC daily, selecting random question arrays mapped to the active class level.
* **(b)** Limits student profiles to exactly one scored submission entry every calendar day.
* **(c)** Attempts to re-enter a completed challenge route the user directly to the daily challenge results interface.

### Failure Messages
* **(a)** Today's challenge is under construction. Try again shortly.
* **(b)** You have already completed today's Daily Challenge.
* **(c)** System error -- failed to assemble daily questions.

---

### SRS-10.2 Live Participation & Engagement Metrics
 **User Story:** As a Student, I want to view a real-time live ticker showing how many peers are currently taking or have completed today's challenge, so that I feel motivated by global community engagement.

### Success Criteria
* **(a)** Displays a visible counter panel indicating the exact live count of students within the active class tier who have successfully submitted today's test.
* **(b)** Updates counter metrics asynchronously without creating transactional pipeline lag.

### Failure Messages
* **(a)** Live metrics stream temporarily unavailable.
* **(b)** Failed to refresh global metrics ticker.

---

### SRS-10.3 Historical Daily Leaderboard
 **User Story:** As a Student, I want to review my history in the daily random challenges along with a leaderboard of top performers, so that I can monitor my competitive rank over time.

### Success Criteria
* **(a)** Compiles a daily scoreboard ranking users based on a combined score percentage and rapid execution completion speed algorithm.
* **(b)** Respects individual privacy flags by completely anonymizing records if the student toggles visibility to hidden status.

### Failure Messages
* **(a)** Unable to retrieve leaderboard data.
* **(b)** Daily historical records failed to load.

---

## Module 11: Admin Operations & System Control

### SRS-11.1 Dynamic Plan & Features Control
 **User Story:** As an Admin, I want an administrative panel to create, modify, and adjust subscription plan tiers, prices, and entitlement rules, so that commercial structures can adapt dynamically without code rewrites.

### Success Criteria
* **(a)** Provides a secure admin dashboard form allowing operations to inject pricing tiers, plan descriptions, and toggle functional entitlement parameters.
* **(b)** Validates configurations to reject negative prices or empty identifiers.
* **(c)** Applies pricing mutations to transactions instantly upon submission.

### Failure Messages
* **(a)** Price cannot be a negative value.
* **(b)** Dynamic configurations update failed to commit.
* **(c)** System error -- dynamic gating configuration failed to save.

---

### SRS-11.2 Question Ingestion Metadata Matrix
 **User Story:** As a System Administrator, I need an attribute selection system for each question in the question ingestion window so that I can input questions very specifically.

### Success Criteria
* **(a)** The question ingestion wizard provides mandatory structural dropdown selection nodes for Class Name and Exam Structural Type (e.g., MCQ, CQ, Admission Type).
* **(b)** The form provides a dynamic tag-injection entry module allowing administrators to attach highly contextual parameters (e.g., target tracking tokens like "HSC 2026", "JU 2024", "BUET 2025").
* **(c)** System blocks submission blocks and logs entries if core parameters (Class, Structure, Answer Validation Scheme) remain empty during execution.

### Failure Messages
* **(a)** Ingestion rejected -- missing mandatory Class Name or Exam Type assignment.
* **(b)** Tag entry contains characters that violate database validation parameters.
* **(c)** Question missing definitive answer key specification.

---

### SRS-11.3 Multi-Format Structural Schema Configuration Engine
 **User Story:** As a System Administrator, I need an exam format uploading system so that I can input exam formatting for individual classes or exams.

### Success Criteria
* **(a)** Administrator dashboard exposes a dynamic template configuration panel to specify rules for structural question formats (e.g., standard MCQ tracking negative marking parameters, conventional Written/CQ systems requiring grading sheets, or Admission Test patterns involving custom mark weights).
* **(b)** Allows administrators to map customized scoring criteria matrices directly to explicit class levels or external institutional testing targets.
* **(c)** Persists configuration blueprints in system parameters to allow runtime execution blocks to consume them instantly.

### Failure Messages
* **(a)** Invalid structural layout configuration matrix schema details.
* **(b)** Format mapping mismatch -- target configuration conflicts with an active class dependency.

---

### SRS-11.4 System Control & Audit Ledger
 **User Story:** As an Admin, I want to view system logs and possess structural override privileges across user accounts, so that I can maintain operational safety and audit platform behavior.

### Success Criteria
* **(a)** Admin console lists an immutable system log tracking structural mutations: plan changes, question deletions, manual subscription updates, and role modifications.
* **(b)** Allows admins to search, audit, and manually update user subscription flags or trigger a safe termination on any stuck active exam session.
* **(c)** Any global master switch action (e.g., putting the portal into maintenance mode) requires clear re-confirmation before applying.

### Failure Messages
* **(a)** Audit trail query failure -- access restricted.
* **(b)** Manual override rejected -- insufficient admin validation depth.
* **(c)** Action blocked -- cannot override an identical active primary root admin profile.

## 3.2 Non-Functional Requirements

### Performance Requirements
* **NFR-P1 (Response Time Bounds):** Static learning environments, landing zones, and subject tiles must initialize completely within 1.5 seconds. Core data operations (such as test score evaluations, analytical timeline updates, and metadata mutations) must process within 500ms.
* **NFR-P2 (Concurrency Scalability):** The backend infrastructure must auto-scale resources to manage a baseline minimum concurrency threshold of 10,000 active students without session termination or tracking data degradation.
* **NFR-P3 (Data Caching Layers):** Global static objects (such as NCTB curriculum parameters, multi-format exam configurations, and past historical questions) must utilize caching frameworks to reduce direct database structural reads.

---

### Safety Requirements
* **NFR-SA1 (Auto-Preservation Routine):** During active student examination executions, the platform must execute an automated asynchronous save routine every 30 seconds to safeguard user answers against sudden client hardware or network connection crashes.
* **NFR-SA2 (Transactional Fallbacks):** Any disruption during sensitive database operations (such as payment processing or administrative question updates) must prompt an immediate state rollback to ensure zero data corruption occurs.

---

### Security Requirements
* **NFR-SE1 (Credential Protection):** All student, teacher, and administrator passwords must be cryptographically secured utilizing standard Argon2id or bcrypt hashing schemes. All data in transit must require TLS 1.3 encapsulation, and internal storage volumes must employ AES-256 encryption at rest.
* **NFR-SE2 (Token Authorization Checks):** Every API endpoint route must validate session tokens and match role permission claims dynamically on every incoming request block to prevent security bypasses.
* **NFR-SE3 (Rate Throttling Control):** Public-facing entry routes (such as registration and login API nodes) must restrict input activity to a maximum limit of 5 entries per minute per unique client identifier to mitigate automated script attacks.

---

### Software Quality Attributes
* **NFR-Q1 (Application Availability):** The application architecture must target a 99.9% uptime metric over any given calendar month, excluding announced system upgrades scheduled during low-traffic hours.
* **NFR-Q2 (Maintainability Boundaries):** The system configuration must decouple core subscription verification logic from specific payment processing integrations, allowing engineering teams to change payment providers without modifying the underlying entitlement mechanics.
* **NFR-Q3 (Cross-Browser Layout Consistency):** The front-end user interface must be fully responsive, ensuring layout compatibility and feature access parity across current versions of Chromium, Apple Safari, and Mozilla Firefox web browsers.
 