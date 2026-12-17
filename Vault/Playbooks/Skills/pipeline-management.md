---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/pipeline-management.md`

# pipeline-management

Most sales teams have CRM stages that describe rep activity, not buyer progress.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most sales teams have CRM stages that describe rep activity, not buyer progress.
Winning by Design's GTM Playbook Kit fixes this: every stage needs a **Goal**
(what success looks like), **In-Stage Actions** (what the rep does), and **Exit
Criteria** (evidence required to advance). Without all three, pipeline reviews
degenerate into confidence theater.

This method designs the full sales process — stages, SPICED fields per stage,
conversion metrics, Bowtie handoffs to CS, forecast categories, and inspection
cadences. Load `gtm-system-architecture` first if you have not scored the six
WbD models. Load `sales-enablement` after this to build the playbook assets
reps use at each stage.

### Phase 1: Motion Selection (WbD by ACV)

| ACV Range | Motion | Typical Stages | Cycle |
|---|---|---|---|
| <$5K | Transactional | 4–5 stages, self-serve assist | Days–2 weeks |
| $5K–$50K | Consultative | 5–7 stages, SDR optional | 2–8 weeks |
| $50K+ | Strategic | 7–9 stages, multi-thread required | 2–6 months |

Pick one motion per segment. Do not run enterprise stages on SMB deals.

### Phase 2: Stage Design (GTM Playbook Kit)

For each stage, document all three components:

| Component | Definition | Bad Example | Good Example |
|---|---|---|---|
| **Goal** | What buyer + seller achieve at this stage | "Have a call" | "Pain quantified with business impact" |
| **In-Stage Actions** | Rep activities that advance the buyer | "Send follow-up" | "Run SPICED discovery, document Impact $" |
| **Exit Criteria** | Evidence required to advance (CRM fields) | "Rep feels good" | "Impact field populated, EB identified" |

**Consultative motion — reference stage map:**

| Stage | Goal | Key Exit Criteria (Evidence) |
|---|---|---|
| 1. Target | Account fits ICP | ICP score ≥ threshold, verified contacts |
| 2. Connect | Interest established | Reply received, Situation documented |
| 3. Discovery | Pain + Impact quantified | SPICED: Pain, Impact, Critical Event captured |

### Phase 3: SPICED Field Mapping

Map SPICED dimensions to stages — capture progressively, not all at once:

| SPICED | Captured By Stage | CRM Field Examples |
|---|---|---|
| **S**ituation | Connect → Discovery | `current_tools`, `team_size`, `process_today` |
| **P**ain | Discovery | `primary_pain`, `pain_owner` |
| **I**mpact | Discovery | `impact_annual_cost`, `impact_metric` |
| **C**ritical Event | Discovery → Solution | `why_now`, `deadline_date` |
| **D**ecision | Solution → Proposal | `economic_buyer`, `decision_process`, `criteria` |

**Disqualification rule:** No Critical Event by end of Discovery → downgrade to
nurture or Closed Lost. No deal urgency = no deal timeline.

### Phase 4: MEDDICC Scorecard (Andy Whyte)

Score each dimension 0 (unknown), 1 (suspected), or 2 (confirmed with evidence).
Re-score after every meeting. Load `meeting-prep` for discovery questions and
`sales-coaching` for manager-led deal reviews.

| Letter | Dimension | Confirmed (Score 2) Requires | CRM Field |
|---|---|---|---|
| **M** | Metrics | Buyer-defined KPIs with baseline and target | `success_metrics`, `metric_baseline` |
| **E** | Economic Buyer | Named person with budget authority; met directly | `economic_buyer_name`, `eb_engaged_date` |
| **D** | Decision Criteria | Documented evaluation criteria (incl. yours) | `decision_criteria` |
| **D** | Decision Process | Mapped steps, dates, approvers | `decision_process_steps` |
| **I** | Identify Pain | Quantified pain + cost of inaction | `identified_pain`, `cost_of_inaction` |
| **C** | Champion | Power + influence + personal win + sells internally | `champion_name`, `champion_test_passed` |
| **C** | Competition | Named competitors, status quo, build-vs-buy assessed | `competition_landscape` |

### Phase 5: Conversion Metrics (Roberge + WbD)

Define target conversion rates between stages. Measure monthly:

| Conversion | Formula | Healthy Range (Consultative) |
|---|---|---|
| Target → Connect | Connects / Targets worked | 15–25% |
| Connect → Discovery | Meetings held / Connects | 40–60% |
| Discovery → Solution | Demos / Discoveries | 50–70% |
| Solution → Proposal | Proposals / Demos | 40–60% |
| Proposal → Closed Won | Wins / Proposals | 25–40% |

When a conversion drops >10 points below baseline, inspect exit criteria —
reps are advancing deals without evidence, or the stage Goal is wrong.

**Time-in-stage limits:** Discovery >21 days without Critical Event = stalled.
Alert + manager review. Proposal >30 days without EB engagement = at risk.

### Phase 6: Bowtie Handoffs

Sales process does not end at Closed Won. Define handoff packages:

| Handoff | From → To | Package Contents | SLA |
|---|---|---|---|
| MQL → SDR/AE | Marketing → Sales | Source, campaign, SPICED Situation | 24 hours |
| SDR → AE | SDR → AE | SPICED summary, meeting notes, next steps | Same day |
| AE → CS | Sales → Onboarding | Full SPICED, stakeholders, success criteria, contract scope | Before kickoff |
| CS → AE (expansion) | CS → Sales | Usage signals, expansion trigger, champion status | On signal |

Load `gtm-system-architecture` for the full Bowtie (Onboarding → Adoption →
Expansion → Renewal) and CS stage design.

### Phase 7: Forecast Categories

| Stage Group | Forecast Category | Confidence |
|---|---|---|
| Target, Connect | Pipeline | 10–20% |
| Discovery, Solution | Upside | 30–50% |
| Proposal, Negotiation | Commit | 70–85% |
| Closed Won | Won | 100% |

Commit deals require all Exit Criteria for Proposal stage met — not rep optimism.

### Phase 8: Deal Inspection Cadence

**Weekly pipeline review (60 min):**
1. New deals entered — exit criteria met for current stage?
2. Stalled >14 days — which SPICED/MEDDICC dimension is missing?
3. Commit at risk — what changed since last week?
4. Missing next steps — action assigned with date
5. Close date pushed — pattern or one-off?

**Deal review questions (never "how do you feel?"):**
- "Walk me through each SPICED field — what's the evidence?"
- "Who is the Economic Buyer and when did you last speak to them?"
- "What is the Critical Event date and what happens if they miss it?"
- "What would cause this deal to die?"

Load `sales-coaching` for REKS-based manager coaching on process adherence.

**Where it fails**

- Stages named after rep activity.
- SPICED collected once, never updated.
- No conversion metrics.
- Handoff to CS is an email.
- Too many stages.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[gtm-system-architecture]]
- [[sales-enablement]]
- [[sales-coaching]]
- [[buyer-indecision]]
- [[founder-sales]]
- [[sales-team-building]]
- [[meeting-prep]]
- [[gtm-metrics]]
- [[crm-integration]]
- [[revenue-forecasting]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[gtm-system-architecture]]
- [[sales-enablement]]
- [[sales-coaching]]
- [[buyer-indecision]]
- [[founder-sales]]
- [[sales-team-building]]
- [[meeting-prep]]
- [[gtm-metrics]]
- [[crm-integration]]
- [[revenue-forecasting]]

### In

- [[Jeb Blount]]
- [[Fanatical Prospecting]]
- [[Method Index]]
- [[attribution]]
- [[buyer-indecision]]
- [[conference-strategy]]
- [[crm-toolkit]]
- [[deal-desk]]
- [[earnings-signal-play]]
- [[event-driven-outreach]]
- [[field-marketing]]
- [[gtm-leadership]]
- [[gtm-metrics]]
- [[gtm-operations]]
- [[hiring-agencies]]
- [[inbound-triage]]
- [[leadmagic-job-change]]
- [[meeting-prep]]
- [[objection-handling]]
- [[proactive-alerts]]
- [[revenue-forecasting]]
- [[revenue-team-onboarding]]
- [[sales-coaching]]
- [[sales-enablement]]
- [[sales-team-building]]
- [[strategic-gifting]]
- [[using-gtm-skills]]
- [[webinar-strategy]]
- [[win-loss-analysis]]
