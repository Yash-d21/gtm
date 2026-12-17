---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/multi-channel-outreach.md`

# multi-channel-outreach

Email alone is no longer enough. The highest-performing outbound programs

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Email alone is no longer enough. The highest-performing outbound programs
coordinate across email, LinkedIn, phone, and sometimes SMS — not as
independent channels, but as one coordinated sequence where each touch
builds on the last.

The key insight: channels aren't additive, they're conditional. If email
Touch 1 doesn't get opened in 3 days, LinkedIn fires instead of email
Touch 2. If LinkedIn connects, skip the scheduled email follow-up and
send a DM. The sequence adapts to engagement, not a fixed calendar.

### Phase 1: Channel Selection

Choose channels based on ICP and deal size:

| Channel | Best For | ACV Range | Investment |
|---|---|---|---|
| Email | All segments | All | Low — infrastructure built once |
| LinkedIn | B2B, professional | $10K+ | Medium — profile + Sales Nav |
| Cold Call | Enterprise, high-ACV | $25K+ | High — time per contact |
| SMS | SMB, short-cycle | <$25K | Low — compliance overhead |
| WhatsApp | EU, APAC, SMB | <$25K | Medium — regional preference |

Minimum viable multi-channel: email + LinkedIn. This combination covers
the broadest range of decision-makers.

### Phase 2: Sequence Design

Build a conditional 7-touch, 21-day sequence:

| Day | Channel | Action | Condition |
|---|---|---|---|
| 1 | Email | Cold intro — signal-anchored opening | Always |
| 3 | LinkedIn | Connection request (no pitch) | If email not opened |
| 5 | Email | Follow-up — new angle | If no reply to Email 1 |
| 7 | LinkedIn | Value drop DM | If connection accepted |
| 10 | Email | Social proof — case study | If no reply |
| 14 | Phone | Cold call — SPIN discovery | For Tier A only |
| 21 | Email | Breakup — final touch | Always, then stop |

Conditional logic rules:
- If LinkedIn connects before Day 5: skip Email 2, send DM instead

### Phase 3: Per-Channel Execution

**Email:** See cold-email-strategy and cold-email-copywriting skills for full detail.

**LinkedIn:**
1. Connection request — no pitch, no link. Just "Saw your [post/podcast/article] on [topic]. Would love to connect."
2. After acceptance — wait 2-3 days before DM. Don't pitch immediately.
3. DM 1 — value drop. Share a relevant article, data point, or observation. No ask.
4. DM 2 — soft CTA. "We help [similar companies] with [problem]. Worth a quick chat?"
5. Voice note — for high-intent prospects only. Personal, 30-60 seconds.

**Cold Call (Sandler-based):**
1. Opener: permission + value in one line. "Hi [name], this is [name] from [company]. I know you weren't expecting my call — can I have 30 seconds to tell you why I'm calling, and you can tell me if it's worth continuing?"
2. Discovery (if yes): SPIN questions — Situation → Problem → Implication → Need-Payoff
3. Close: time-bound CTA + send calendar invite while on the call
4. If no: respect it. "Totally understand. If [problem] becomes a priority, here's my email."

### Phase 4: Channel Coordination Tools

| Tool | Channels | Best For |
|---|---|---|
| Smartlead | Email + LinkedIn (beta) | Email-primary, LinkedIn-secondary |
| Reply.io | Email + LinkedIn + Calls + SMS + WhatsApp | Full multi-channel |
| Instantly | Email + LinkedIn | Email-primary, volume focus |
| Saleshandy | Email + LinkedIn + Calls | Full lifecycle |

**Where it fails**

- Identical message across channels.
- LinkedIn pitch in the connection request.
- Channel overload.
- No conditional logic.
- Different channels, different reps.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[reply-handling]]
- [[social-selling]]
- [[sales-navigator-prospecting]]
- [[cold-calling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[reply-handling]]
- [[social-selling]]
- [[sales-navigator-prospecting]]
- [[cold-calling]]

### In

- [[Method Index]]
- [[cold-calling]]
- [[event-driven-outreach]]
- [[rb2b-outbound-triggers]]
- [[sales-navigator-prospecting]]
- [[social-intent-monitoring]]
- [[social-selling]]
