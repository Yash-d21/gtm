---
tags:
  - gtm-engineering
  - tech-stack
status: seed
company: n8n
date: 2026-12-14
---

`Vault/Tech-Stack/n8n.md`

[[Home]]

# n8n

n8n is the workflow runner for GTM jobs that should not live inside a [[Clay]] table: webhooks, waits, retries, and tools Clay does not support.

[[LeadMagic gtm-skills]] splits them on purpose. `clay-automation` is the table. `n8n-automation` and `n8n-toolkit` are the flows. The toolkit’s catalog groups flows as inbound, outbound, signals, lifecycle, RevOps, and MCP. Those names are on [[Skill Catalog]].

[[Agent GTM Skills]] treats n8n, Make, and Zapier as the same layer under `gtm-engineering`. [[Sahin GTM Skills]] does not require n8n for the founder stack. Use it when a Clay column is the wrong shape.

The order of the work is still the [[GTM Engineering Pipeline]]. n8n does not skip fit, verification, or the [[Sending Gate]].

## Connected Nodes

### Out

- [[Home]]
- [[Clay]]
- [[LeadMagic gtm-skills]]
- [[Skill Catalog]]
- [[Agent GTM Skills]]
- [[Sahin GTM Skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]

### In

- [[Home]]
- [[GTM Engineering Pipeline]]
- [[Skill Catalog]]
- [[Clay]]
- [[Agent GTM Skills]]
- [[Sahin GTM Skills]]
- [[gtm-engineering]]
- [[n8n-automation]]
- [[n8n-toolkit]]
