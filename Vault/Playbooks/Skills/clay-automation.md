---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/clay-automation.md`

# clay-automation

When and how to roll Clay out.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Clay is the orchestration layer where enrichment, scoring, and routing converge.
Used correctly, it's a GTM multiplier. Used incorrectly, it's a credit-burning
machine producing data nobody trusts.

This method covers **when and how to roll out** Clay automation — data quality,
table separation, rollout phases, and n8n handoff.

**Playbook index:** `references/automation-playbook-index.md` — all 38 automation + tool + gtm-ops playbooks.

**Automation strategy (before tool config):** Jen Igartua (Go Nimbly) — data before AI,
maturity levels 0–4, human+machine division. Canonical → `references/gtm-automation-expert-playbook.md`
(Pattern 30). Outbound copy/infra → Eric Nowoslawski / Pat Spielmann / Justin Michael — not this method.

**Tool implementation**
(table columns, LeadMagic waterfalls, loops) lives in `tools/`:
- `clay-toolkit` (`tools/clay-toolkit`) — tables and waterfalls
- `clay-loops-toolkit` (`tools/clay-loops-toolkit`) — signal loops

### Phase 1: Table Architecture

**Rule: separate company and person tables.**

Company table: one row per domain. Enriches firmographics, tech stack,
company-level qualification once.

Person table: one row per contact. References company data via domain
lookup. Enriches email, phone, LinkedIn, role-level qualification.

This separation prevents credit waste from re-enriching the same company
data across every contact row.

### Phase 2: Waterfall Configuration

For each data field, configure a conditional waterfall:

| Field | Primary | Fallback 1 | Fallback 2 |
|---|---|---|---|
| Email | LeadMagic Email Finder | Apollo | Hunter |
| Phone | Apollo | Cognism | ContactOut |
| Company data | Clay native | Apollo Company | Clearbit |

Set conditions: each fallback only fires when the previous step returns
empty or error. Use Clay's conditional logic: "Only run if [previous
column] is blank."

### Phase 3: Claygent Configuration

Claygent is AI-powered web research. Configure prompts explicitly:

**Good prompt:** "Find the work email for [name] at [company]. Search
the company's team page, LinkedIn profile, and press releases. Return
the email AND the source URL. Do NOT guess or construct emails from
patterns. If no verified source, return empty."

**Bad prompt (don't use):** "Find me their email."

Critical rules:
- Always require source URL citation
- Explicitly prohibit pattern-guessing
- Set credit cap per Claygent call (5-10 credits)
- Use only for the 10-15% that structured providers miss

### Phase 4: CRM Push

Push enriched data to CRM with a clay_status property:

| clay_status | Meaning | Action |
|---|---|---|
| pending | In enrichment | Hold — not ready |
| enriched | Enrichment complete | Ready for verification |
| verified | Verified and safe | Can enter sequences |
| exported | Pushed to CRM | Done, archive in Clay |

Only contacts with clay_status = verified enter sequences.

### Phase 5: Credit Optimization

1. **Qualify first, enrich deep later.** Run ICP filters before expensive
contact enrichment. Cuts costs 30-40%.

2. **Credit caps per row.** Set max 5-6 credits per row. If a contact
is that hard to find, they're probably not a good fit.

3. **Native integrations over HTTP API.** Clay's native provider integrations
are rate-limited and credit-billed correctly. HTTP API calls bypass Clay's
cache and often double-charge.

4. **Batch overnight.** Claygent is 15-40s per row. Run large Claygent
batches during off-hours.

**Where it fails**

- One giant table.
- Enriching before filtering.
- Claygent guessing emails.
- Two-way CRM sync.
- Clay as permanent storage.
- No credit caps.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[Clay]]
- [[clay-toolkit]]
- [[clay-loops-toolkit]]
- [[ai-prompts-toolkit]]
- [[waterfall-enrichment]]
- [[lead-enrichment]]
- [[list-building]]
- [[n8n-automation]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[Clay]]
- [[clay-toolkit]]
- [[clay-loops-toolkit]]
- [[ai-prompts-toolkit]]
- [[waterfall-enrichment]]
- [[lead-enrichment]]
- [[list-building]]
- [[n8n-automation]]

### In

- [[Eric Nowoslawski]]
- [[Jen Igartua]]
- [[GTM Engineering Pipeline]]
- [[Method Index]]
- [[Outbound Economics]]
- [[Skill Catalog]]
- [[Clay]]
- [[ai-prompts-toolkit]]
- [[clay-loops-toolkit]]
- [[clay-toolkit]]
- [[data-enrichment-strategy]]
- [[hiring-agencies]]
- [[leadmagic-integrations]]
- [[leadmagic-toolkit]]
- [[leadmagic-waterfall]]
- [[list-building]]
- [[n8n-automation]]
- [[rb2b-outbound-triggers]]
- [[tool-selection-stack]]
- [[waterfall-enrichment]]
