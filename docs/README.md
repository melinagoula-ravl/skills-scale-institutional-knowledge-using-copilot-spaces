# OctoAcme Project Management Processes

Welcome to the OctoAcme project management documentation. This folder contains comprehensive guides for running projects at OctoAcme, covering everything from initial concept through delivery, release, and continuous improvement.

## Quick Overview

OctoAcme follows a structured, lifecycle-based approach to project management that emphasizes **customer value**, **iterative delivery**, and **clear ownership**. Our process spans five key phases:

1. **Initiation** — Defining the business need and stakeholder alignment
2. **Planning** — Breaking work into shippable increments with acceptance criteria
3. **Execution** — Day-to-day delivery with regular standups and risk monitoring
4. **Release** — Standardized deployment with pre-release validation
5. **Close & Retrospective** — Capturing learnings and driving continuous improvement

At its core, we prioritize psychological safety, data-informed decisions, and transparent communication across all stakeholders. Each project maintains a **Project One-pager** that captures the problem statement, success metrics, stakeholders, and timeline—serving as a living reference document throughout the project lifecycle.

## Core Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Manager (PdM)
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## Key Roles & Responsibilities

Our organizational structure defines three core roles with distinct responsibilities:

- **Project Managers (PMs)** coordinate delivery activities, manage schedules, risks, and stakeholder communications
- **Product Managers (PdMs)** define what should be built by establishing success metrics, prioritizing the backlog, and measuring outcomes
- **Developers** implement features while writing tests, participating in reviews, and identifying technical risks
- **QA/Testing teams** validate quality and acceptance criteria
- **Stakeholders** provide inputs and approvals

Weekly syncs between PM and PdM, twice-weekly standups for delivery teams, and monthly stakeholder updates create multiple touchpoints for alignment. This clear delineation of ownership ensures accountability and reduces coordination overhead.

## Communication Strategy

Effective communication is critical to project success:

- **Weekly sync** between PM + PdM
- **Twice-weekly standups** for delivery team (or as agreed)
- **Monthly stakeholder updates** with key signals and progress
- **Weekly status reports** capturing progress, next steps, risks, blockers, and decisions needed
- **Ad-hoc escalations** as needed following a three-level escalation path

For detailed communication templates and risk management, see [octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md).

## Quality Assurance Practices

Quality assurance and risk management are embedded throughout execution and tracking:

- **Unit tests** for new logic
- **Integration tests** where applicable
- **End-to-end smoke tests** for critical flows before release
- **Security scanning** in CI
- **Manual QA** for feature acceptance when needed
- **Small PRs** (≤400 lines when possible) with automated CI testing and linting
- **Code review** requiring at least one approval before merging
- **Risk register** updated weekly with risks assessed for impact and likelihood

For detailed execution guidance, see [octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md).

## Continuous Improvement

Risk management follows a structured lifecycle: risks are **identified** during planning and ongoing execution, **assessed** for impact and likelihood, **mitigated** through documented action plans, and **reviewed weekly**. Escalation follows a three-level path:

1. **Team-level triage** in daily standup
2. **PM escalation** to Product Lead and dependent teams
3. **Sponsor-level escalation** for business-impacting issues

After each sprint, release, or significant milestone, teams conduct a **45–75 minute retrospective** to identify what went well, what could improve, and to assign 2–3 prioritized action items with clear owners and due dates. This commitment to measuring impact and making iterative improvements—coupled with psychological safety and customer-first principles—positions OctoAcme to deliver reliable products while continuously refining its own delivery processes.

For more details, see [octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md).

## Documentation Structure

| Document | Purpose |
|----------|---------|
| [octoacme-project-management-overview.md](./octoacme-project-management-overview.md) | High-level introduction to OctoAcme's approach, roles, and key artifacts |
| [octoacme-project-initiation.md](./octoacme-project-initiation.md) | Steps to validate and authorize work, align stakeholders, and create a lightweight plan |
| [octoacme-project-planning.md](./octoacme-project-planning.md) | Turn an approved initiative into an actionable plan and backlog |
| [octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md) | Day-to-day execution, team rhythm, workflows, and quality practices |
| [octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md) | Risk identification, management, escalation, and stakeholder communication |
| [octoacme-release-and-deployment.md](./octoacme-release-and-deployment.md) | Standardized release process, deployment checklist, and rollback procedures |
| [octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md) | Retrospective structure and continuous improvement practices |
| [octoacme-roles-and-personas.md](./octoacme-roles-and-personas.md) | Detailed persona definitions for Developers, Product Managers, and Project Managers |

## Getting Started

**New to OctoAcme projects?**

1. Start with [octoacme-project-management-overview.md](./octoacme-project-management-overview.md) for a concise introduction
2. Depending on your role, review the relevant persona definition in [octoacme-roles-and-personas.md](./octoacme-roles-and-personas.md)
3. For your current project phase, jump to the corresponding process document (Initiation, Planning, Execution, Release, or Retrospective)

**Questions or feedback?**

Use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template to suggest updates or clarifications.

---

*Last updated: 2026-04-24*
