---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/gtm-system-architecture.md`

# gtm-system-architecture

Revenue model, data model, operating model.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

A GTM system is the operating system underneath your revenue. It's the answer
to "how does money flow through this company?" — not "what tactics are we
running this quarter?"

Winning by Design's GTM Index framework scores 1-10 across six interconnected
models. Most companies break because they optimize one model while neglecting
the others. This method designs all six as one unified system.

### Phase 1: The Six Models (WbD GTM Index)

Score each 1-10, then identify the weakest link:

**1. Revenue Model — "Do we know how we make money?"**
- Pricing clarity, packaging, discount authority, expansion model.
- Weak: "We charge whatever the customer agrees to."
- Strong: "Standard tiers, defined discount rules, clear expansion path."

**2. Data Model — "Can we answer basic questions about our business?"**
- CRM hygiene, pipeline data, conversion rates, attribution.
- Weak: "We don't know our MQL→SQL conversion rate."
- Strong: "Every deal has stage, source, close date, and MEDDIC dimensions."

**3. Math Model — "Do unit economics work?"**
- LTV:CAC, payback period, CAC by channel, churn rates, NRR.
- Weak: "We don't track CAC by channel. We think churn is around 3%."
- Strong: "CAC payback is 8 months, LTV:CAC is 4:1, NRR is 115%."

**4. Operating Model — "Is there a documented process someone could follow?"**

### Phase 2: Bowtie Architecture

Revenue doesn't end at "closed won." It continues through retention and
expansion. Design the Bowtie:

Each stage has: owner (which team), goal (what success looks like), handoff
criteria (when to pass to next stage), and metrics (how to measure).

### Phase 3: System Integration

The six models don't operate independently:

- **Revenue Model ↔ Math Model:** Pricing choices determine unit economics.
Lower price → lower ARPU → longer CAC payback. Know the tradeoff.
- **Data Model ↔ Operating Model:** If CRM data is unreliable, the process
can't be inspected. Fix data before adding process.
- **Growth Model ↔ GTM Model:** Marketing channels produce demand. Sales
converts it. CS retains it. If any link breaks, the system fails.
- **Weakest link principle:** The lowest-scoring model caps the entire system.
A 9/10 Revenue Model with a 3/10 Data Model is a 3/10 system.

### Phase 4: Implementation Roadmap

Don't fix all six at once. Sequence by impact:

1. **Fix the Math Model first.** If unit economics don't work, nothing else
matters. Know your CAC, LTV, churn, payback.
2. **Fix the Data Model.** Clean CRM, define stages, establish reporting.
3. **Design the Operating Model.** Document processes, build playbooks.
4. **Optimize the Growth Model.** Test channels, measure CAC per channel.
5. **Refine the Revenue Model.** Pricing, packaging, discount rules.
6. **Align the GTM Model.** Cross-functional alignment, shared metrics.

**Where it fails**

- Optimizing one model in isolation.
- No Bowtie.
- Self-assessment without evidence.
- Trying to fix everything at once.
- GTM model owned by one function.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[pipeline-management]]
- [[sales-team-building]]
- [[using-gtm-skills]]
