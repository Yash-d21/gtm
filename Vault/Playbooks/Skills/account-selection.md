---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/account-selection.md`

# account-selection

Build and tier the target account list.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Account selection is the hardest part of ABM. Pick wrong and you waste 6 months.
Pick right and you 3x your close rate. This method builds a weighted scoring model
to tier your TAM into Strategic, Scale, and Programmatic accounts.

### Phase 1: Build Scoring Model

Weight each dimension (must total 100 points):

**Firmographic Fit (35 pts):**
- Industry match (0-10): Direct ICP industry = 10, adjacent = 5, outside = 2
- Employee count (0-10): In sweet spot = 10, near = 5, outside = 2
- Revenue range (0-10): In sweet spot = 10, near = 5, outside = 2
- Geography (0-5): Target region = 5, acceptable = 3, outside = 1

**Technographic Fit (25 pts):**
- Current tech stack (0-15): Complementary tools present = 15, some = 8, none = 2
- Integration potential (0-10): High integration value = 10, medium = 5, low = 2

**Behavioral Signals (25 pts):**
- Website visits (0-10): Frequent, multi-page = 10, some = 5, none = 2
- Content engagement (0-10): Downloads, webinar attendance, newsletter = score by recency
- Social engagement (0-5): LinkedIn follows, comments, shares

**Intent & Trigger (15 pts):**

### Phase 2: Tier Assignment

- **Tier 1 (>80):** 5-15 accounts. Immediate sales + marketing investment.
- **Tier 2 (60-79):** 15-50 accounts. Scaled ABM plays.
- **Tier 3 (40-59):** 50-200 accounts. Programmatic nurture.
- **Below 40:** Not ABM. Generic inbound/outbound only.

### Phase 3: Ongoing Refinement

- Idle whitespace pull (ABSD): filter high-fit prospects with zero prior business and zero open pipeline — that list is the targeted-outbound campaign queue (`references/lars-nilsson-absd.md`)
- Monthly: Re-score based on new signals
- Quarterly: Review tier assignments, promote/demote accounts
- After wins: Analyze what made winners score high — adjust weights
- After losses: Add disqualifying signals discovered in lost deals

**Where it fails**

- Treating ABM as a marketing-only initiative.
- One-size-fits-all tiering.
- Measuring ABM on MQLs.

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
- [[earnings-signal-play]]
- [[strategic-gifting]]
