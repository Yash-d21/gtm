---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/revenue-forecasting.md`

# revenue-forecasting

Create a forecast that explains both the number and the evidence behind it. This method combines deal-level judgment with historical conversion, timing, capacity, and scenario math.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Create a forecast that explains both the number and the evidence behind it. This method combines deal-level judgment with historical conversion, timing, capacity, and scenario math. It produces a model, inspection agenda, change log, and accuracy scorecard instead of a single untraceable target.

### 1. Define the forecast contract

State whether the forecast covers bookings, ARR, recognized revenue, consumption, renewals, or expansion. Record currency, time zone, cutoff, data snapshot, and owner.

### 2. Normalize categories

Define pipeline, upside, likely, commit, and closed using observable exit criteria. Document who can change a category and when. Avoid labels that mean different things by manager.

### 3. Build the opportunity rollup

Use `templates/forecast-model.csv`. For each deal, capture amount, category, stage, buyer evidence, remaining risk, next event, expected date, probability basis, and scenario inclusion.

### 4. Add historical math

Calculate conversion and timing distributions by segment, source, motion, and stage where sample size allows. Compare manager judgment with historical likelihood; preserve both instead of blending them invisibly.

### 5. Model scenarios

Produce downside, base, and upside cases. Include existing closed revenue, weighted open pipeline, expected new pipeline, renewals, expansion, churn, and implementation or consumption timing when relevant.

### 6. Inspect movement and risk

Run `templates/inspection-agenda.md`. Focus on category changes, slipped dates, amount changes, stage aging, absent buyer events, concentration, and new evidence since the prior snapshot.

### 7. Reconcile cross-functional views

Align Sales, RevOps, Finance, and CS on definitions and deltas. Record unresolved assumptions explicitly; do not hide disagreement inside an averaged number.

### 8. Score forecast accuracy

After the period, measure absolute and directional error, commit attainment, slip rate, conversion calibration, and bias by team or segment. Turn recurring miss patterns into process or data fixes.

**Where it fails**

- Treating pipeline coverage as a forecast.
- Using rep probability as evidence.
- Mixing bookings and revenue.
- Silently changing assumptions.
- Never grading the forecast.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[pipeline-management]]
- [[gtm-metrics]]
- [[sales-team-building]]
- [[financial-modeling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[pipeline-management]]
- [[gtm-metrics]]
- [[sales-team-building]]
- [[financial-modeling]]

### In

- [[Method Index]]
- [[pipeline-management]]
