---
tags:
  - gtm-engineering
  - skill
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/Skills/clay-engineer.md`

# clay-engineer

Build the full Clay workflow from a list, an ICP, and a destination.

**Library:** [[Clay Engineer]]

## How it does it

Inputs the skill asks for before it builds: a list source, an ICP with concrete qualify and disqualify examples, and a destination.

Rules from the skill file:

1. Gates before credits. Free checks, then cheap enrichment, then expensive enrichment, then export.
2. A Ready to Send formula column before any export. The send step has one condition.
3. Merge multiple sources for the same field into one formula column. Downstream steps read that column only.
4. ICP qualification on the live site runs before paid contact enrichment.
5. Formulas do string work. Claygent does language, judgment, and web research.
6. Ask when segment structure, CRM properties, or copy variables are unclear.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[Clay Engineer]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[Sending Gate]]
- [[Enrichment Waterfall]]
- [[Instantly]]
- [[HubSpot]]
- [[Salesforce]]

## Connected Nodes

### Out

- [[Clay Engineer]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[Sending Gate]]
- [[Enrichment Waterfall]]
- [[Instantly]]
- [[HubSpot]]
- [[Salesforce]]

### In

- [[Skill Catalog]]
