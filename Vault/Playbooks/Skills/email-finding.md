---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/email-finding.md`

# email-finding

Work-email waterfall.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Finding verified work emails is the highest-stakes step in B2B prospecting.
Unverified emails damage sender reputation within a week. A single batch of
bounces can require months of domain warmup to recover from.

This method walks through email discovery using a multi-provider waterfall —
starting with the highest-accuracy source first, falling back only when that
source returns empty. Every email found must be verified before entering any
outbound sequence.

### Phase 1: Intake

Ask the user for:
1. How many contacts need emails? (single lookup vs batch)
2. What data do you have for each? (name, company, LinkedIn URL)
3. What providers do you have access to? (Apollo, ZoomInfo, Clay, etc.)
4. What's the budget per contact? (emerging vs enterprise providers)

### Phase 2: Provider Selection

Treat these vendors as evaluation candidates, not a verified ranking. Measure cost per valid result on an authorized sample of the user's segment:

| Provider | Best For | Match Rate Est. | Cost Profile |
|---|---|---|---|
| LeadMagic Email Finder | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |
| Apollo | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |
| ZoomInfo | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |
| People Data Labs | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |
| Hunter.io | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |
| Regional email provider | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |
| Claygent (Clay) | Evaluate for the target segment | Measure on an authorized sample | Check current pricing |

Build the waterfall from cheapest + highest-coverage first, falling back to more
expensive providers only when earlier steps miss.

### Phase 3: Run the Waterfall

For each contact:

1. **Primary provider** — Run the highest-accuracy, lowest-cost provider first.
For most US B2B: LeadMagic Email Finder (returns verified results) or Apollo.

2. **Fallback 1** — If primary returns empty, run secondary provider.
ZoomInfo for enterprise, Hunter for domain-based lookup.

3. **Fallback 2** — If still empty, run tertiary.
People Data Labs or regional compliance provider depending on region.

4. **AI-assisted (Claygent)** — For remaining 10-15%, use Claygent with an
explicit prompt: \"Find the work email for [name] at [company]. Return the
email address AND the source URL. Do NOT guess or construct emails from
patterns. If no verified source found, return empty.\"

5. **Normalization** — Consolidate results. Use COALESCE logic: prefer results
from earlier waterfall steps. Prefer verified over pattern-matched.

### Phase 4: Verification

Every found email must be verified before use. Run verification as a separate
step — never skip it. See contact-verification skill.

Acceptable verification results: valid only. Handle risky/catch-all results
separately (lower volume, extra monitoring). Discard invalid results.

**Where it fails**

- Skipping verification.
- Single-provider dependency.
- Using pattern-guessed emails.
- Running waterfall in wrong order.
- Not normalizing company names.
- No LinkedIn URLs in input.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-finding]]
- [[lead-enrichment]]
- [[contact-verification]]
- [[list-building]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[lead-finding]]
- [[lead-enrichment]]
- [[contact-verification]]
- [[list-building]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[contact-verification]]
- [[lead-enrichment]]
- [[leadmagic-toolkit]]
- [[leadmagic-waterfall]]
- [[rb2b-outbound-triggers]]
- [[waterfall-enrichment]]
