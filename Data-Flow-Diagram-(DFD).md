## Authors 
MD. Mehedi Hasan

<img width="500" height="512" alt="level_0_dfd_BW" src="https://github.com/user-attachments/assets/c2a27674-2546-4622-a80e-dc7c81ffc202" />

### Figure: Level 0 Data Flow Diagram Using Software Tool


<img width="500" height="917" alt="Level-01-DFD_from_visual" src="https://github.com/user-attachments/assets/0ceebf40-a40e-4b2a-836f-8becaffd8ea0" />


### Figure: Level 1 Data Flow Diagram Using Software Tool (visual Paradigm)  


<img src="https://github.com/user-attachments/assets/3febc560-8cb4-4f6f-a633-264398f99ca1" alt="dfd_image_output" width="500"/>

### Figure: Level 1 Hand-drawn Data Flow Diagram


## Description 
The Level-1 DFD demonstrates the complete workflow of the Smart Question Bank platform. It shows how students interact with the system to register, study, take exams, view performance analytics, and receive AI-powered doubt assistance. The administrator manages content, configurations, subscriptions, and AI settings, while dedicated data stores maintain user information, educational content, exam records, analytics, AI quotas, system configurations, and daily exam metrics. This structured data flow ensures secure information management, efficient learning delivery, accurate performance evaluation, and intelligent educational support.

## Key Components

### 1. External Entities

- **Student/User:** Interacts with the system to register, subscribe to plans, access learning content, take exams, view performance dashboards, and ask AI-based doubts.
- **Admin:** Manages system configurations, learning content, AI plans, subscription settings, and monitors overall system performance.
- **AI Assistance System:** Provides AI-powered doubt resolution, processes user queries, and manages AI plan quotas and usage.

### 2. Processes

- **0. Manage User & Subscription:** This process handles user registration, authentication, onboarding, and subscription management. User details and subscription status are stored and updated within the system.
- **1. Deliver Learning Content:** Delivers subjects, chapters, study materials, and questions to users based on their subscriptions and selected courses.
- **2. Administer Exams & Evaluate:** Conducts online exams, evaluates user responses, calculates scores, and stores exam history and evaluation results.
- **3. Process Dashboard & Analytics:** Generates dashboards, performance reports, graphs, statistics, and comparisons based on users' exam and learning activities.
- **4. Provide AI Doubt Assistance:** Allows users to submit questions to the AI system, receives AI-generated responses, and manages AI query limits according to the user's subscription plan.
- **5. Configure System & Plans:** Enables the Admin to configure system settings, subscription plans, AI quotas, and other platform configurations.
- **6. Conduct Daily Random Exam:** Generates daily random examinations for users, records participation, and stores daily exam metrics for analysis.

### 3. Data Source

- **User & Subscription Data (D1):** Stores user profiles, authentication details, onboarding information, subscription plans, and subscription status.
- **Content Database (D2):** Stores subjects, chapters, study materials, question banks, and other educational content used by the platform.
- **Exam Records & History (D3):** Contains exam attempts, user responses, evaluation results, scores, and historical exam records.
- **Dashboard & Analytics Data (D4):** Stores performance reports, analytics, graphs, statistics, rankings, and dashboard-related information.
- **AI Plan & Quota Rules (D5):** Stores AI subscription plans, usage limits, query quotas, and AI service rules.
- **System Configurations (D6):** Stores administrator-defined system settings, platform configurations, and application parameters.
- **Daily Exam Metrics (D7):** Stores daily random exam data, participation statistics, completion records, and performance metrics.

## Interactions and Data Flows

- **Data Exchange:** Data flows between the Student/User, Admin, AI Assistance System, system processes, and data stores to support learning, examinations, analytics, and system management.

- **Flow of Information:**
  - **From Student/User to System:** Sends login details, subscription choices, content requests, exam responses, and doubt queries.
  - **From System to Student/User:** Provides learning content, exam results, dashboards, and AI-generated solutions.
  - **From Admin to System:** Updates system settings, plans, AI quotas, and exam configurations.
  - **From System to Admin:** Generates reports, analytics, and daily exam metrics.
  - **Between AI Assistance System and System:** Exchanges user data, content, exam history, and AI responses.
  - **Content & Exam Management:** The system retrieves learning content, evaluates exams, stores results, and updates student records.
  - **Analytics & AI Support:** Performance data is used to generate dashboards, while AI assists students by answering queries based on plan and quota rules.
  - **System Administration:** Admin manages configurations, subscription plans, and daily exam settings to ensure smooth platform operation.