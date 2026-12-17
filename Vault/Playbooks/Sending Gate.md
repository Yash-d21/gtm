---
tags:
  - gtm-engineering
  - playbook
  - deliverability
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/Sending Gate.md`

[[Home]]

# Sending Gate

The last check before a row can leave [[Clay]] for [[Instantly]], [[Smartlead]], HeyReach, or a CRM create. It comes after the [[Enrichment Waterfall]] on the [[GTM Engineering Pipeline]].

## The column

[[Clay Engineer]] requires a formula column, often “Ready to Send.” Every condition lives there: ICP pass, verified email, required personalization present, suppression clear. The export step has one condition: run if that column is true.

Do not hide those conditions inside the sequencer step. You need to see the failing rows before anything irreversible runs.

## Email status

Catch-all, risky, and invalid do not share a default with valid. The status table is on [[Enrichment Waterfall]]. [[Pat Spielmann]]’s verify-before-send rule is the one the [[LeadMagic]] automation index points at before enrollment.

## Infrastructure the gate assumes

- Sending domains separate from the primary domain
- SPF, DKIM, DMARC
- Warmed mailboxes and a volume ramp
- A bounce and complaint stop rule

[[Eric Nowoslawski]]’s crawl-walk-run keeps this manual until the first reviewed batch looks right. [[Instantly Skills]] will not launch from a cold domain and will not skip verification. [[Omobamidele GTM Engineering Skills]] puts the same checks in `campaign-qa-preflight` and `warmup-and-rotation`.

## Human approval

Draft the campaign. Show lead count, sequence, daily ramp, and sending domains. Launch only after a person confirms. [[Instantly Skills]] treats that confirm as non-optional.

## Connected Nodes

### Out

- [[Home]]
- [[Clay]]
- [[Instantly]]
- [[Smartlead]]
- [[Enrichment Waterfall]]
- [[GTM Engineering Pipeline]]
- [[Clay Engineer]]
- [[Pat Spielmann]]
- [[LeadMagic]]
- [[Eric Nowoslawski]]
- [[Instantly Skills]]
- [[Omobamidele GTM Engineering Skills]]

### In

- [[Home]]
- [[Authentic]]
- [[Daxko]]
- [[IREV]]
- [[Verkada EMEA]]
- [[Eric Nowoslawski]]
- [[Mo Bamidele]]
- [[Pat Spielmann]]
- [[Enrichment Waterfall]]
- [[GTM Engineering Pipeline]]
- [[Outbound Economics]]
- [[Personalisation]]
- [[Skill Catalog]]
- [[Clay]]
- [[HubSpot]]
- [[Instantly]]
- [[n8n]]
- [[Salesforce]]
- [[Smartlead]]
- [[LeadMagic]]
- [[Afeez GTM Engineering Skills]]
- [[Clay Engineer]]
- [[Instantly Skills]]
- [[Omobamidele GTM Engineering Skills]]
- [[agent-guardrails]]
- [[ai-copy-columns]]
- [[ai-sdr-setup]]
- [[campaign-qa-preflight]]
- [[clay-engineer]]
- [[cold-email-copywriting]]
- [[cold-email-strategy]]
- [[contact-verification]]
- [[crm-sync-routing]]
- [[domain-infrastructure]]
- [[email-deliverability]]
- [[email-gateway-detection]]
- [[gtm-workflow-qa]]
- [[inbox-setup]]
- [[instantly-gtm]]
- [[instantly-sequences]]
- [[reply-handling]]
- [[sending-platforms]]
- [[smartlead-workflows]]
- [[warmup-and-rotation]]
