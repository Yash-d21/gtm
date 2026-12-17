---
tags:
  - gtm-engineering
  - tech-stack
status: seed
company: Clay
date: 2026-12-14
---

`Vault/Tech-Stack/Clay.md`

[[Home]]

# Clay

Clay is the spreadsheet where enrichment, scoring, and routing happen. In this vault it is the default workbench for the [[GTM Engineering Pipeline]].

The [[clay-automation]] method is blunt about the failure mode: used badly, Clay is a credit-burning machine. Used in order, it is the place fit, waterfall, and the [[Sending Gate]] become columns.

## Table shape

- Company table: one row per domain. Firmographics and tech, enriched once.
- Person table: one row per contact. Joins to the company on domain.
- Waterfall columns: the [[Enrichment Waterfall]].
- Formula columns: the merge of several providers, and the ready-to-send flag.
- Claygent: web research with a source URL required, and a ban on guessing emails. Last resort, not the first column.

[[Eric Nowoslawski]]’s crawl-walk-run is the rollout the LeadMagic skill cites: manual, then a reviewed prompt on the first 50 rows, then automation into [[Instantly]] or [[Smartlead]].

## What pushes where

[[n8n]] takes the jobs Clay should not own: long waits, odd APIs, error recovery. The CRM ([[HubSpot]], [[Salesforce]], [[Attio]]) holds the record after a verified push. [[Clay Engineer]] is the end-to-end build skill. [[Deepline]] is the path that turns the same table into code.

Column-level skills are indexed on [[Skill Catalog]].

## Connected Nodes

### Out

- [[Home]]
- [[GTM Engineering Pipeline]]
- [[clay-automation]]
- [[Sending Gate]]
- [[Enrichment Waterfall]]
- [[Eric Nowoslawski]]
- [[Instantly]]
- [[Smartlead]]
- [[n8n]]
- [[HubSpot]]
- [[Salesforce]]
- [[Attio]]
- [[Clay Engineer]]
- [[Deepline]]
- [[Skill Catalog]]

### In

- [[Home]]
- [[Clay GTM]]
- [[Daxko]]
- [[Verkada EMEA]]
- [[Eric Nowoslawski]]
- [[Jen Igartua]]
- [[Jordan Crawford]]
- [[Varun Anand]]
- [[Agent Skills]]
- [[Enrichment Waterfall]]
- [[GTM Engineering Pipeline]]
- [[Outbound Economics]]
- [[Pain Qualified Segments]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[Attio]]
- [[Deepline]]
- [[HubSpot]]
- [[Instantly]]
- [[n8n]]
- [[Salesforce]]
- [[Smartlead]]
- [[Eric on camera]]
- [[What the videos said]]
- [[LeadMagic]]
- [[Afeez GTM Engineering Skills]]
- [[Agent GTM Skills]]
- [[Clay Engineer]]
- [[Deepline GTM Skills]]
- [[LeadMagic gtm-skills]]
- [[martechs GTM Skills]]
- [[Sahin GTM Skills]]
- [[ai-copy-columns]]
- [[ai-prompts-toolkit]]
- [[clay-automation]]
- [[clay-engineer]]
- [[clay-loops-toolkit]]
- [[clay-playbooks]]
- [[clay-table-design]]
- [[clay-to-deepline]]
- [[clay-toolkit]]
- [[gtm-engineering]]
- [[gtm-infra]]
- [[leadmagic-integrations]]
