---
tags:
  - gtm-engineering
  - library
status: seed
company: martechs.io
date: 2026-12-14
---

`Vault/Playbooks/Libraries/martechs GTM Skills.md`

[[Home]]

# martechs GTM Skills

Author: [[Uday Kang]], martechs.io. Repo: [automatewithuday/gtm-skills](https://github.com/automatewithuday/gtm-skills). License: MIT. Web catalog: [martechs.io/gtm-skills](https://martechs.io/gtm-skills).

Operator playbooks for cold email. Many skills ship TypeScript scripts. Nothing in the library sends email or creates outreach without a person approving it. Smartlead upload stays in draft until someone presses start in [[Smartlead]].

The enrichment rule that matches this vault: [[Enrichment Waterfall]] via `email-waterfall` (stop at the first verified hit, do not guess patterns). Signal playbooks also exist as [[Clay]] table files and Clay CLI workflows. The author marks those Clay files as written against the action catalog and not yet run in a live workspace.

## Tracks

| Track | What it covers |
|---|---|
| Strategy | Kickoff, ICP intake, offer, campaign ideas, copy |
| Infrastructure | Domains, inboxes, deliverability audit, incident response, email-gateway detection |
| List building | Meta list builder, expander, Prospeo, Blitz, Google Maps, local contacts, waterfall, lookalikes, buying committee |
| Copy and send | Spam-word check, spintax, [[Smartlead]] API, draft upload |
| Iterate | Positive-reply rate, experiments, weekly rhythm |
| Signal playbooks | New role, hiring, funding, ads, pricing page, tech on site, lookalikes, creative ideas |

[[Instantly]] is a destination some of these plays can feed. The shared order of work is the [[GTM Engineering Pipeline]]. Engineering rows from this library are on [[Skill Catalog]]. Format: [[Agent Skills]].

## Connected Nodes

### Out

- [[Home]]
- [[Uday Kang]]
- [[Smartlead]]
- [[Enrichment Waterfall]]
- [[Clay]]
- [[Instantly]]
- [[GTM Engineering Pipeline]]
- [[Skill Catalog]]
- [[Agent Skills]]

### In

- [[Home]]
- [[Uday Kang]]
- [[Enrichment Waterfall]]
- [[Skill Catalog]]
- [[Instantly]]
- [[Smartlead]]
- [[clay-playbooks]]
- [[email-gateway-detection]]
- [[email-waterfall]]
- [[list-expander]]
