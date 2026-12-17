---
tags:
  - gtm-engineering
  - library
status: seed
company: Instantly
date: 2026-12-14
---

`Vault/Playbooks/Libraries/Instantly Skills.md`

[[Home]]

# Instantly Skills

Product: [[Instantly]]. Repo: [Instantly-ai/instantly-skills](https://github.com/Instantly-ai/instantly-skills). License: MIT.

One live skill, `instantly-gtm`. It talks to the Instantly API through a small local CLI. There is no MCP server. The API key stays on the machine. The skill file speaks stable verbs. A capability map points those verbs at REST endpoints.

## The loop

1. Find. Turn a plain-language ICP into a search and show the count before spend.
2. Enrich and verify. Drop addresses that would bounce. Verification cannot be skipped.
3. Write. Draft the sequence from the real offer.
4. Assemble. Create the campaign as a draft.
5. Scale senders. Simulate mailbox purchases. Place an order only after confirmation. The skill does not take payment details.
6. Launch. Show lead count, sequence, daily ramp, and domains. Activate only after a yes. Cold domains are refused.
7. Replies. Triage, draft responses, book meetings.
8. Report. Read the numbers and suggest one next change. Analytics does not edit the campaign by itself.

That launch rule is the [[Sending Gate]] inside Instantly’s own tool. The wider order is the [[GTM Engineering Pipeline]].

Indexed on [[Skill Catalog]]. Format: [[Agent Skills]].

## Connected Nodes

### Out

- [[Home]]
- [[Instantly]]
- [[Sending Gate]]
- [[GTM Engineering Pipeline]]
- [[Skill Catalog]]
- [[Agent Skills]]

### In

- [[Home]]
- [[Agent Skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[Instantly]]
- [[instantly-gtm]]
