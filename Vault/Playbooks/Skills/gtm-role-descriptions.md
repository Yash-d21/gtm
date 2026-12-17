---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/gtm-role-descriptions.md`

# gtm-role-descriptions

Bad job descriptions attract the wrong candidates and repel the right ones.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Bad job descriptions attract the wrong candidates and repel the right ones.
"Rockstar SDR wanted" gets noise. A constraint-first JD with transparent comp,
clear outcomes, and org context gets builders. The mistake: copying a generic
LinkedIn template without org placement, quota math, or reporting lines.

This method is the GTM hiring anchor: job description templates per revenue
role, org charts by ARR stage, compensation benchmarks, and where to post.
Load `sales-team-building` for hire sequence timing; load `gtm-recruiting` for
sourcing, closing, and offer negotiation; load `hiring-by-role` for interview
scorecards after the JD is written.

### Phase 1: Org Context (Before Writing the JD)

Define where this role sits:

| ARR Stage | Typical Revenue Org | Reports To |
|---|---|---|
| $0–$1M | Founder sells; maybe 1 full-stack AE | Founder/CEO |
| $1–$3M | 2–3 AEs, 1–2 SDRs, founder or player-coach mgr | Founder or Head of Sales |
| $3–$10M | Manager + AEs + SDRs + 1–2 CSMs | VP Sales / CRO |
| $10M+ | VP Sales, Sales Ops, Enablement, CS leader | CRO |

Full org charts in `references/org-by-stage.md`. POD design in `sales-team-building`.

### Phase 2: JD Structure (Betts / Constraint-First)

Every GTM JD uses this order — see `templates/job-description.md`:

1. **Title + stage context** — "Account Executive (Hire #2, $2M ARR)"
2. **Why this role exists** — business constraint, not "we're growing"
3. **What you'll own** — 5–7 outcome bullets (not task lists)
4. **What success looks like** — 90-day and 12-month measurable outcomes
5. **Who you are** — achievements, not years (Roberge traits for sales)
6. **Org context** — reports to, partners with, team size today
7. **Compensation** — transparent OTE/salary range, equity, benefits
8. **How to apply** — simple; include work sample or numbers ask for sales

**Anti-patterns:** rockstar/ninja, "fast-paced," years-only requirements,
hidden comp, generic "join our journey."

### Phase 3: Role Catalog (Quick Reference)

Full specs in `references/role-catalog.md`. Compensation ranges are US B2B
SaaS benchmarks — adjust by geo and ACV.

| Role | OTE / Salary | Quota (if applicable) | When to Hire |
|---|---|---|---|
| SDR / BDR | $58–85K OTE | 12–20 qualified meetings/qtr | AEs need pipeline |
| AE (mid-market) | $130–190K OTE | $650K–$950K ARR | Founder closed 10–20 deals |
| Senior AE (enterprise) | $170–235K OTE | $850K–$1.2M ARR | $50K+ ACV motion proven |
| Player-coach Manager | $170–235K OTE | Team quota | 2+ AEs at quota |
| VP Sales | $240–380K OTE | Org ARR target | $5M+ ARR, 5+ reps |
| RevOps / Sales Ops | $95–150K salary | N/A | CRM/reporting chaos |
| Sales Enablement | $105–160K salary | N/A | Ramp cost justifies role |
| CSM | $72–115K OTE | NRR / GRR targets | Churn threatens NRR |

### Phase 4: Compensation Plan Elements

**Founders:** Before picking templates, run `founder-comp-playbook` — can you
afford the hire (% ARR), what negotiation reserve exists, how to walk through
equity and quota with candidates.

Pick role-specific template (strategies in `references/saas-comp-strategies.md`;
bands in `references/comp-benchmarks.md`, **updated June 2025 / H1 2026**):

| Role | Template |
|---|---|
| SDR | `templates/comp-plan-sdr.md` |
| AE | `templates/comp-plan-ae.md` |
| Manager | `templates/comp-plan-manager.md` |
| VP / CRO | `templates/comp-plan-vp-cro.md` + `executive-compensation` (clauses) |
| SPIFF / bonus | `templates/comp-plan-spiff.md` |

### Phase 5: Where to Post (GTM Roles)

| Role Level | Primary Channels |
|---|---|
| SDR/AE | LinkedIn, RevGenius, RepVue, Compgauge |
| Manager/VP | Pavilion, Betts, LinkedIn, investor network |
| RevOps | RevOps Co-op, Pavilion, LinkedIn |
| GTM Engineer | RevOps Co-op, LinkedIn, Clay community, Pavilion referrals |
| CSM | Gainsight Pulse, Support Driven, LinkedIn |

Full channel matrix in `job-posting-strategy`.

### Phase 6: Revenue Systems Alignment

Roles must map to systems — load `revops-tech-stack` for tool ownership:

| Role | Typical Systems Owned |
|---|---|
| SDR/AE | CRM, sequencer, enrichment |
| RevOps | CRM admin, forecasting, routing, data hygiene |
| GTM Engineer | Clay, n8n, enrichment, sequences, signal plays, CRM sync |
| Sales Enablement | LMS, playbook, battlecards |
| Demand Gen | MAP, ads, attribution |

**Where it fails**

- JD without org context.
- Quota not tied to OTE.
- SDR comp on activity.
- VP Sales too early.
- Comp hidden.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[founder-comp-playbook]]
- [[gtm-recruiting]]
- [[executive-compensation]]
- [[job-posting-strategy]]
- [[hiring-by-role]]
- [[sales-team-building]]
- [[gtm-leadership]]
- [[first-hires-playbook]]
- [[revops-tech-stack]]
- [[employment-compliance]]
- [[clay-toolkit]]
- [[n8n-automation]]
- [[hiring-agencies]]
- [[revenue-team-onboarding]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[founder-comp-playbook]]
- [[gtm-recruiting]]
- [[executive-compensation]]
- [[job-posting-strategy]]
- [[hiring-by-role]]
- [[sales-team-building]]
- [[gtm-leadership]]
- [[first-hires-playbook]]
- [[revops-tech-stack]]
- [[employment-compliance]]
- [[clay-toolkit]]
- [[n8n-automation]]
- [[hiring-agencies]]
- [[revenue-team-onboarding]]

### In

- [[Method Index]]
- [[executive-compensation]]
- [[founder-comp-playbook]]
- [[gtm-leadership]]
- [[gtm-recruiting]]
- [[hiring-by-role]]
- [[job-posting-strategy]]
- [[revenue-team-onboarding]]
- [[sales-team-building]]
