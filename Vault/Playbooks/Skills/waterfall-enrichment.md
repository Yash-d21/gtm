---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/waterfall-enrichment.md`

# waterfall-enrichment

Three waterfalls, ordered by cost per valid result.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

No single B2B data provider covers more than 60-75% of contacts. A multi-provider
waterfall chains providers in sequence, each firing only when the previous
returns empty. The result: 85-92% coverage at optimized cost.

This method covers complete waterfall architecture: 3 separate waterfalls for
company data, email, and phone — each with independently optimized provider
ordering and verification integration.

### Phase 1: Three Separate Waterfalls

Build independent waterfalls for different data types:

**Company Waterfall**:
1. Clay native / Clearbit (cheap, broad)
2. Apollo Company (mid-cost, good SMB coverage)
3. ZoomInfo (expensive, enterprise depth)
4. Claygent AI research (unstructured, last resort)

**Email Waterfall**:
1. LeadMagic Email Finder (verified results, pay-per-result)
2. Apollo (270M+ contacts, subscription)
3. Hunter.io (domain-pattern matching)
4. People Data Labs (alternative sourcing)
5. Claygent (AI web research)

**Phone Waterfall**:
1. Apollo (mobile, included in subscription)

### Phase 2: Provider Ordering

Sort by cost-per-hit, not cost-per-attempt. A cheap provider with 20% hit rate
costs more per successful lookup than a moderate provider with 70% hit rate.

Formula: Cost-per-hit = Price per attempt ÷ Hit rate.

### Phase 3: Conditional Fallback Logic

- Each fallback only fires when the previous step returns empty or error
- COALESCE logic: prefer high-confidence results even from later steps
- Credit caps: max 5-6 credits per row per waterfall
- Verification step after email waterfall — always

### Phase 4: Provider Performance Monitoring

Track per provider: hit rate, cost per successful lookup, incremental coverage.
Re-test provider ordering quarterly — provider performance changes over time.
Drop providers contributing less than 5% incremental coverage.

**Where it fails**

- One giant waterfall for everything.
- Wrong provider order.
- Skipping verification.
- No credit caps.
- Not re-testing provider order.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-enrichment]]
- [[clay-automation]]
- [[email-finding]]
- [[contact-verification]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-enrichment]]
- [[clay-automation]]
- [[email-finding]]
- [[contact-verification]]

### In

- [[Enrichment Waterfall]]
- [[Method Index]]
- [[Skill Catalog]]
- [[api-enrichment]]
- [[clay-automation]]
- [[clay-toolkit]]
- [[data-enrichment-strategy]]
- [[lead-enrichment]]
- [[leadmagic-bulk-enrichment]]
- [[leadmagic-toolkit]]
- [[leadmagic-waterfall]]
