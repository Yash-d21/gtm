---
tags:
  - gtm-engineering
  - library
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/Libraries/Clay Engineer.md`

[[Home]]

# Clay Engineer

Repo: [mariosworkflows/clay-engineer](https://github.com/mariosworkflows/clay-engineer). One modular skill, not a person profile. The GitHub account is `mariosworkflows`.

It builds a full [[Clay]] workflow from three inputs: a list source (CSV or Clay Find Companies), an ICP, and a destination ([[Instantly]], [[HubSpot]], [[Salesforce]], or a sheet). It asks before it builds.

## Rules this vault keeps

1. Gates before credits. Free checks, then cheap enrichment, then expensive enrichment, then export.
2. A [[Sending Gate]] formula column before any export. One condition on the send step: ready is true.
3. When two providers can fill the same field, merge them into one formula column. Downstream steps read that column only.
4. ICP qualification on the live website runs before paid contact enrichment.
5. A formula does string work. Claygent does language, judgment, and web research.

The phase files cover discovery, list building, qualification, waterfalls, personalization, and export. Waterfall design in this vault: [[Enrichment Waterfall]]. The order of the whole job: [[GTM Engineering Pipeline]].

Listed in [[Skill Catalog]] as `clay-engineer`. Format: [[Agent Skills]].

## Connected Nodes

### Out

- [[Home]]
- [[Clay]]
- [[Instantly]]
- [[HubSpot]]
- [[Salesforce]]
- [[Sending Gate]]
- [[Enrichment Waterfall]]
- [[GTM Engineering Pipeline]]
- [[Skill Catalog]]
- [[Agent Skills]]

### In

- [[Home]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[Clay]]
- [[HubSpot]]
- [[Salesforce]]
- [[clay-engineer]]
