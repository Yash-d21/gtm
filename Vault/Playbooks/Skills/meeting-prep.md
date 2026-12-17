---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/meeting-prep.md`

# meeting-prep

Win rates are decided before the call. This method produces a one-page brief:

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Win rates are decided before the call. This method produces a one-page brief:
account snapshot, attendee profiles, tailored question banks, and — for active
deals — a MEDDICC gap analysis showing which dimensions still need evidence.

**SPICED** (Winning by Design) structures early discovery conversations.
**Gap Selling** (Keenan) deepens problem diagnosis — current state, future state, quantified gap, root cause, happy-ears guardrails.
**MEDDICC** (Andy Whyte) scores deal qualification with evidence. They do not
contradict — SPICED uncovers; MEDDICC scores. Both map to the same CRM fields
defined in `pipeline-management`.

### Phase 1: Account Research (5 min)

- Company size, industry, revenue, headquarters
- Recent news (funding, hires, launches) — potential Critical Events
- Tech stack and pain signals
- Competitive landscape and status quo risk

### Phase 2: Attendee Research

Per attendee: role, tenure, priorities, LinkedIn activity, likely MEDDICC role
(Champion? Economic Buyer? Technical Buyer? Blocker?).

### Phase 3: SPICED Question Bank (Discovery Calls)

| SPICED | Question Examples |
|---|---|
| **S**ituation | "Walk me through how your team handles [process] today." |
| **P**ain | "What's the most frustrating part of that approach?" |
| **I**mpact | "What does that cost you annually — rough order of magnitude?" |
| **C**ritical Event | "Why is fixing this a priority now versus six months from now?" |
| **D**ecision | "If we find a fit, what does your evaluation process look like?" |

### Phase 4: MEDDICC Question Bank (Qualification Calls)

| Dimension | Question Examples | Confirmed When |
|---|---|---|
| **M**etrics | "How would you measure success 12 months after implementation?" | Baseline + target KPI documented |
| **E**conomic Buyer | "Who ultimately approves budget for initiatives like this?" | EB named; meeting scheduled or completed |
| **D**ecision Criteria | "What are the must-haves vs nice-to-haves in your evaluation?" | Criteria list documented |
| **D**ecision Process | "Walk me through each step from today to signed contract." | Steps, owners, dates mapped |
| **I**dentify Pain | "What happens if this problem isn't solved by [date]?" | Quantified cost of inaction |
| **C**hampion | "Would you be comfortable presenting this internally without us?" | Four-part Champion test passed |
| **C**ompetition | "Who else are you evaluating — including doing nothing?" | Competitors + status quo named |

### Phase 5: Andy Whyte — Champion Test

Score the contact before calling them a Champion:

| # | Criterion | Evidence Required |
|---|---|---|
| 1 | Power to influence the decision | Can access EB and decision committee |
| 2 | Personal win if deal closes | Career, team, or KPI benefit articulated |
| 3 | Articulates problem without you | Repeats pain accurately in their words |
| 4 | Commits to internal selling | Agrees to present or multi-thread on your behalf |

All four required for Champion score = 2. Enthusiasm alone = 1 at best.

### Phase 6: MEDDICC Gap Analysis (Active Deals)

If CRM data exists, score current state and list gaps to close on this call:

Load `pipeline-management` for stage gate minimums before advancing the deal.

### Phase 7: Competitive Context

- Named competitors and status quo
- Decision criteria influence strategy (`competitive-intel`)
- Trap-setting questions for differentiators

**Where it fails**

- MEDDICC as a discovery script.
- Champion = friendly contact.
- Vendor-defined Metrics.
- Ignoring status quo as Competition.
- SPICED and MEDDICC in separate silos.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[pipeline-management]]
- [[competitive-intel]]
- [[objection-handling]]
- [[demo-scripts]]
- [[multi-thread-orchestration]]
- [[roi-calculator]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[pipeline-management]]
- [[competitive-intel]]
- [[objection-handling]]
- [[demo-scripts]]
- [[multi-thread-orchestration]]
- [[roi-calculator]]

### In

- [[Method Index]]
- [[Qualification]]
- [[buyer-indecision]]
- [[demo-scripts]]
- [[earnings-signal-play]]
- [[founder-sales]]
- [[pipeline-management]]
- [[sales-coaching]]
- [[sales-enablement]]
