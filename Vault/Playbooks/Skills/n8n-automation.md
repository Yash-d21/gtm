---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/n8n-automation.md`

# n8n-automation

Workflows Clay should not own.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Clay handles enrichment workflows well. n8n handles everything else — custom
pipelines, multi-step automation with proper error handling and retry logic,
and integrations Clay does not support. Use n8n when you need a queue you can
pause, error recovery that does not lose data, and integrations across tools
that Clay cannot reach.

**Implementation detail:** Load `n8n-toolkit` for flow blueprints (inbound,
outbound, signals, MCP triggers), node patterns, and production deployment.
This method covers *when* to use n8n; the toolkit covers *how* to build.

**Playbook index:** `references/automation-playbook-index.md` — all 38 automation + tool + gtm-ops playbooks.

**Strategy first:** `references/gtm-automation-expert-playbook.md` (Jen Igartua — Pattern 30) before flow build.

### Phase 1: Workflow Design

Map the complete pipeline:

### Phase 2: Implementation Patterns

- **HTTP Request nodes** for enrichment API calls
- **Error handling**: retry with exponential backoff (3 attempts, 1s/5s/25s)
- **Split In Batches node** for processing large lists
- **Queue mode**: pause and resume when something looks wrong
- **Webhook triggers** for real-time form-fill processing

### Phase 3: Common GTM Workflows

Full node-level specs in `n8n-toolkit` → `references/gtm-flow-catalog.md`:

| Flow ID | Motion | Summary |
|---|---|---|
| INB-01 | Inbound | Form → enrich → score → route (<60s) |
| OUT-01 | Outbound | Batch enrich → CRM (5K in 2–4h) |
| OUT-02 | Outbound | Clay/n8n → sequencer (human gate) |
| SIG-01–04 | Signal | Funding, job change, hiring, stale opp |
| LIF-03 | Lifecycle | Reply webhook → classify → route |
| MCP-01 | Agent | Approved batch jobs via webhook |

**n8n vs Clay vs MCP:** See decision matrix in `n8n-toolkit`. Agents (MCP)
research and draft; n8n executes deterministic pipelines.

**Where it fails**

- No error handling.
- Sequential processing for large batches.
- No queue.
- Credentials in workflow.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[n8n]]
- [[n8n-toolkit]]
- [[clay-automation]]
- [[mcp-setup]]
- [[api-enrichment]]
- [[crm-integration]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[n8n]]
- [[n8n-toolkit]]
- [[clay-automation]]
- [[mcp-setup]]
- [[api-enrichment]]
- [[crm-integration]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[clay-automation]]
- [[gtm-role-descriptions]]
- [[hiring-by-role]]
- [[leadmagic-toolkit]]
- [[n8n-toolkit]]
- [[revops-tech-stack]]
