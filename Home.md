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

---

## 8. Bounded Contexts & Integration Decision (Sprint 2, Lab 08)
**Candidate contexts (conceptual modules, one deployable):**
```
[Exam Management]                     [Study Planning]
 Exam (entity): subject,              StudyBlock (value object): date,
 date, time                           subject, task, status, postponedTo,
 ExamService, ExamRepository          examDate, examTime
        |                                   ^
        |  reads exams (sync call)          |
        +--------> PlanService <------------+  BlockService (invariant:
                  (generates/upserts         never postpone past examDate)
                   blocks)                   StudyBlockRepository
```
**Ownership & translation:** Exam Management owns Exam; Study Planning owns
StudyBlock. PlanService reads exams through ExamService and translates Exam
into local StudyBlock terms (subject/date/time -> task text + examTime) —
the DTO is the only thing crossing the boundary.

**Integration decision (with alternative and consequence):**
- **Chosen:** in-process synchronous call PlanService -> ExamService, shared
  H2 database, Spring modules (not services).
- **Alternative rejected:** separate microservice / message queue per context.
- **Reason:** 4-person student team, one semester, no independent deployment
  or scaling need; a queue would add retries/duplicates/ordering work with no
  benefit (Lecture 08: sync is safer for a small project).
- **Consequence:** simpler transactions and tests now; extracting a real
  service later needs a contract around StudyBlockDto.
- **Failure handling:** validation errors surface as 400 with a message
  (GlobalExceptionHandler); no silent failures; the postponement invariant is
  enforced in BlockService and protected by tests.

---

## 9. XP Practice Log (Sprint 2)
- **Test-first:** invariant "a block is never postponed past its exam date" —
  BlockServiceTest written first as the red commit (c134d6d, Arda), minimal
  code green (7489d05, Ali), refactor (7460d43, Arda), follow-up upsert + id
  (00a4964, Ali). PR #29.
- **Pair programming:** Arda + Ali on #25 via same-branch commits.
- **CI:** green on every push; one process note logged honestly: the
  follow-up commit was merged the same day without a second review round.
- **Review queue observation (dated):** #29 sat blocked on the code owner
  ~48h (see escalation comments) — improvement action from Sprint 1 was
  partly met (team reviews fast, author-side delay); to be discussed at
  Sprint 2 retrospective.
- **Learned:** writing the failing test first exposed that plan rows had no
  identity (no id) — the DTO/persistence follow-up came from that test.

---

## 10. Sprint 2 Summary (closed 2026-11-25)
**Goal:** "A student can correct their exams and manage their study blocks." — met.
| Item | Owner | Evidence |
|---|---|---|
| #25 StudyBlock persistence + invariant | Ali (+Arda pair) | PR #29 (red->green->refactor + follow-up), CI green |
| #26 done checkbox + postpone UI | Bayastan | PR #30 |
| #27 exam Edit button (uses PUT) | Bayastan | PR #32 |
| #28 time in plan + focus + postponed label | Bohdan | PR #31 |
| Quality scenario guard | Arda | PR #33 (50 exams < 300 ms, worst of 5) |

**Feedback loop closed:** the two top items came from the Sprint 1 peer
usability walkthrough (issue #9, 2026-11-14): missing Edit button and exam
time not shown in the plan — both delivered and demoable now.
**Definition of Done:** every item merged via reviewed PR with green CI; two
process notes logged honestly on #29 and #31 (one same-day merge without a
second review round; one merge with a single approval).
**Sprint 1 improvement check:** team-side reviews stayed <24h; one 48h
author-side delay (blocker comments on #29) — to be discussed at the
Sprint 2 retrospective (Lab 10).
