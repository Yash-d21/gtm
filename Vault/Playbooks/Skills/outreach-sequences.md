---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/outreach-sequences.md`

# outreach-sequences

Outreach is the enterprise-grade sales engagement platform. Sequences here manage

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Outreach is the enterprise-grade sales engagement platform. Sequences here manage
complex multi-channel, multi-touch cadences with team routing, analytics, and
compliance controls that simpler tools lack.

### Phase 1: Sequence Design

Outreach supports complex branching:
- **Linear:** A → B → C → D → E. Simple, predictable. Best for SDR outbound.
- **Branching:** If reply positive → AE handoff. If OOO → pause and retry. If no reply → continue.
- **Multi-channel:** Email → Call → LinkedIn → Email → Call → Social
- **Trigger-based:** Enroll on Salesforce field change, intent signal, or event

### Phase 2: Cadence Architecture

Standard 5-touch cold outbound cadence:
- **Day 1:** Email (problem hypothesis, 50-90 words)
- **Day 3:** LinkedIn connection + note (reference email hint)
- **Day 5:** Call + voicemail (if number available)
- **Day 8:** Email (different angle, proof point)
- **Day 14:** Email (breakup, "closing your file")

### Phase 3: Deliverability Controls

- Max 50 emails/day per mailbox in Outreach
- Rotate across 3-5 mailboxes per rep
- 45-second minimum between sends
- Custom tracking domain for open/click tracking
- Sunset sequences after 3 consecutive bounces

### Phase 4: Team Workflows

- Round-robin assignment from inbound queues
- AE handoff triggers: positive reply, meeting booked, opportunity created
- Manager approval gates for sequences targeting C-suite
- Daily task dashboards per rep with prioritized actions

### Phase 5: Analytics & Optimization

- Funnel metrics: emails sent → opened → replied → meetings → opportunities
- Sequence comparison: which sequence has highest meeting rate per persona
- Rep performance: meetings per 100 touches by rep
- A/B test: subject line and opener variants

**Where it fails**

- Skipping research.
- Generic output.
- Missing framework citations.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]

### In

- [[Method Index]]
- [[sequencing-toolkit]]
