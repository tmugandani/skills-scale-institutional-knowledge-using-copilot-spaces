# OctoAcme Project Management Docs

This README indexes the OctoAcme project management process documents and provides a brief overview of the practices the team uses to plan, deliver, and continuously improve work.

OctoAcme follows an iterative, data-informed approach with clear ownership and lightweight artifacts. Work begins with a short Project One-pager to define the problem, objectives, and success metrics, then moves into planning where backlog items are broken into shippable increments with acceptance criteria and a documented Definition of Done. Execution uses a project board workflow (Backlog → Ready → In Progress → In Review → QA → Done) and emphasizes small, testable pull requests that run through CI and security scans before merging.

Roles are explicit—Product Managers (PdM) own outcomes and prioritization, Project Managers (PM) coordinate delivery and communications, Developers implement and test code, and QA validates acceptance and run manual checks where needed. Communication cadence includes daily standups for team-level blockers, weekly delivery syncs and PM+PdM alignment, sprint demos, and stakeholder updates. Risks and dependencies are tracked in a simple risk register and escalated along a defined path (team → PM → Product Lead → Sponsor) as needed.

Quality assurance is integrated throughout: unit and integration tests accompany new logic, end-to-end smoke tests verify critical flows, CI includes linting and security scanning, and manual QA is performed when required. Retrospectives after sprints, releases, or incidents produce prioritized action items that are added back into the backlog to drive continuous improvement.

## Docs index
- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Roles & Personas](octoacme-roles-and-personas.md)

## How to use
- Read the Overview to get a high-level understanding.
- Use the Initiation and Planning guides when starting a new project.
- Follow the Execution & Tracking doc for day-to-day cadence and checklists.
- Follow the Release & Deployment guide for production releases.
- Propose changes or add new process content via the repository issue template: ".github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml".

## Contributing
Please use the "Add Content to Project Management Process Docs" issue template to propose additions or edits so suggested changes include context, rationale, and acceptance criteria.
