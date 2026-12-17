---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/customer-onboarding.md`

# customer-onboarding

First 30 days determine years 2 and 3. The mistake: treating onboarding as a

**Library:** [[LeadMagic gtm-skills]]

## How it does it

First 30 days determine years 2 and 3. The mistake: treating onboarding as a
handoff email ("here's your login, good luck") instead of a structured program
that delivers measurable value in week 1. Customers who achieve their "first
value moment" within 7 days retain at 3x the rate of those who take 30+ days.
This method covers onboarding architecture by segment, sales-to-CS handoff,
kickoff calls, activation milestones, and the metrics to prove it works.

**Lifecycle stage:** Activation (stage 3). Canonical index → `references/gtm-lifecycle-stages.md`.  
Activation deep-dive (TTA benchmarks, experiments, audit) → `references/activation-playbook.md`.

### Phase 1: Onboarding Architecture by Segment

| Segment | ACV | Onboarding Model | Duration | CSM Ratio |
|---|---|---|---|---|
| **Enterprise** | $50K+ | White-glove: dedicated CSM, weekly calls, custom setup | 30-90 days | 1:10-20 |
| **Mid-Market** | $10-50K | Guided: structured program, biweekly calls, templates | 14-30 days | 1:20-50 |
| **SMB** | $1-10K | Automated: email sequences, in-app guides, office hours | 7-14 days | 1:100+ |
| **Self-Serve** | <$1K | Product-led: in-app only, KB, community, no CSM | <1 day | ∞ |

**Onboarding delivery methods by tier:**

| Method | Enterprise | Mid-Market | SMB | Self-Serve |
|---|---|---|---|---|
| Dedicated CSM kickoff call | ✓ | ✓ | | |
| Weekly check-in calls | ✓ | ✓ (first month) | | |
| Onboarding email sequence | ✓ | ✓ | ✓ | ✓ |

### Phase 2: Sales-to-CS Handoff

**The handoff is where most value leaks.** Sales promises X. CS doesn't know
about X. Customer expects X. Nobody delivers X.

**Handoff template (Sales completes before CS takes over):**

Load `references/gtm-data-exchange-playbook.md` before requesting imports.
Checklist → `deal-desk` → the `deal-desk` skill (customer-data-exchange-checklist.md).
CS must **not** re-request data sales already collected via email.

**Handoff meeting (30 min, Sales + CSM + AE):**
1. Sales presents the account (10 min — from handoff doc)
2. CSM asks questions (10 min — risks, timeline, personalities)
3. CSM introduces themselves to customer (10 min — warm handoff email/call)

### Phase 3: The Kickoff Call

**Enterprise / Mid-Market kickoff call (60 min):**

**SMB kickoff (automated):**

### Phase 4: Activation Milestones

**Define activation per product — 3-5 milestones:**

**Activation tracking dashboard:**

### Phase 5: 30-60-90 Day Plan

**Template for every onboarded customer (customized per account):**

### Phase 6: Measuring Onboarding

**Core onboarding metrics:**

| Metric | Formula | Target |
|---|---|---|
| Time to First Value (TTFV) | Days from close to milestone 2 | <7 days (SMB), <14 days (MM), <30 days (Enterprise) |
| Onboarding Completion Rate | Completed / Started onboarding | >90% |
| Time to Full Adoption | Days from close to all milestones | <30 days (SMB), <60 days (MM), <90 days (Enterprise) |
| Onboarding CSAT | CSAT at 14 and 30 days | >4.5/5 |
| 90-Day Churn | Accounts churned within 90 days / Total | <5% |
| Onboarding → Expansion Rate | Expanded within 90 days / Onboarded | >15% |

**Where it fails**

- One onboarding for all.
- Features over outcomes.
- No handoff from sales.
- "We'll schedule training later." If training isn't on the calendar
- Measuring activity instead of outcomes.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[cs-playbooks]]
- [[sla-management]]
- [[cs-analytics-dashboards]]
- [[support-tool-stack]]
- [[churn-prevention]]
- [[deal-desk]]
- [[revops-tech-stack]]
- [[revenue-team-onboarding]]
- [[data-privacy-compliance]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[cs-playbooks]]
- [[sla-management]]
- [[cs-analytics-dashboards]]
- [[support-tool-stack]]
- [[churn-prevention]]
- [[deal-desk]]
- [[revops-tech-stack]]
- [[revenue-team-onboarding]]
- [[data-privacy-compliance]]

### In

- [[Method Index]]
- [[deal-desk]]
- [[expansion-selling]]
- [[headless-support]]
- [[revenue-team-onboarding]]
- [[sla-management]]
- [[support-tool-stack]]
