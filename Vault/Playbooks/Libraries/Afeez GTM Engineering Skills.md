---
tags:
  - gtm-engineering
  - library
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/Libraries/Afeez GTM Engineering Skills.md`

[[Home]]

# Afeez GTM Engineering Skills

Author: [[Afeez Adebayo]]. Repo: [afeezadebayo/gtm-engineering-skills](https://github.com/afeezadebayo/gtm-engineering-skills). License: CC BY 4.0. Format: one `SKILL.md` per skill, for Claude Code, Codex, and any agent that reads Agent Skills.

Thirteen skills. This is the tightest engineering pack: audit, tables, waterfalls, scoring, signals, copy columns, dedupe, CRM sync, outbound infrastructure, QA, documentation, cost, and reporting. The entry point is `gtm-engineering-audit`.

They implement the [[GTM Engineering Pipeline]] inside [[Clay]]-style tables. The waterfall method is filed on [[Enrichment Waterfall]]. Row QA before send is the [[Sending Gate]].

## The 13 skills

| Skill | Job |
|---|---|
| `gtm-engineering-audit` | Funnel, scorecard, 90-day plan |
| `clay-table-design` | Staged columns: cheap, fast, debuggable |
| `enrichment-waterfalls` | Order providers by cost per valid result |
| `icp-account-scoring` | Fit, timing, tiers, checked on won and lost deals |
| `signal-based-outbound` | Play library, freshness decay, sourced openers |
| `ai-copy-columns` | Rules, fallbacks, and a ban on invented facts |
| `data-deduplication-normalisation` | Match, merge, CRM lookup |
| `crm-sync-routing` | Field map, ownership, routing, suppression |
| `outbound-infrastructure` | Domains, mailboxes, authentication, warmup |
| `gtm-workflow-qa` | Every row against a written spec |
| `gtm-workflow-documentation` | Spec, dictionary, runbook, handover |
| `gtm-cost-control` | Ledger and unit cost per meeting |
| `gtm-reporting` | Source to revenue, by segment, signal, and copy version |

Indexed from this vault’s engineering list: [[Skill Catalog]]. How the files load: [[Agent Skills]].

## Connected Nodes

### Out

- [[Home]]
- [[Afeez Adebayo]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[Enrichment Waterfall]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[Agent Skills]]

### In

- [[Home]]
- [[Afeez Adebayo]]
- [[Enrichment Waterfall]]
- [[Skill Catalog]]
- [[ai-copy-columns]]
- [[clay-table-design]]
- [[crm-sync-routing]]
- [[data-deduplication-normalisation]]
- [[enrichment-waterfalls]]
- [[gtm-cost-control]]
- [[gtm-engineering-audit]]
- [[gtm-reporting]]
- [[gtm-workflow-documentation]]
- [[gtm-workflow-qa]]
- [[signal-based-outbound]]
