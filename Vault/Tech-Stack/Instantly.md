---
tags:
  - gtm-engineering
  - tech-stack
status: seed
company: Instantly
date: 2026-12-14
---

`Vault/Tech-Stack/Instantly.md`

[[Home]]

# Instantly

Instantly is a cold-email sequencer: sending accounts, warmup, campaigns, and a unified inbox. In this vault it is a destination, not the system of record. [[Clay]] builds the row. The [[Sending Gate]] decides if the row may leave. Instantly sends only after that, and only after a person confirms.

[[Instantly Skills]] is Instantly’s own agent loop: find, verify, draft, launch, replies, report. It refuses a cold domain and refuses unverified addresses.

[[LeadMagic gtm-skills]] also has `instantly-sequences` for warmup pools and the Clay handoff. [[Smartlead]] is the other sequencer the same playbooks configure. [[martechs GTM Skills]] can feed either, with upload left in draft.

Place in the job: [[GTM Engineering Pipeline]]. Skills that name it: [[Skill Catalog]].

## Connected Nodes

### Out

- [[Home]]
- [[Clay]]
- [[Sending Gate]]
- [[Instantly Skills]]
- [[LeadMagic gtm-skills]]
- [[Smartlead]]
- [[martechs GTM Skills]]
- [[GTM Engineering Pipeline]]
- [[Skill Catalog]]

### In

- [[Home]]
- [[Agent Skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[Skill Catalog]]
- [[Clay]]
- [[Deepline]]
- [[Smartlead]]
- [[Agent GTM Skills]]
- [[Clay Engineer]]
- [[Instantly Skills]]
- [[martechs GTM Skills]]
- [[Sahin GTM Skills]]
- [[clay-engineer]]
- [[gtm-engineering]]
- [[gtm-infra]]
- [[instantly-gtm]]
- [[instantly-sequences]]
- [[sending-platforms]]
