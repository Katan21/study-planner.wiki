# Study Planner — Living Report
* **Course:** Software Development Methodologies (L1, Group 3)[cite: 1]
* **Team Members & Roles:**
  * Arda — Project Manager[cite: 1]
  * Ali — Backend Developer[cite: 1]
  * Baiastan — Frontend Developer[cite: 1]
  * Bohdan — UI Designer[cite: 1]

---

## 1. Product Goal, Target Users & Scope
* **Product Goal:** A web application where university students enter their exam dates and the system generates an automatic day-by-day study plan with countdown and warnings[cite: 1].
* **Target Users:** University students managing multiple academic modules, exams, and tight revision deadlines.
* **Scope:** 
  * *In-Scope:* Exam schedule inputs, core algorithm for day-by-day study plan generation, countdown timers, warning indicators, and backend REST API integration.
  * *Out-of-Scope (Initial Releases):* Native mobile applications, real-time peer chat, and external calendar platform sync.

---

## 2. Product Backlog & Quality Scenarios
* **Core Backlog Items (MoSCoW Prioritized):**
  * *Must Have:* Exam CRUD operations (Create, Read, Update, Delete exam dates).
  * *Must Have:* Automated study-plan generation engine based on remaining days and workload.
  * *Must Have:* Dashboard UI with active countdown timers and deadline warnings.
  * *Should Have:* User profile management and authentication.
* **Measurable Quality Scenarios:**
  * *Performance:* The study plan generation algorithm must compute and return the schedule in under 300 ms.
  * *Reliability:* Backend REST endpoints must achieve 100% test pass rates across validation and error handling test suites.

---

## 3. Architecture & Technology Stack
* **UI/UX Design:** Wireframes and interface prototypes (Managed by Bohdan).
* **Frontend:** Responsive web interface implementation (Managed by Baiastan).
* **Backend:** Java Spring Boot, Spring Data JPA, Maven (Managed by Ali).
* **Project Management & CI/CD:** GitHub Projects board, Git workflows, and GitHub Actions (Managed by Arda).

---

## 4. Team Agreement & Definition of Done (DoD)
* **Team Agreement:** Defined responsibilities across UI design, frontend development, backend engineering, and project management, ensuring clear communication channels and regular progress syncing.
* **Definition of Done (DoD):** Code is written, reviewed by team peers, successfully tested locally, and integrated into the main repository branch.

---

## 5. Sprint 0 Review & Retrospective
* **Sprint 0 Review:** Established foundational project setup, assigned specialized team roles, and crystallized the application's core objective (automated study plans with countdowns and warnings)[cite: 1].
* **Retrospective Action:** Optimize task allocation workflows between UI design and frontend coding for upcoming sprint cycles.