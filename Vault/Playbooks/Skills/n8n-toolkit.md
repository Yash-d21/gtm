---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/n8n-toolkit.md`

# n8n-toolkit

Flow catalog for inbound, outbound, signals, and CRM.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

n8n is the orchestration layer for GTM when Clay's spreadsheet model or a
single MCP agent isn't enough — multi-branch routing, custom APIs, queue
pause/resume, and cross-tool pipelines with real error recovery. The mistake:
copying a generic "webhook → API → CRM" template without motion-specific
logic, idempotency, or human gates before sends.

This method is the n8n implementation anchor: **which flows to build** by GTM
motion, **how to build them** node-by-node, and **how MCP fits** (agents
draft/research; n8n executes with guardrails). Load `n8n-automation` for
when to choose n8n vs Clay; load `mcp-setup` for agent-side MCP config.

**Where it fails**

- n8n as spreadsheet.
- Unauthenticated webhooks.
- No idempotency.
- Agent auto-sends via n8n.
- One giant workflow.
- Silent failures.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[n8n]]
- [[n8n-automation]]
- [[mcp-setup]]
- [[clay-toolkit]]
- [[clay-loops-toolkit]]
- [[ai-prompts-toolkit]]
- [[crm-integration]]
- [[reply-handling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[n8n]]
- [[n8n-automation]]
- [[mcp-setup]]
- [[clay-toolkit]]
- [[clay-loops-toolkit]]
- [[ai-prompts-toolkit]]
- [[crm-integration]]
- [[reply-handling]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[clay-loops-toolkit]]
- [[clay-toolkit]]
- [[crm-toolkit]]
- [[mcp-setup]]
- [[n8n-automation]]
