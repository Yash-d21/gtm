---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/lifecycle-drips.md`

# lifecycle-drips

Lifecycle drips are automated email sequences triggered by customer milestones —

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Lifecycle drips are automated email sequences triggered by customer milestones —
signup, first value, renewal window, expansion trigger, at-risk behavior.
These run in the background, nurturing customers through their journey without
manual intervention. This method covers the complete lifecycle drip architecture.

### Phase 1: Lifecycle Stage Mapping

Define the stages every customer moves through:

1. **Visitor → Lead:** Form fill, content download, signup. Trigger: welcome email.
2. **Lead → MQL:** Engagement threshold reached. Trigger: nurture sequence.
3. **MQL → SQL:** High intent signals. Trigger: sales handoff + confirmation.
4. **SQL → Opportunity:** Deal created. Trigger: "what to expect during evaluation."
5. **Opportunity → Customer:** Deal closed-won. Trigger: onboarding sequence.
6. **Customer → Active User:** Aha moment achieved. Trigger: "what's next" + power tips.
7. **Active User → Power User:** Advanced features adopted. Trigger: case study request,
community invite, reference program.
8. **At-Risk:** Usage drops, support tickets spike. Trigger: health intervention sequence.
9. **Churned:** Cancellation. Trigger: exit survey + win-back sequence.

### Phase 2: Trigger Definition

For each transition, define the exact trigger:

- **Behavioral:** User completed X action (e.g., sent first campaign)
- **Time-based:** X days since signup with no key action
- **Score-based:** Health score drops below threshold
- **Event-based:** Contract renewal date approaching (90/60/30 days out)
- **Manual:** CSM marks account as needing intervention

### Phase 3: Drip Architecture

**Welcome Drip (Days 0-7):**

- Email 1 (instant): Welcome + what to expect + first action
- Email 2 (Day 2): "Did you try [first action]?" + quickstart guide
- Email 3 (Day 5): Social proof: "Teams like yours achieve [result] with [product]"
- Email 4 (Day 7): "Ready for step 2?" + feature highlight

**Renewal Drip (90/60/30/14/7 days before renewal):**

- 90 days: "Your renewal is coming up — here's what you've accomplished this year"
(usage summary, ROI report)
- 60 days: "New features since you started" + roadmap preview
- 30 days: Customer success check-in. "Still getting value? What could be better?"
- 14 days: Renewal offer. "Renew by [date] for [benefit: locked pricing, bonus]"
- 7 days: Final reminder. "Don't lose access to [key feature they use heavily]"

### Phase 4: Personalization at Scale

- **Usage data:** "You've sent 4,237 emails this month..."
- **Achievement milestones:** "Congrats on your 1,000th enrichment!"
- **Industry benchmarks:** "Fintech companies your size typically [behavior]"
- **Role-based:** Different emails for the admin/buyer vs the end user

### Phase 5: Measurement & Optimization

- **Drip completion rate:** % who receive all emails in the sequence
- **Stage conversion rate:** % who move from stage N to N+1
- **Time in stage:** Median days in each lifecycle stage
- **Revenue per stage:** Average revenue of customers at each stage
- **Drip attribution:** Pipeline and revenue influenced by lifecycle drips
- **A/B test:** Subject lines, offers, timing, channel mix

**Where it fails**

- One drip fits all.
- Renewal drip starts too late.
- No behavioral branching.
- Stage conversion not measured.
- Over-emailing customers.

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
