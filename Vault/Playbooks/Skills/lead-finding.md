---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/lead-finding.md`

# lead-finding

Find the decision-makers on those accounts.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

The most common lead-finding mistake is relying on a single source — usually a B2B database like Apollo or ZoomInfo — and accepting whatever it returns as the universe of addressable accounts. Single-source lead discovery produces lists with systematic gaps: entire categories of companies that don't appear in one database but dominate another. The non-obvious rule is that high-quality lead discovery requires multiple, complementary sources, each with its own coverage bias, used in combination to triangulate the full universe of ICP-matching companies.

This method provides a multi-source lead discovery methodology spanning eight source categories: B2B contact databases (Apollo, Sales Navigator), professional networks (LinkedIn Sales Navigator advanced search), code repositories and technical communities (GitHub, Stack Overflow, DevPost), funding and company databases (Crunchbase, PitchBook, Tracxn), job boards (LinkedIn Jobs, Indeed, Wellfound), conference and event lists (event sponsor/exhibitor lists, speaker rosters), industry directories and associations, and vertical-specific sources (G2/Capterra for SaaS, BuiltWith for technographics, SaaStr/Product Hunt for early-stage).

For each source, the skill provides search templates, data extraction patterns, and guidance on which sources are most productive for specific verticals (SaaS, fintech, healthcare, manufacturing, e-commerce, professional services). The output is a deduplicated, prioritized lead list with source provenance, ready for enrichment and scoring.

### Phase 1: Intake

Ask all questions at once:

1. What is your ICP definition? (Industries, company size range in employees, revenue range, geography, any technographic requirements.)
2. What are the 2-4 target personas you need to find at each company? (Job titles, department, seniority level.)
3. What lead sources have you used before, and what were the results? (Coverage, quality, conversion rates.)
4. What is your target list size? (How many unique companies do you want to find?)
5. Do you have access to: Apollo, LinkedIn Sales Navigator, Crunchbase, or equivalent tools?
6. What is your target industry? (This determines which vertical-specific sources to prioritize.)
7. Are there any companies or types of companies you explicitly want to exclude?

### Phase 2: Research

**Source Prioritization by Vertical:** Different verticals have different source strengths. Prioritize sources based on the target industry:

**SaaS / Technology:**
- Primary: LinkedIn Sales Navigator (company search by industry + tech stack), Apollo (CSV export with tech filters), Crunchbase (funding + category), GitHub (open-source contributors and enterprise users), BuiltWith (technology stack detection)
- Secondary: G2/Capterra (reviewing companies — they're evaluating your category), Product Hunt (early-stage companies launching products), job boards (hiring signals)
- Tertiary: Conference lists (SaaStr, SaaSter, TechCrunch Disrupt), industry directories

**Fintech / Financial Services:**
- Primary: Crunchbase/PitchBook (funding data), LinkedIn Sales Navigator (industry + company size), regulatory filings (SEC EDGAR for public companies)
- Secondary: Job boards (compliance, engineering hires), conference lists (Money20/20, Finovate)
- Tertiary: Industry associations, partner directories (Plaid, Stripe ecosystem)

**Healthcare / HealthTech:**
- Primary: LinkedIn Sales Navigator, Crunchbase (healthcare category), FDA/regulatory databases, hospital/health system directories
- Secondary: Conference lists (HIMSS, HLTH, JPMorgan Healthcare), job boards
- Tertiary: Industry associations, academic medical center lists

**Manufacturing / Industrial:**

### Phase 3: Execution

Execute multi-source discovery following this sequence:

**Step 1: B2B Database Export (Apollo or equivalent)**

If you have Apollo access:
- Use the Company Search with ICP filters (industry, employee count, revenue, location, technologies)
- Export the full result set as CSV
- Note: Apollo has coverage biases — it tends to overrepresent US-based, funded, tech-forward companies. This is your starting point, not your complete list.

Apollo search template per persona:
- Title: [Persona title variants, comma-separated]
- Company Industry: [Target industries]
- Company Size: [Min]-[Max] employees
- Company Location: [Target geography]
- Seniority: [Director, VP, C-level as applicable]

**Step 2: LinkedIn Sales Navigator Advanced Search**

Sales Navigator provides company and people search with filters not available in regular LinkedIn:

### Phase 4: Delivery

Deliver a structured lead list with:
1. Company name (normalized)
2. Domain
3. Industry
4. Employee count (range)
5. Revenue (range if available)
6. Location (HQ city/state/country)
7. Source provenance (which sources found this company)
8. Source count (number of sources)
9. Key contacts found (name, title, LinkedIn URL if available)
10. Prioritization tier
11. Notes (funding events, hiring signals, conference participation)

Also deliver a Source Performance Summary showing how many unique companies each source contributed (accounting for overlap) and recommendations for which sources to prioritize in future lead-finding cycles.

**Where it fails**

- Single-source dependency.
- Using the same search criteria across all sources.
- Finding companies but not contacts.
- Accepting database coverage as reality.
- Skipping source provenance tracking.
- Prioritizing volume over quality.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[gtm-context]]
- [[icp-scoring]]
- [[lead-enrichment]]
- [[list-building]]
- [[signal-scoring]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[gtm-context]]
- [[icp-scoring]]
- [[lead-enrichment]]
- [[list-building]]
- [[signal-scoring]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[email-finding]]
- [[icp-scoring]]
- [[lead-enrichment]]
- [[list-building]]
- [[sales-navigator-prospecting]]
