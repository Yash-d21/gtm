---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/gtm-tool-cost-model.md`

# gtm-tool-cost-model

Seat fees, usage fees, credit cost.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

GTM tool spend hides in **per-seat**, **credit**, **platform**, and **cloud** lines —
and renewals jump 15–30% year two if nobody models TCO. The mistake: approving
tools from demos without a **fully-loaded cost per rep** or **cost per $1M ARR**.
This method builds finance-ready tool budgets: licensing, usage, implementation,
and infra — tied to ARR stage and headcount.

Stack design → `revops-tech-stack`. Contract terms → `vendor-contracts`.
P&L integration → `financial-modeling`. **Operational spend** (Ramp, approvals,
vendor roster) → `gtm-spend-management`.

### Phase 1: Inventory Categories

| Category | Cost models | Examples |
|---|---|---|
| **CRM** | Per seat + platform | HubSpot, Salesforce, Attio |
| **Enrichment** | Credits / API calls | LeadMagic, Clay, ZoomInfo |
| **Sequencing** | Per mailbox/seat | Outreach, Salesloft, Instantly |
| **Data / intent** | Subscription + seats | 6sense, Bombora |
| **Conversation intel** | Per seat + recording | Gong, Chorus |
| **Marketing automation** | Contacts tier + seats | HubSpot MA, Marketo |
| **Product analytics** | MTU / events | Amplitude, Mixpanel |
| **Cloud / integration** | Usage | AWS, n8n cloud, Zapier tasks |
| **Support** | Per agent | Zendesk, Intercom |

Load `references/cost-model-templates.md` for formulas.

### Phase 2: Build Line Items

For each tool document:

**Hidden costs:** Salesforce SI, HubSpot onboarding, Clay consultant, API overages, sandbox fees, premium support.

### Phase 3: Stage Benchmarks (% of ARR)

| ARR | Typical GTM tool spend | Notes |
|---|---|---|
| <$1M | 3–8% ARR | Lean stack; founder tools |
| $1–5M | 5–12% ARR | First CRM Pro, enrichment |
| $5–20M | 8–15% ARR | Gong, intent, marketing hub |
| $20M+ | 10–18% ARR | Enterprise CRM, data platform |

### Phase 4: Cost Per Rep

Target: **<$500/mo** per AE at SMB; **$800–1500/mo** at enterprise motion.

### Phase 5: Credit-Based Tools

| Tool type | Model |
|---|---|
| Enrichment API | $/verified email, $/company enrich |
| Clay | Credits per row × monthly rows |
| LLM in stack | Tokens × workflows/month |

Build **sensitivity table:** 1x, 2x, 3x volume.

### Phase 6: Cloud & Integration

- n8n self-host vs cloud: instance + execution count
- Webhook middleware, data warehouse (Snowflake/BigQuery) for RevOps
- Allocate **20% overhead** for integration maintenance if no RevOps FTE

### Phase 7: Renewal Negotiation

- Multi-year discount (10–20% typical)
- Seat true-down rights
- Credit rollover caps
- Co-terming vendors to fiscal year

### Phase 8: Operationalize Spend (Ramp)

TCO is the plan; **Ramp + vendor register** is actuals:

1. Load `gtm-spend-management` → vendor-spend-register + ramp-card-policy
2. Map each TCO line to virtual card or bill pay
3. Enforce spend-approval-matrix before new vendors
4. Monthly: Ramp actuals vs tool-cost-sheet variance

**Where it fails**

- CRM seat creep.
- Clay credits surprise.
- Annual prepay all tools.
- Ignoring implementation.
- No allocation to CS/marketing.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[revops-tech-stack]]
- [[tool-selection-stack]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[revops-tech-stack]]
- [[tool-selection-stack]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[analytics-toolkit]]
- [[gtm-operations]]
- [[gtm-spend-management]]
- [[revops-tech-stack]]
- [[solo-founder-gtm]]
- [[tool-selection-stack]]
