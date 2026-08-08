# OctoAcme — Meeting Cadence & Agenda Templates

## Purpose
Define the recurring ceremonies for OctoAcme projects, including cadence, participants, expected outcomes, and reusable agenda templates. Consistent ceremonies reduce coordination overhead and ensure the right information reaches the right people at the right time.

---

## Ceremony Overview

| Ceremony | Cadence | Duration | Owner | Required Participants |
|----------|---------|----------|-------|-----------------------|
| Daily Standup | Daily (Mon–Fri) | 15 min | PM | Delivery team |
| Sprint Planning | Start of each sprint | 1 h | PM + PdM | Delivery team |
| Delivery Sync | Twice weekly | 30 min | PM | PM, PdM, Tech Lead |
| Stakeholder Update | Monthly | 30 min | PM | PM, PdM, Stakeholders |
| Risk Review | Weekly | 20 min | PM | PM, Tech Lead, QA Lead |
| Retrospective | End of each sprint | 1 h | PM (facilitated) | Full delivery team |
| Release Readiness Review | Before each release | 45 min | PM + Tech Lead | PM, PdM, Dev, QA, Ops |

---

## Agenda Templates

### Daily Standup (15 min)

**Facilitator:** PM or rotating team member  
**Format:** Round-robin or walking the board

1. What did I complete since the last standup? *(~1 min per person)*
2. What will I complete before the next standup?
3. Are there any blockers or help needed?
4. *(Parking lot)*: Items needing follow-up are noted and addressed after the standup.

**Done when:** Everyone has spoken; blockers are assigned an owner.

---

### Sprint Planning (1 h)

**Facilitator:** PM  
**Inputs:** Prioritized backlog, capacity, Definition of Done

| Time | Topic |
|------|-------|
| 0–10 min | Review sprint goal and priorities (PdM) |
| 10–40 min | Walk top backlog items; confirm acceptance criteria; team estimates |
| 40–55 min | Commit to sprint scope; identify dependencies |
| 55–60 min | Confirm sprint goal statement |

**Done when:** Sprint backlog is committed, goal is stated, owners are assigned.

---

### Delivery Sync (30 min, twice weekly)

**Facilitator:** PM  
**Inputs:** Sprint board, blockers list, risk register

| Time | Topic |
|------|-------|
| 0–5 min | Progress vs. sprint goal (board walkthrough) |
| 5–15 min | Blockers and risks — status and owners |
| 15–25 min | Upcoming dependencies or cross-team needs |
| 25–30 min | Action items and owners |

**Done when:** Blockers are owned; action items are recorded.

---

### Monthly Stakeholder Update (30 min)

**Facilitator:** PM  
**Inputs:** Status report, metrics, risks, upcoming milestones

| Time | Topic |
|------|-------|
| 0–5 min | Summary: what shipped, key metrics |
| 5–15 min | Current status vs. plan (scope, schedule, budget if applicable) |
| 15–22 min | Risks and issues — top 3 with mitigation status |
| 22–28 min | Upcoming milestones / decisions needed from stakeholders |
| 28–30 min | Q&A |

**Done when:** Stakeholders have acknowledged status; decisions or approvals requested are documented.

---

### Weekly Risk Review (20 min)

**Facilitator:** PM  
**Inputs:** Risk register

| Time | Topic |
|------|-------|
| 0–5 min | New risks identified since last review |
| 5–15 min | Status of open risks — probability, impact, mitigation progress |
| 15–18 min | Risks to escalate |
| 18–20 min | Update risk register |

**Done when:** Risk register is updated; escalations are initiated if needed.

---

### Sprint Retrospective (1 h)

See [OctoAcme — Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) for the full facilitation guide.

**Quick template:**

| Time | Activity |
|------|----------|
| 0–5 min | Set the stage — recap sprint goal and outcome |
| 5–20 min | Gather data — What went well? What was hard? |
| 20–35 min | Generate insights — root causes, patterns |
| 35–50 min | Decide actions — ≤3 owned, time-bound improvements |
| 50–60 min | Close — capture action items; appreciate the team |

---

### Release Readiness Review (45 min)

See [OctoAcme — Release & Deployment Guide](./octoacme-release-and-deployment.md) for the full checklist.

**Quick agenda:**

| Time | Topic |
|------|-------|
| 0–10 min | Confirm release scope and version |
| 10–20 min | Review pre-release checklist status |
| 20–30 min | Confirm rollback plan and on-call coverage |
| 30–40 min | Sign-off from QA, Dev, Ops, and PdM |
| 40–45 min | Set release window and communication plan |

---

## Meeting Hygiene Checklist

Before every ceremony:
- [ ] Agenda shared at least 24 h in advance.
- [ ] Required inputs (board, register, metrics) are prepared.
- [ ] Meeting has a named facilitator.

During every ceremony:
- [ ] Start and end on time.
- [ ] Decisions and action items recorded in real time (shared doc or ticket).
- [ ] Parking-lot items captured for follow-up.

After every ceremony:
- [ ] Meeting notes (decisions + actions) distributed within 24 h.
- [ ] Action items added to the project board with owners and due dates.
- [ ] Decision log updated if a significant decision was made (see [Decision Log](./octoacme-decision-log.md)).

---

## Related Documents
- [OctoAcme Project Management Overview](./octoacme-project-management-overview.md)
- [OctoAcme — Execution & Tracking](./octoacme-execution-and-tracking.md)
- [OctoAcme — Risk Management & Communication](./octoacme-risks-and-communication.md)
- [OctoAcme — Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- [OctoAcme — Release & Deployment Guide](./octoacme-release-and-deployment.md)
