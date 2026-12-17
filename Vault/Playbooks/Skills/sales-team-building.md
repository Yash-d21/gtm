---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/sales-team-building.md`

# sales-team-building

Sales hiring out of order is the most expensive mistake in SaaS. VP Sales

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Sales hiring out of order is the most expensive mistake in SaaS. VP Sales
before $2M ARR: 70% failure rate. SDR as first hire: founder manages a
junior rep while still closing every deal. AE mis-hire cost: $484K over
24 months (QuotaSignal data).

This method provides the correct sequence, POD design, compensation models,
and coaching framework — all drawn from Winning by Design, SaaStr research,
and operator data.

### Phase 1: WbD GTM Index Self-Assessment

Before hiring, score your GTM maturity 1-10 across: Revenue Model (pricing
clarity), Data Model (CRM hygiene), Math Model (unit economics), Operating
Model (process documentation), Growth Model (channel ROI), GTM Model
(cross-functional alignment).

Score below 6: fix fundamentals before scaling the team. Load
`pipeline-management` to build the Operating Model (stages + SPICED + exit
criteria) and `sales-enablement` for the playbook. Do not hire or engage
agencies (`hiring-agencies`) until Operating Model ≥6. Adding headcount
to a broken system multiplies the damage.

**Scale gates:** Before any hire, pass `solo-founder-gtm/references/scale-readiness-gates.md`.
If `when-not-to-scale.md` stop signals are active — hold hiring 90 days.

### Phase 2: Hiring Sequence by ARR

| Stage | Hire | Role | OTE Range | Trigger |
|---|---|---|---|---|
| Founder-led | None | Founder closes everything | — | Validating the motion |
| $0-500K ARR | Senior AE (1st) | Full-stack: prospect + close | $120-160K | Founder closed 10-20 deals |
| $500K-2M ARR | 2nd AE | Second full-stack AE | $120-180K | 1st AE at quota, founder bottlenecked |
| $500K-2M ARR | SDR (1st) | Feed pipeline to AEs | $58-85K | AEs maxed on capacity, pipeline thin |
| $2M+ ARR | Player-coach Manager | Manage + sell | $170-235K | 2+ reps at quota, process repeatable |
| $5M+ ARR | VP Sales | Scale the org | $240-380K | 5+ reps, $2M+ ARR, proven playbook |
| $500K-2M ARR | GTM Engineer (1st) | Clay, enrichment, routing, signal plays | $95-130K | Founder >10 hrs/wk on Clay; lists delayed |
| $2M+ ARR | Senior GTM Engineer | n8n, loops, stack ownership | $125-165K | Agency spend >$8K/mo; sync jobs break |
| $5M+ ARR, 8+ reps | RevOps / Sales Ops | Forecast, CRM policy, reporting | $95-150K | Data/reporting chaos |
| $5M+ ARR, ramp >6mo | Sales Enablement | Onboarding, training | $100-150K | Onboarding cost justifies dedicated role |

### Phase 3: POD Design (WbD)

POD = SDRs + AEs + CSMs grouped as a team focused on a vertical/segment.

**POD ratios by product complexity:**
- Simple (low-touch, fast cycle): 2 SDR : 3 AE : 1 CSM
- Moderate (standard B2B SaaS): 1 SDR : 2 AE : 1 CSM
- Complex (enterprise, long cycle): 1 SDR : 1 AE : 1 CSM

**Early-stage POD evolution:** 2:1:1 (kick-start) → 1:2:1 (AE leads) →
1:1:1 (full team). Promote SDRs into AE roles as the motion matures.

**POD economics:** Calculate cost per POD vs ARR generated. Target: POD cost
under 35% of ARR generated at 80% ramp.

### Phase 4: Compensation Design

**Canonical strategy:** `executive-compensation/references/gtm-compensation-strategy.md`
(Pattern 35). **Bands:** `gtm-role-descriptions/references/comp-benchmarks.md`.
**Stage matrix:** `executive-compensation/references/comp-by-role-stage.md`.
**Worksheets:** `ote-calculator-template.md`, `comp-plan-design-worksheet.md`.
**Pod economics:** `references/force-management-playbook.md`.

**AE Compensation:**
- 50/50 base/variable standard for early-stage
- OTE ≤ 20% of year-1 ARR quota (OTE $120K → quota $600K)
- Linear model: flat commission rate. Best for predictable volume.
- Accelerated model: higher rate after hitting quota. Drives over-performance.
- Split model: lower per-SQL rate + bonus per closed deal. Drives quality pipeline.

**SDR Compensation:**

### Phase 5: REKS Coaching (WbD)

Diagnose before coaching. For each rep:

**Results:** Is the rep hitting quota? If no, dig deeper.
**Efforts:** Is the rep doing the activities that drive results? Calls, emails,
meetings. If no: effort problem. Coach on discipline and prioritization.
**Knowledge:** Does the rep know the product, ICP, and process? If no:
knowledge problem. Train on fundamentals.
**Skills:** Can the rep execute in conversation? Discovery, demo, objection
handling. If no: skill problem. Practice, role-play, call review.

Study top performers to identify what excellence looks like. Coach toward
that standard, not toward the average.

### Phase 6: Ramp Plan (30/60/90 Day)

**Days 1-30:** Learn product, shadow calls, understand ICP, study playbook.
**Days 31-60:** Own pipeline, run discovery independently, first deals under
manager supervision.
**Days 61-90:** Quota-bearing with ramp credit (typical 50–75% quota months 1–3).
Manager reviews deal reviews weekly.

**Full productivity vs 30-60-90:** Day 90 = quota-*bearing* milestone in the plan;
Bridge Group **4.5–6 months** = fully productive vs tenured peer. Reconcile in
`references/benchmark-reconciliation.md` and `revenue-team-onboarding/references/ramp-benchmarks.md`.
HR onboarding system → `gtm-role-descriptions/references/hr-gtm-playbook.md`.

**Where it fails**

- VP Sales before $2M ARR.
- SDR as first hire.
- No written sales process.
- AE mis-hire.
- Comp complexity.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[founder-sales]]
- [[pipeline-management]]
- [[sales-enablement]]
- [[gtm-role-descriptions]]
- [[hiring-by-role]]
- [[hiring-agencies]]
- [[solo-founder-gtm]]
- [[sales-coaching]]
- [[gtm-system-architecture]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[founder-sales]]
- [[pipeline-management]]
- [[sales-enablement]]
- [[gtm-role-descriptions]]
- [[hiring-by-role]]
- [[hiring-agencies]]
- [[solo-founder-gtm]]
- [[sales-coaching]]
- [[gtm-system-architecture]]

### In

- [[Method Index]]
- [[building-saas]]
- [[cold-calling]]
- [[executive-compensation]]
- [[first-hires-playbook]]
- [[founder-comp-playbook]]
- [[founder-sales]]
- [[gtm-leadership]]
- [[gtm-recruiting]]
- [[gtm-role-descriptions]]
- [[hiring-agencies]]
- [[hiring-by-role]]
- [[hiring-contractors]]
- [[job-posting-strategy]]
- [[partner-programs]]
- [[pipeline-management]]
- [[revenue-forecasting]]
- [[revenue-team-onboarding]]
- [[saas-outcomes]]
- [[solo-founder-gtm]]
