---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/list-building.md`

# list-building

Turn an ICP into a qualified account and contact list.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

A qualified prospect list is the foundation of every outbound motion. Build
it wrong and everything downstream fails — enrichment misses, verification
flags half the list, and reps waste time on accounts that were never going
to buy.

This method covers building clean, qualified lists from multiple sources,
applying ICP filters early (before expensive enrichment), and maintaining
list hygiene. The core principle: qualify first, enrich deep later. Filtering
out non-fits before running enrichment cuts costs by 30-40%.

### Phase 1: Source Selection

Choose sources based on the target segment:

| Source | Best For | Data Quality |
|---|---|---|
| LinkedIn Sales Nav | B2B, any industry | High — verified profiles |
| Apollo Search | US B2B, all sizes | High — 270M+ contacts |
| Claygent web search | Founders, execs, niche | Medium — web-sourced |
| Google Maps scrape | Local SMB | Medium — needs enrichment |
| Conference speaker lists | Industry leaders | Very high — curated |
| Crunchbase | Funded startups | High — funding-verified |
| GitHub | Dev tools, tech | High — public activity |
| Job boards (Lever, Greenhouse) | Growing companies | High — active hiring signal |

### Phase 2: Company-Level Enrichment

Before finding contacts, enrich company data:

1. Import domains into Clay
2. Run company enrichment (Clay native or Clearbit)
3. Apply ICP filters: company size, industry, geography, funding stage
4. Only companies passing ICP filters proceed to contact finding

This gate typically removes 40-60% of the initial list — those credits
are saved on contact enrichment.

### Phase 3: Contact Discovery

For qualified companies, find relevant contacts:

1. Define target titles and seniority
2. Run people search (Apollo, Clay People, or LeadMagic People Search)
3. Filter by title match and seniority
4. Target 2-5 contacts per account for multi-threading

### Phase 4: List Quality Scorecard

Grade every list across 8 dimensions before uploading to a sequencer:

| Dimension | Pass Criteria |
|---|---|
| Domain validity | All domains resolve |
| ICP fit | 80%+ match defined ICP |
| Title relevance | 70%+ match target titles |
| Email coverage | 85%+ have verified email |
| Email verification | 98%+ verified valid |
| Duplicate rate | Under 3% |
| Geographic fit | 90%+ in target regions |
| Company size fit | 80%+ in target range |

Lists scoring below 70% across dimensions should be reworked before sending.

**Where it fails**

- Enriching before filtering.
- One giant table.
- No list quality baseline.
- Stale data acceptance.
- Single-source dependency.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[icp-scoring]]
- [[lead-finding]]
- [[lead-enrichment]]
- [[clay-automation]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[icp-scoring]]
- [[lead-finding]]
- [[lead-enrichment]]
- [[clay-automation]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[clay-automation]]
- [[cold-calling]]
- [[contact-verification]]
- [[email-finding]]
- [[funding-signal-play]]
- [[icp-scoring]]
- [[lead-finding]]
- [[sales-navigator-prospecting]]
