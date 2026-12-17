---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/clay-loops-toolkit.md`

# clay-loops-toolkit

Recurring signal monitors.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Clay Loops are the GTM **tool** for recurring signal automation — funding,
job changes, hiring spikes, stale opps, champion moves. They run on cadence and
fire when source data changes. The mistake: a loop that enriches every row and
routes nothing — an expensive Slack feed.

Every production loop follows **monitor cheap → enrich on signal → LeadMagic
verify → score → route**. LeadMagic is the default email/waterfall provider
in the enrich table (find → verify → person enrich). Load `leadmagic-toolkit`
for API/credit details.

**Not this method:**
- One-time table builds → `clay-toolkit` (`tools/clay-toolkit`)
- Automation process / when to use Clay → `clay-automation` (`automation/`)
- Complex multi-system branching → `n8n-toolkit`

**Where it fails**

- Enrich all rows.
- Skip LeadMagic verify.
- Mixed signals.
- Stale triggers.
- Claygent for email in loops.
- No action routing.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[clay-toolkit]]
- [[ai-prompts-toolkit]]
- [[clay-automation]]
- [[signal-scoring]]
- [[funding-signal-play]]
- [[job-change-play]]
- [[hiring-signal-play]]
- [[n8n-toolkit]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[clay-toolkit]]
- [[ai-prompts-toolkit]]
- [[clay-automation]]
- [[signal-scoring]]
- [[funding-signal-play]]
- [[job-change-play]]
- [[hiring-signal-play]]
- [[n8n-toolkit]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[ai-prompts-toolkit]]
- [[clay-automation]]
- [[clay-toolkit]]
- [[n8n-toolkit]]
