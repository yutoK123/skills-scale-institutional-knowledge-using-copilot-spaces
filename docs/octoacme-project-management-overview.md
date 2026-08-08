# OctoAcme Project Management Overview

## Purpose
Provide a concise, shareable introduction to how OctoAcme runs projects so new teammates can quickly understand our approach, roles, and key artifacts.

## Scope
Applies to all cross-functional projects that deliver product features, services, or integrations.

## Principles
- Customer-first: prioritize customer value and usability.
- Iterative delivery: deliver small, testable increments.
- Clear ownership: each project has a named Project Manager (PM) and Product Lead.
- Data-informed decisions: measure impact and iterate based on evidence.
- Psychological safety: encourage feedback and learning.

## Core Roles
- Project Manager (PM): coordinates delivery, schedules, risk, communications.
- Product Manager (PdM): defines outcomes, prioritizes backlog, and measures success.
- Developers: implement features, collaborate on design and testability.
- QA/Testing: validate quality and acceptance criteria.
- Stakeholders: provide inputs and approvals.

## Key Artifacts
- Project Charter / One-pager
- Roadmap and Release Plan
- Sprint/Iteration Backlog
- Acceptance Criteria & Definition of Done
- Risk Register
- Retrospective notes and action items

## Lifecycle (high-level)

Each phase has explicit entry and exit criteria to reduce ambiguity at handoff points.

### 1. Initiation
**Entry criteria:** A business need or opportunity has been identified and a sponsor has committed to investing time in evaluation.  
**Activities:** Define the problem statement, desired outcomes, stakeholders, initial risks, and a go/no-go decision.  
**Exit criteria:** Project Charter approved by sponsor; scope boundaries agreed; PM and PdM assigned.

### 2. Planning
**Entry criteria:** Project Charter approved; PM and PdM assigned.  
**Activities:** Build and prioritize the backlog, define Definition of Done, estimate effort, map dependencies, and create release milestones.  
**Exit criteria:** Sprint-ready backlog exists; release milestones confirmed; risks logged in the risk register; team capacity confirmed.

### 3. Execution & Tracking
**Entry criteria:** Planning complete; sprint-ready backlog exists; team is assembled.  
**Activities:** Deliver in small increments, maintain board hygiene, run team cadence meetings, and monitor progress/quality signals.  
**Exit criteria:** All acceptance criteria for the release scope are met; quality gates pass; no open P0/P1 defects.

### 4. Release & Deployment
**Entry criteria:** Execution exit criteria met; release readiness review completed and signed off.  
**Activities:** Validate readiness, run staged deployment and smoke checks, announce the release, and execute rollback/incident playbooks when needed.  
**Exit criteria:** Release deployed successfully; smoke tests pass; release announcement sent; monitoring active.

### 5. Close & Retrospective
**Entry criteria:** Release deployed; post-release monitoring period complete.  
**Activities:** Review what worked, identify improvements, and track action items with owners and due dates.  
**Exit criteria:** Retrospective notes published; action items entered in the backlog with owners and due dates; decision log updated.

## Communication Cadence
- Weekly sync between PM + PdM
- Twice-weekly standups for delivery team (or as agreed)
- Monthly stakeholder updates
- Ad-hoc escalations as needed

See [Meeting Cadence & Agenda Templates](./octoacme-meeting-cadence.md) for full ceremony details, time boxes, and reusable agendas.

## RACI Summary

| Activity | PM | PdM | Dev | QA | Stakeholder |
|----------|----|-----|-----|----|-------------|
| Project Charter sign-off | A | R | I | I | C |
| Backlog prioritization | C | R/A | C | C | I |
| Sprint commitment | R/A | C | R | C | I |
| Risk register maintenance | R/A | C | C | C | I |
| Release sign-off | A | R | R | R | I |
| Retrospective action items | R/A | C | R | R | I |

*R = Responsible, A = Accountable, C = Consulted, I = Informed*

## How to use these docs
- Keep the Project Charter updated in the project repo.
- Add process-specific docs into `.copilot/` if you want Copilot Spaces to use them as context.
