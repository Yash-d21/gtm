---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/ai-sdr-setup.md`

# ai-sdr-setup

Pilot an AI SDR with a human approval gate.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most AI SDR deployments fail because the team treats the agent like a fully autonomous rep instead of a constrained workflow engine. The mistake is giving the agent a list, a writing prompt, and send access before defining quality gates, source-of-truth data, suppression logic, and human handoff rules.

This method builds an AI SDR launch program that starts narrow, validates message quality, routes the right signals to the right action, and keeps humans in control of anything that can affect brand, compliance, or customer relationships.

### Phase 1: Scope the Pilot (Day 0)

| Decision | Recommended Starting Point | Why |
|---|---|---|
| Contact count | 100-200 contacts | Enough signal without large brand risk |
| Segment | One ICP segment only | Prevents mixed messaging |
| Channels | Email only at first | Easier QA and compliance |
| Send access | Draft-only for week 1 | Prevents bad autonomous sends |
| Human review | 100% of messages | Builds quality baseline |

Create a pilot charter: target segment, excluded segments, message variants, approval workflow, stop conditions, and success metrics.

### Phase 2: Configure Data Inputs (Day 1-2)

The AI SDR should receive clean inputs, not infer everything itself. Required fields: account name, domain, segment/tier, persona, trigger signal, source URL or evidence, relationship context, and suppression status.

Never let the agent create contacts from vague search prompts without source attribution. Every generated contact needs a source and a verification status before sequencing.

### Phase 3: Build Signal-to-Action Rules (Day 2-3)

| Signal | AI Action | Human Action |
|---|---|---|
| Funding announced | Draft funding-specific opener | Approve target account list |
| Hiring for GTM roles | Draft hiring-pain sequence | Confirm persona relevance |
| Job change | Draft champion/new-role message | Confirm relationship context |
| Competitor mention | Draft displacement email | AE reviews before send |
| Pricing question reply | Classify and escalate | AE responds manually |

The key: the agent does not decide the play from scratch. It selects from approved plays based on observed signal.

### Phase 4: Set Guardrails (Day 3-4)

Hard rules the pilot must enforce before anyone gets send access:

| Guardrail | What It Means in Practice |
|---|---|
| Draft-only pilot | Week 1: agent writes drafts only. A human approves every message before it leaves the sequencer. |
| Send caps | Cap daily and weekly sends per inbox and per segment. Start low (e.g., 20-30/day per mailbox) and raise only after quality holds. |
| Suppression | Block customers, competitors, opted-out contacts, and do-not-contact domains before any enrollment. Re-check suppression on every batch. |
| Kill switch | One owner can pause all agent sends instantly — disable the sequencer connection, revoke API keys, or flip the vendor "pause" toggle. Document who holds the switch and how to trigger it. |
| Budget caps | Set monthly credit/API spend limits on enrichment and AI SDR vendor accounts. Alert at 80%; hard stop at 100%. |
| No invented facts | Every personalized claim needs a source URL or verified data field. If the agent cannot cite it, cut the line. |
| No sensitive attributes | Do not reference health, religion, politics, family status, or other protected personal details — even if public. |
| No commitments | Agent cannot promise pricing, discounts, security certifications, legal terms, or procurement timelines. |
| Human handoff | Positive replies, pricing questions, security reviews, legal requests, and procurement threads go to a named human within one business day. |
| CAN-SPAM basics | Include a physical mailing address, working unsubscribe link, and accurate "From" identity. Honor opt-outs within 10 business days. No deceptive subject lines. |

These are operational controls, not optional nice-to-haves. If any guardrail cannot be enforced with the current tooling, fix the tooling before scaling.

### Phase 5: Pilot and QA (Week 1-2)

| Criterion | Pass Standard |
|---|---|
| Relevance | Message ties to account/persona/signal |
| Evidence | Personalization has a source |
| Brevity | Under 90 words for first email |
| CTA | One clear, low-friction ask |
| Compliance | Unsubscribe and suppression respected |
| Voice | Sounds like your company, not generic SaaS |

### Phase 6: Controlled Scale (Week 3-4)

Only scale after quality holds for two consecutive review cycles. Move from 100% human review → 50% sampled review → exception review for high-risk accounts → weekly random QA.

**Where it fails**

- Starting with auto-send.
- Mixed ICP pilot.
- No suppression logic.
- Measuring only activity.
- No handoff map.
- Unverified personalization.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[cold-email-strategy]]
- [[signal-scoring]]
- [[reply-handling]]
- [[mcp-setup]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[cold-email-strategy]]
- [[signal-scoring]]
- [[reply-handling]]
- [[mcp-setup]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[leadmagic-mcp]]
- [[mcp-setup]]
