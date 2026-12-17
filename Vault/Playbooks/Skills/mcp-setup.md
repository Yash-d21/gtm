---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/mcp-setup.md`

# mcp-setup

Scope agent tools to approved batch jobs.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

MCP turns AI agents into tool-using operators. The risk is that teams connect every tool, expose write access, and then wonder why the agent behaves unpredictably. Good MCP setup is not "give the agent more tools." It is tool curation, permission design, and auditability.

This method configures MCP for GTM workflows where agents research accounts, enrich records, inspect CRM, draft messaging, and route tasks without uncontrolled external side effects.

### Phase 1: Inventory Tool Categories

| Category | Example Tools | Default Permission |
|---|---|---|
| Enrichment | email finder, company enrichment | Read / lookup |
| CRM | accounts, contacts, deals | Read-only first |
| Sequencing | campaign creation, enrollment | Draft-only |
| Analytics | dashboards, event data | Read-only |
| Support | Plain MCP (threads, customers, tenants, help center) | Read + draft replies; confirm before send |

### Phase 2: Define Tool Scope

For each MCP server, document available tools, inputs required, outputs returned, side effects, rate limits, permission level, and human approval requirement. If a tool has side effects, its name and description should make that obvious.

### Phase 3: Configure MCP Client

Typical configuration fields:

Never hardcode API keys in repo files. Use environment variables or the agent platform's secret manager.

**Plain MCP (BYOAI support):** Remote server `https://mcp.plain.com/mcp` — OAuth via
Plain account (same permissions as the user). Tools cover thread search, customer lookup,
help center, draft replies (`addGeneratedReply`), and state changes (assign, label, done)
with human approval before customer-facing sends. Pair with `headless-support` →
`references/byoai-headless-stack.md` when stacking Attio + Plain + agent IDE.

### Phase 4: Add Guardrails

Minimum policies: read-only by default, confirmation before CRM writes, confirmation before sequence enrollment, no autonomous sends, rate limits per tool, audit log for every tool call, and surfaced errors.

### Phase 5: Pair with n8n for Batch Execution

MCP agents should not loop hundreds of enrich or CRM writes in chat. For
approved batch jobs, agents POST to n8n webhook `MCP-01` (`n8n-toolkit`) with
HMAC + one-time `approval_token`. n8n runs deterministic pipelines with audit
logs; agent uses MCP read tools to verify results.

### Phase 6: Test End-to-End

Run a test workflow: research one account → enrich one contact → read CRM record → draft outreach → stop before sending → verify logs contain every tool call.

**Where it fails**

- Exposing too many tools.
- Write access by default.
- No confirmation gates.
- Secrets in config.
- No logging.
- Ambiguous tool descriptions.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[ai-sdr-setup]]
- [[n8n-toolkit]]
- [[crm-integration]]
- [[api-enrichment]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[ai-sdr-setup]]
- [[n8n-toolkit]]
- [[crm-integration]]
- [[api-enrichment]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[ai-sdr-setup]]
- [[headless-support]]
- [[leadmagic-mcp]]
- [[n8n-automation]]
- [[n8n-toolkit]]
- [[skills-lock]]
- [[support-tool-stack]]
