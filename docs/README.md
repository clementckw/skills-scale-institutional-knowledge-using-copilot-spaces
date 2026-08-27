# OctoAcme Project Management

This README centralizes OctoAcme's project management process documents and provides a concise overview of how we initiate, plan, execute, release, and improve projects. It is intended as a single entry point to improve discoverability, accelerate onboarding, and reduce duplicated questions about team processes.

OctoAcme's processes are organized around clear stages: Initiation (capture the problem, stakeholders, and a Project One-pager), Planning (prioritized backlog, estimates, Definition of Done, and a release plan), Execution & Tracking (team rhythm, PR workflow, CI/testing, and project board tracking), Release & Deployment (pre-release checks, rollback plans, and release notes), and Retrospective & Continuous Improvement (run retros, track action items, and measure improvements). A Risk Register and communication templates support cross-team coordination and escalation.

Day-to-day delivery relies on a steady team rhythm—daily standups, weekly delivery syncs, and regular demos—paired with a disciplined pull request workflow that encourages small PRs, automated CI (tests, linting, security scans) before review, and documented acceptance criteria. Roles are clearly defined so ownership is explicit: Product Managers drive outcomes, Project Managers coordinate delivery and communication, Developers implement and test code, and QA validates acceptance criteria.

Quality gates are enforced throughout the lifecycle: unit and integration tests, end-to-end smoke tests for critical paths, CI-based security scanning, and manual QA when needed. Releases follow a checklist-driven process (staging smoke tests, automated pipelines where possible, post-deploy verifications) and include a rollback/incident playbook. Retrospectives capture learnings and convert them into tracked action items to close the continuous-improvement loop.

## Documents (links)
- Project Management Overview — docs/octoacme-project-management-overview.md
- Project Initiation Guide — docs/octoacme-project-initiation.md
- Project Planning — docs/octoacme-project-planning.md
- Execution & Tracking — docs/octoacme-execution-and-tracking.md
- Risks & Communication — docs/octoacme-risks-and-communication.md
- Release & Deployment — docs/octoacme-release-and-deployment.md
- Retrospective & Continuous Improvement — docs/octoacme-retrospective-and-continuous-improvement.md
- Roles & Personas — docs/octoacme-roles-and-personas.md

## How to use
- Link this README from the project root or repository README to make the process docs easy to find.
- When proposing changes to any process doc, use the "Add Content to Project Management Process Docs" issue template located at .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml to submit updates.
