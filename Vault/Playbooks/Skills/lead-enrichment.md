---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/lead-enrichment.md`

# lead-enrichment

Schema, confidence thresholds, and a CRM-ready row.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

The most common lead enrichment failure is sending every record to every provider — paying 3x the necessary cost while introducing conflicting data that requires manual reconciliation. The non-obvious rule of enrichment is the waterfall pattern: sequence providers from cheapest to most expensive, and from broadest coverage to most specialized, with each provider only firing when the previous one returned empty or low-confidence results. This approach maximizes coverage while minimizing cost per enriched record.

This method provides a complete waterfall enrichment methodology that chains multiple data providers in a cost-optimized sequence. It specifies separate enrichment strategies for company data (firmographics, technographics, funding, revenue) and person data (contact details, job history, social profiles), with domain-based matching as the primary join key. Confidence thresholds determine when a record is "good enough" versus when it needs the next provider in the waterfall.

The deliverables include a Waterfall Configuration (provider sequence with trigger conditions), a Company Enrichment Table schema, a Person Enrichment Table schema, Confidence Threshold Rules for data quality gating, and a Normalization Protocol for reconciling conflicting data across providers. The methodology draws from DAMA-DMBOK data-quality dimensions and Ziellab's 3-waterfall architecture for production-grade enrichment pipelines.

### Phase 1: Intake

Ask all questions at once:

1. Provide the lead list to enrich. What fields are already populated? What fields are missing?
2. What enrichment providers do you have access to? (Apollo, ZoomInfo, People Data Labs, Clearbit, Cognism, Lusha, Clay, LeadMagic, other.)
3. What is your budget per enriched record? (This determines how many waterfall layers to use.)
4. What enrichment fields are required vs nice-to-have? (Company: employees, revenue, industry, tech stack, funding. Person: email, phone, title, LinkedIn, seniority.)
5. Are you enriching companies, people, or both?
6. What is your target data quality threshold? (What confidence level is "good enough" for your use case?)

### Phase 2: Research

**Provider Coverage Analysis:** Compare candidate providers on an authorized, representative sample. Record missing fields, match quality, freshness, cost per usable result, contractual data rights, and regional processing requirements. Vendor positioning is not proof of accuracy or legal compliance. LeadMagic publishes this method; evaluate it using the same criteria as other providers.

**Field Prioritization:** Not all fields are equally important. Prioritize enrichment by field criticality:
- Tier 1 (Must have for any outreach): Company name, domain, employee count, industry. Person: name, title, email.
- Tier 2 (Important for qualification): Revenue, tech stack, funding data, LinkedIn URL, phone.
- Tier 3 (Nice to have for personalization): Job history, education, skills, social profiles, news mentions.

### Phase 3: Execution

**Step 1: Schema Design**

Design separate Company and Person tables. Match on domain, not company name (names vary across providers; domains are stable).

**Company Table Schema:**
| Field | Type | Required | Source Priority |
|-------|------|----------|-----------------|
| company_domain | text | Yes | Input data |
| company_name | text | Yes | Normalized from input |
| company_legal_name | text | No | Provider data |
| employee_count | integer | Tier 1 | Provider waterfall |
| employee_count_range | text | Tier 1 | Provider waterfall |
| revenue | integer | Tier 2 | Provider waterfall |
| revenue_range | text | Tier 2 | Provider waterfall |
| industry | text | Tier 1 | Provider waterfall (standardized) |
| sub_industry | text | No | Provider waterfall |

### Phase 4: Delivery

Deliver the enriched data as two structured tables (Company and Person) with:
1. Complete schema documentation
2. Waterfall configuration that produced the data
3. Per-record confidence scores and source attribution
4. Normalization log showing how conflicts were resolved
5. Quality gate pass/fail report
6. Cost breakdown: total cost, cost per record, cost by provider

**Where it fails**

- Sending every record to every provider.
- Matching on company name instead of domain.
- Confidence scores that are opaque or arbitrary.
- Normalization that loses information.
- Ignoring data freshness.
- Same-waferfall for companies and people.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-finding]]
- [[email-finding]]
- [[contact-verification]]
- [[data-enrichment-strategy]]
- [[waterfall-enrichment]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-finding]]
- [[email-finding]]
- [[contact-verification]]
- [[data-enrichment-strategy]]
- [[waterfall-enrichment]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[clay-automation]]
- [[cold-email-strategy]]
- [[contact-verification]]
- [[data-enrichment-strategy]]
- [[email-finding]]
- [[lead-finding]]
- [[list-building]]
- [[rb2b-outbound-triggers]]
- [[signal-scoring]]
- [[social-intent-monitoring]]
- [[waterfall-enrichment]]
- [[website-visitor-identification]]
