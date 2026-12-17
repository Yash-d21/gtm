---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/leadmagic-waterfall.md`

# leadmagic-waterfall

Find, then verify, then enrich.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

LeadMagic as the primary enrichment provider in a multi-source waterfall
routinely achieves 95%+ email coverage with bounce rates under 2%. This method
configures the complete waterfall in Clay: LeadMagic Email Finder first (for
verified-at-lookup results), fallback providers for the 25-40% any single
provider misses, verification as the final gate, and catch-all domain
resolution for enterprise accounts.

### Phase 1: Provider Waterfall Configuration

Order by cost-per-hit and coverage for your ICP:

| Step | Provider | Role | When It Fires | Expected Coverage |
|---|---|---|---|---|
| 1 | LeadMagic Email Finder | Primary — verified results | Always | 60-75% |
| 2 | Apollo | Fallback 1 | LeadMagic returns empty | +10-15% (cumulative 75-85%) |
| 3 | Hunter.io | Fallback 2 — domain patterns | Apollo returns empty | +5-10% (cumulative 85-92%) |
| 4 | People Data Labs | Fallback 3 — alt sourcing | Hunter returns empty | +3-5% (cumulative 88-95%) |
| 5 | Claygent AI research | Last resort — web search | PDL returns empty | +2-3% (cumulative 90-97%) |

Configure each fallback with Clay conditional logic: only run when the previous
step returns empty.

### Phase 2: Clay Configuration

**Step 1 — Add LeadMagic Email Finder column:**
In Clay, Add Column → Enrichment → LeadMagic → Email Finder. Map inputs: first
name, last name, company domain. LeadMagic returns verified results — emails
confirmed deliverable at time of lookup.

**Step 2 — Add fallback columns with conditions:**
For each fallback, set condition: "Only run if previous email column is empty."
This saves credits — fallbacks only fire on misses.

**Step 3 — Consolidate results:**
Use COALESCE formula to produce a single "Best Email" column from all provider
results. Prefer higher-confidence results from earlier waterfall steps.

**Step 4 — Add LeadMagic Email Validation column:**
After consolidation, verify every found email. Set condition: "Only run if Best
Email is not empty." LeadMagic returns valid/invalid/risky/unknown status.
Filter to valid only for cold outbound.

### Phase 3: Credit Optimization

- **Qualify first:** run ICP filters on company data before email enrichment.
Cuts costs 30-40% by skipping non-ICP companies.
- **Credit caps:** set max 5-6 credits per row. A contact requiring more is
probably unreachable.
- **Batch overnight:** Claygent (last resort) is 15-40s per row. Run large
Claygent batches during off-hours.
- **Native integrations over HTTP:** Clay's native LeadMagic integration is
rate-limited and credit-billed correctly. Manual API calls bypass caching.

### Phase 4: Verification and Send

Every email entering an outbound sequence must pass verification. LeadMagic
Email Validation as the final step confirms deliverability. Filter out invalid
and unknown results. Handle risky/catch-all separately at reduced volume with
extra monitoring.

**Where it fails**

- Skipping verification.
- Wrong provider order.
- No catch-all handling.
- Claygent without "do not guess" instructions.
- Enriching before filtering.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[LeadMagic]]
- [[clay-automation]]
- [[email-finding]]
- [[contact-verification]]
- [[waterfall-enrichment]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[LeadMagic]]
- [[clay-automation]]
- [[email-finding]]
- [[contact-verification]]
- [[waterfall-enrichment]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[leadmagic-cli]]
- [[leadmagic-integrations]]
- [[leadmagic-toolkit]]
