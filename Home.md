SPRINT 0 EVIDENCE — TEAM SUBMISSION

Team Members & Roles:
- Arda — Project Manager[cite: 1]
- Ali — Backend Developer[cite: 1]
- Baiastan — Frontend Developer[cite: 1]
- Bohdan — UI Designer[cite: 1]

Artifact Links & Access:
- GitHub Repository: https://github.com/your-org/study-planner-repo (Public; see access notes below)
- Issue Board (GitHub Projects): https://github.com/orgs/your-org/projects/1
- Living Report (Project Wiki / Docs): https://github.com/your-org/study-planner-repo/wiki/Living-Report

---

1. Product Goal, Target Users & Scope
- Product Goal: A web application where university students enter their exam dates and the system generates an automatic day-by-day study plan with countdown and warnings[cite: 1].
- Target Users: University and higher-education students managing multiple academic modules, exams, and tight revision deadlines.
- Scope: Core modules include exam date inputs, automated schedule generation algorithms, countdown timers, and visual warnings. Out of scope for initial sprints: native mobile apps and real-time chat integration.
Artifact Reference: [Product Scope & Vision Doc](https://github.com/your-org/study-planner-repo/blob/main/docs/vision.md)

2. Prioritized Backlog, Acceptance Criteria & Quality Scenarios
- Backlog: Maintained on the GitHub Issue Board, prioritized via MoSCoW methodology (Must Have: Exam CRUD, Study Plan Generation Algorithm, Countdown/Warnings Dashboard; Should Have: User Profiles).
- Acceptance Criteria: Defined for all active user stories (e.g., verifying that entering an exam date correctly triggers day-by-day plan rendering).
- Measurable Quality Scenarios:
  1. Performance: The automated study plan generation algorithm must compute and return the schedule in under 300 ms after saving an exam date.
  2. Reliability: The automated backend test suite must achieve 100% test pass rates across all exam data validation and error handling routes.
Artifact Reference: [Product Backlog & Quality Criteria](https://github.com/your-org/study-planner-repo/blob/main/docs/backlog.md)

3. Method Choice & Rationale
- Methodology: Agile / Scrum adapted with lightweight Kanban boards overseen by the Project Manager.
- Rationale: Fits our four-person team by allowing structured task delegation across UI design, frontend development, backend engineering, and sprint management.
Artifact Reference: [Methodology Rationale](https://github.com/your-org/study-planner-repo/blob/main/docs/methodology.md)

4. Team Agreement & Definition of Done (DoD)
- Team Agreement: Clear division of labor (Arda manages backlog/coordination; Bohdan handles UI wireframes; Baiastan develops frontend views; Ali builds Spring Boot backend services).
- Definition of Done (DoD): Code is written, reviewed, builds successfully locally, passes all automated tests, and is integrated into the main branch without regression.
Artifact Reference: [Team Agreement & DoD](https://github.com/your-org/study-planner-repo/blob/main/docs/team-agreement.md)

5. Glossary, Risk List & Architecture Sketch
- Glossary: Domain terminology defined (e.g., DTO, JPA Entity, Study Plan Algorithm, Countdown Timer).
- Risk List: Key risks include UI-to-API integration lag and complex date calculation edge cases; mitigated by early prototyping and close collaboration between UI, frontend, and backend roles.
- Architecture Sketch: Client-side web interface communicating via REST APIs with a Java Spring Boot backend and relational database storage.
Artifact Reference: [Architecture & Risks Sketch](https://github.com/your-org/study-planner-repo/blob/main/docs/architecture.md)

6. Clean Setup Instructions, First Reviewed Pull Request & Test/CI Result
- Clean Setup Instructions: Provided in the repository README (Clone repo -> Configure application.properties -> Run build commands -> Start application).
- First Reviewed PR: Integration of initial project skeleton and core configuration layout.
- Test/CI Result: Build successful; initial test suites passing locally and via GitHub Actions.
Artifact Reference: [Setup Guide & CI Logs](https://github.com/your-org/study-planner-repo/blob/main/README.md)

7. Sprint 0 Review & Retrospective Action
- Review: Successfully aligned team roles, structured repository architecture, and solidified the core product vision (automatic study planning with countdowns and warnings)[cite: 1].
- Retrospective Action: Refine task tracking granularity on the GitHub board to ensure seamless handoffs between UI design, frontend implementation, and backend logic.
Artifact Reference: [Retrospective Log](https://github.com/your-org/study-planner-repo/blob/main/docs/retrospective.md)

---
Repository Access Note:
The GitHub repository is currently set to public. If institutional review requires instructor permissions or if private repository access is mandated, the repository has been shared with the course instructor's official GitHub handle. No credentials or passwords are submitted in this text.