---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/data-enrichment-strategy.md`

# data-enrichment-strategy

Choose providers, join keys, and quality gates before a waterfall.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Every B2B go-to-market team needs enrichment. No single provider covers
everything, and the stack you choose determines your data quality, cost
structure, and operational complexity for years.

This method walks through provider selection, waterfall architecture design,
build-vs-buy decisions, and ongoing data hygiene. The output is a complete
enrichment architecture tailored to the user's ICP, budget, and volume.

### Phase 1: Intake

Ask the user:
1. Target segment (SMB, mid-market, enterprise, or all)?
2. Primary geography (US, EU, APAC, global)?
3. Monthly enrichment volume?
4. What data points are critical? (email, phone, firmographics, tech stack, intent)
5. Existing tools? (CRM, sequencer, Clay, etc.)

### Phase 2: Provider Selection

| Provider | Best For | Email Coverage | Phone Coverage | Firmographics | Cost Profile | Notes |
|---|---|---|---|---|---|---|
| Apollo | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| ZoomInfo | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Clay | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Clearbit (HubSpot) | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| People Data Labs | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Cognism | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Lusha | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Hunter | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Findymail | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |
| Prospeo | Evaluate for the target segment | Measure | Measure | Verify fields | Check current quote | Review terms and data rights |

### Phase 3: Architecture Design

Stack by stage:

**Startup / <$2M ARR, <5K contacts/month:**
- Apollo (all-in-one: data + sequencing) = $59-99/month
- Add verification service = $50/month
- Total: $150/month

**Growth / $2-10M ARR, 5-30K contacts/month:**
- Clay ($149-800/mo) + Apollo data + 1-2 fallback providers
- Waterfall: LeadMagic Email Finder → Apollo → Hunter → verification
- Add CRM integration for automated enrichment
- Total: $800-1,800/month

**Enterprise / $10M+ ARR, 30K+ contacts/month:**
- ZoomInfo for firmographics + org charts
- Clay for multi-source orchestration and workflow
- Waterfall: ZoomInfo → LeadMagic → PDL → Cognism → Claygent

### Phase 4: Build vs Buy

| Factor | Buy (SaaS platform) | Build (API-first) |
|---|---|---|
| Setup time | Hours to days | Weeks |
| Monthly cost | $150-1,800 | $500-3,000+ (engineering) |
| Flexibility | Limited to platform capabilities | Unlimited |
| Maintenance | Platform handles | Your team handles |
| Best for | <30K contacts/month, standard workflows | >30K contacts/month, custom pipelines |

Hybrid pattern: Clay for workflow + n8n/API pipeline for high-volume or
custom enrichment. Clay handles the ad-hoc and mid-volume; API handles
the scale.

### Phase 5: Data Hygiene Cadence

| Activity | Frequency |
|---|---|
| Email verification | Every 90 days (or before each campaign) |
| Firmographic refresh | Quarterly |
| Technographic snapshot | Monthly |
| CRM deduplication | Weekly |
| Full enrichment audit | Quarterly |

**Where it fails**

- Single-provider lock-in.
- Over-buying for the stage.
- No verification in the architecture.
- Ignoring data decay.
- Platform as system of record.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-enrichment]]
- [[waterfall-enrichment]]
- [[clay-automation]]
- [[api-enrichment]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-enrichment]]
- [[waterfall-enrichment]]
- [[clay-automation]]
- [[api-enrichment]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[api-enrichment]]
- [[clay-toolkit]]
- [[lead-enrichment]]
