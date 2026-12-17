---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/revenue-team-onboarding.md`

# revenue-team-onboarding

Ramp is a **system output**, not a personality test. Slow ramp usually means

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Ramp is a **system output**, not a personality test. Slow ramp usually means
broken onboarding: no security access day one, no shadow path, Slack chaos,
and enablement PDFs nobody opens. This method designs revenue onboarding:
**security-first access**, structured 30-60-90, certification gates, and Slack
norms that accelerate time-to-first-qualified-meeting.

**Parallel lifecycle:** Revenue team Hire → Ramp → Productivity → Promotion/Exit.  
Customer lifecycle index → `references/gtm-lifecycle-stages.md` (team table).  
Ramp metrics → `references/lifecycle-metrics-by-stage.md` (Revenue Team Ramp).  
Comp plans must align with ramp credit — `executive-compensation/references/gtm-compensation-strategy.md`
(Pattern 35) · `references/benchmark-reconciliation.md` (ramp vs productivity).

Enablement assets → `sales-enablement`. Coaching → `sales-coaching` (REKS).
Process → `pipeline-management`.

### Phase 1: Pre-Start (Security & Access)

**Day 0 checklist** — load `references/security-access-checklist.md`:

| System | Owner | SLA |
|---|---|---|
| Email + calendar | IT | Day 0 |
| CRM (least privilege) | RevOps | Day 0 |
| Sequencer | RevOps | Day 1 |
| Slack | IT | Day 0 |
| Gong / call recorder | RevOps | Day 1 |
| Enrichment tools | RevOps | Day 1 |
| Clay + n8n (GTM Engineer) | RevOps / GTM Eng manager | Day 0–1 |
| SSO / MFA enforced | IT | Day 0 |
| Laptop + MDM | IT | Before start |

### Phase 2: Week 1 — Immersion

| Day | Activity |
|---|---|
| 1 | Company, ICP, product demo, tool access verify |
| 2 | Shadow 4 live calls (SDR or AE) |
| 3 | Pipeline stages + CRM hygiene (`pipeline-management`) |
| 4 | Messaging certification (`sales-enablement`) |
| 5 | Mock discovery + manager sign-off |

**Slack:** Add to `#sales-team`, `#wins`, `#deal-desk` — not 20 channels day one.
Load `references/slack-engagement.md`.

**Week 1 questions (both sides):** Manager and new hire align expectations via
`references/onboarding-questions.md` and `templates/new-hire-questionnaire.md`
(Roberge onboarding machine — diagnose ramp blockers early).

### Phase 3: 30-60-90 Plan

| Period | SDR | AE |
|---|---|---|
| **30** | Certified messaging; 50 calls; 5 meetings held | Shadow 10 calls; 2 self-sourced opps |
| **60** | 50% quota; SQO quality pass | 50% quota; full cycle on 1 deal |
| **90** | Full quota | Full quota; forecast in CRM |

Template: `templates/30-60-90-sales.md`

**GTM Engineer / RevOps:** Use OKR-based 30-60-90 from `gtm-role-descriptions` →
the `gtm-role-descriptions` skill (gtm-engineer-jd.md) (stack audit week 1, one quick-win workflow,
production runbooks by day 90). Interview handoff context: `gtm-engineer-hiring.md`.

### Phase 4: Certification Gates

No live outbound until:

- [ ] ICP quiz pass
- [ ] CRM hygiene lab pass
- [ ] Recorded mock call score ≥4/5
- [ ] Security training complete
- [ ] Password manager + MFA verified (`gtm-security-hygiene-basics.md`)
- [ ] Messaging doc peer-reviewed (Jason Bay PVP-style for outbound)

### Phase 5: Ramp Reduction Tactics

| Tactic | Impact |
|---|---|
| Pre-built lists in CRM day 1 | -2 weeks to first meeting |
| Buddy SDR/AE for 4 weeks | +20% 90-day attainment |
| Daily 15-min manager coaching (Kevin Dorsey) | Faster skill correction — `sales-coaching` call rubric |
| Gong library "top 10 calls" | Pattern recognition |
| SPICED cheat sheet on second monitor | Better discovery scores |

### Phase 6: Slack Engagement Norms

- **Daily standup thread** in `#sales-team` (async-friendly)
- **Win reactions** in `#wins` — manager amplifies
- **Deal help** in `#deal-desk` with SPICED context required
- **No DM-only questions** that should be team learning
- **Response SLA:** manager <4h on ramp blockers

### Phase 7: Measure Ramp

| Metric | Target |
|---|---|
| Days to first qualified meeting | SDR <21; AE <30 |
| Days to first opp created | AE <45 |
| 90-day attainment | ≥70% of tenured baseline |
| CRM hygiene score | ≥90% required fields |

**Where it fails**

- Tools day 5.
- PDF dump.
- Live sends day 1.
- Slack channel sprawl.
- No security training.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[sales-enablement]]
- [[sales-coaching]]
- [[gtm-leadership]]
- [[soc2-compliance]]
- [[security-assessments]]
- [[pipeline-management]]
- [[sales-team-building]]
- [[gtm-role-descriptions]]
- [[revops-tech-stack]]
- [[deal-desk]]
- [[customer-onboarding]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[sales-enablement]]
- [[sales-coaching]]
- [[gtm-leadership]]
- [[soc2-compliance]]
- [[security-assessments]]
- [[pipeline-management]]
- [[sales-team-building]]
- [[gtm-role-descriptions]]
- [[revops-tech-stack]]
- [[deal-desk]]
- [[customer-onboarding]]

### In

- [[Method Index]]
- [[cold-calling]]
- [[customer-onboarding]]
- [[deal-desk]]
- [[executive-compensation]]
- [[gtm-leadership]]
- [[gtm-operations]]
- [[gtm-role-descriptions]]
- [[hiring-by-role]]
- [[sales-coaching]]
