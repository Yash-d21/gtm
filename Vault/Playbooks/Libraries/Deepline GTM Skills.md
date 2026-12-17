---
tags:
  - gtm-engineering
  - library
status: seed
company: Aero
date: 2026-12-14
---

`Vault/Playbooks/Libraries/Deepline GTM Skills.md`

[[Home]]

# Deepline GTM Skills

Company: [[Aero]]. Product: [[Deepline]]. Repo: [getaero-io/gtm-eng-skills](https://github.com/getaero-io/gtm-eng-skills). License: MIT.

Ten skills that run GTM workflows as CLI commands instead of as a [[Clay]] table. [[Deepline]] orchestrates 40+ providers (the README names Apollo, Crustdata, PDL, Hunter, [[LeadMagic]], Dropleads, Apify, and others) with cost-aware routing. Spend on enrichment asks for approval before an expensive run.

This is the code version of the [[Enrichment Waterfall]] on the [[GTM Engineering Pipeline]]. `clay-to-deepline` is the migration path off Clay. `deepline-gtm` is the router.

## Skills

| Skill | Use |
|---|---|
| `deepline-gtm` | Route prospecting, enrichment, qualification, outbound |
| `deepline-quickstart` | First demo recipe |
| `build-tam` | Accounts and contacts from ICP filters |
| `portfolio-prospecting` | Investor or accelerator portfolio, then contacts |
| `linkedin-url-lookup` | LinkedIn URL with identity checks |
| `niche-signal-discovery` | Signals that separate closed-won from closed-lost |
| `clay-to-deepline` | Clay table export to a local script |
| `workflow-hello-world` | Cron or webhook workflow |
| `deepline-feedback` | Bug report back to Deepline |

A warm-intro scoring package sits beside the methods and is not one of them. Draft workflows exist for inbound qualification and are marked experimental.

Rows that made the engineering list: [[Skill Catalog]]. Format: [[Agent Skills]].

## Connected Nodes

### Out

- [[Home]]
- [[Aero]]
- [[Deepline]]
- [[Clay]]
- [[LeadMagic]]
- [[Enrichment Waterfall]]
- [[GTM Engineering Pipeline]]
- [[Skill Catalog]]
- [[Agent Skills]]

### In

- [[Home]]
- [[Enrichment Waterfall]]
- [[Skill Catalog]]
- [[Deepline]]
- [[Aero]]
- [[build-tam]]
- [[clay-to-deepline]]
- [[deepline-gtm]]
- [[linkedin-url-lookup]]
- [[niche-signal-discovery]]
