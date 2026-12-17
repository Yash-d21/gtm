---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/leadmagic-mcp.md`

# leadmagic-mcp

LeadMagic MCP gives agents access to enrichment and GTM data tools inside the agent workflow. The value is speed: the agent can research, enrich, validate, and summarize without asking the user to switch tools. The risk is uncontrolled tool use.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

LeadMagic MCP gives agents access to enrichment and GTM data tools inside the agent workflow. The value is speed: the agent can research, enrich, validate, and summarize without asking the user to switch tools. The risk is uncontrolled tool use.

This method configures LeadMagic MCP as a blackbox GTM toolset. It describes safe usage patterns and outputs, not internal implementation.

### Phase 1: Define Agent Jobs

| Agent Job | Needed Tool Category | External Side Effect? |
|---|---|---|
| Research target account | Company enrichment | No |
| Find contacts | People/contact search | No |
| Validate found emails | Email validation | No |
| Build account brief | Company + people data | No |
| Push to CRM | Integration tool | Yes — require confirmation |
| Enroll sequence | Sequencer tool | Yes — require confirmation |

### Phase 2: Configure MCP Client

Use the client-supported MCP config format. API keys should come from environment variables or the client's secret store, never from committed config files.

Document server name, environment variables required, tool categories enabled, disabled tools, and confirmation gates.

### Phase 3: Define Agent Tool Rules

1. Call enrichment tools only when required to complete the user request.
2. Prefer batch calls when processing lists.
3. Verify email status before recommending outbound use.
4. Do not infer missing facts if a tool returns no result.
5. Ask for confirmation before writing to CRM or enrolling contacts.

### Phase 4: Test Representative Workflows

Test at least three workflows: single account brief, contact enrichment for one account, and job-change signal summary. Each test should confirm the agent selected the right tool and interpreted the result correctly.

**Where it fails**

- Treating MCP as magic.
- Too many calls.
- Skipping status interpretation.
- Hardcoding secrets.
- No confirmation gates.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[mcp-setup]]
- [[ai-sdr-setup]]
- [[leadmagic-integrations]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[mcp-setup]]
- [[ai-sdr-setup]]
- [[leadmagic-integrations]]

### In

- [[Method Index]]
- [[leadmagic-toolkit]]
