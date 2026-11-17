# Study Planner — Living Report
* **Course:** Software Development Methodologies (L1, Group 3)
* **Team Members & Roles:**
  * Arda — Scrum Master / Product Owner (repo & CI admin)
  * Ali — Backend Developer
  * Bayastan — Frontend Developer
  * Bohdan — UI Designer + HTML/CSS implementation

---

## 1. Product Goal, Target Users & Scope
* **Product Goal:** A web application where university students enter their exam dates and the system generates an automatic day-by-day study plan with countdown and warnings.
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
* **UI/UX Design:** UI design + HTML/CSS implementation, committed to the repo (Managed by Bohdan).
* **Method:** Scrum with XP practices (Scrum roles/events + small increments, pair work, CI on every push).* **Frontend:** Responsive web interface implementation (Managed by Baiastan).
* **Backend:** Java Spring Boot, Spring Data JPA, Maven (Managed by Ali).
* **Project Management & CI/CD:** GitHub Projects board, Git workflows, and GitHub Actions (Managed by Arda).

---

## 4. Team Agreement & Definition of Done (DoD)
* **Team Agreement:** Defined responsibilities across UI design, frontend development, backend engineering, and project management, ensuring clear communication channels and regular progress syncing.
* **Definition of Done (DoD):** Code is written, reviewed by team peers, successfully tested locally, and integrated into the main repository branch.

---

## 5. Sprint 0 Review & Retrospective
* **Sprint 0 Review:** Established foundational project setup, assigned specialized team roles, and crystallized the application's core objective (automated study plans with countdowns and warnings).
* **Retrospective Action:** Optimize task allocation workflows between UI design and frontend coding for upcoming sprint cycles.
---

## 6. XP Practice Log (Sprint 1)
* **Test-first (red-green-refactor):** PlanService — issue #10, PR #21, written as three separate commits: failing test -> minimal code -> refactor. It caught the empty-plan case before the code existed.
* **Pair programming:** plan UI (Bayastan + Bohdan) — PR #22 + fix #23; countdown badge (Arda, reviewed by Ali/Bayastan) — PR #17 + #18.
* **Continuous integration:** GitHub Actions build + test on every push and PR; green on main throughout.
* **Collective ownership / cross-review:** backend PRs reviewed by frontend members and vice versa.
* **What we learned:** writing the failing test first changed the design of `PlanService` (empty case handled explicitly) and reviews caught two integration breaks before merge (missing plan markup, missing endpoint).

---

## 7. Domain Glossary (Sprint 2)
| Term | Definition | Counter-example |
|---|---|---|
| Exam | A student's scheduled test; entity (id survives edits) | A course grade is not an Exam |
| Study Block | One day's preparation unit for an exam; value object (date + subject + task + status) | The whole plan is not a block |
| Study Plan | Ordered set of study blocks from today to the last exam | A calendar of exams is not a plan |
| Final Revision | Label on the last generated block before the exam day (team decision 2026-11-14: the exam day itself is not a study block) | "Study — Math" on a normal day |
| Done | A block the student completed; persists across reloads | A hidden block is not done |
| Postpone | Move an unfinished block to a later date; never past its exam date | Deleting is not postponing |
| Nearest Exam | The exam with the smallest future date; drives priority and countdown | The hardest subject |
| Countdown | Whole days from today to the nearest exam; never negative | Time remaining in hours |
| Warning | Countdown state when 2 days or fewer remain (text + icon) | Any reminder |
| Invariant | A rule that must always hold: a block is never postponed past its exam date | A style preference |

**Entity vs value object:** Exam = entity (identity, editable); StudyBlock = value object (defined by its values).
**Boundaries:** one deployable application with a module boundary between exam management and study planning; no separate services — see the architecture decision record (Lab 08/09).
