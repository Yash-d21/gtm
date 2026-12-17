---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/ai-prompts-toolkit.md`

# ai-prompts-toolkit

Claygent and scoring prompt specs.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Generic AI prompts produce generic GTM output — invented personalization,
pattern-guessed emails, and hallucinated metrics. GTM prompts need **constraints**:
source URLs, word limits, banned claims, ICP context, and explicit failure
behavior when data is missing.

This method is the GTM prompt library: copy-paste prompts for Claygent, Clay AI
columns, n8n LLM nodes, and Cursor agents — plus **prompt loops** that iterate
research → draft → score → revise until quality gates pass.

**Where it fails**

- "Find their email" Claygent prompts.
- Unbounded revise loops.
- No quality scorer between steps.
- Prompt without suppression context.
- One prompt does everything.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[clay-toolkit]]
- [[clay-loops-toolkit]]
- [[clay-automation]]
- [[cold-email-copywriting]]
- [[reply-handling]]
- [[signal-scoring]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Clay]]
- [[clay-toolkit]]
- [[clay-loops-toolkit]]
- [[clay-automation]]
- [[cold-email-copywriting]]
- [[reply-handling]]
- [[signal-scoring]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[clay-automation]]
- [[clay-loops-toolkit]]
- [[clay-toolkit]]
- [[n8n-toolkit]]
