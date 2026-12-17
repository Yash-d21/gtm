---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/churn-prevention.md`

# churn-prevention

Churn is rarely sudden. Usage drops, NPS declines, support tickets spike,

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Churn is rarely sudden. Usage drops, NPS declines, support tickets spike,
champions leave — signals appear weeks before cancellation. The gap between
signal and action is the gap between a saved customer and a lost one.

This method builds an early warning detection system: health scoring with leading
indicators (not lagging ones), re-engagement playbooks per risk tier, and
automated workflows that trigger intervention before the customer decides to
leave. Draws from Lincoln Murphy's Success Gap framework and Gainsight's
customer health methodology.

### Phase 1: Signal Detection

Monitor these signals continuously:

| Signal | What It Means | Urgency |
|---|---|---|
| Usage decline (>30% over 30 days) | Product is no longer part of workflow | High — intervene within 48 hours |
| NPS/CSAT drop (2+ points) | Satisfaction declining | High — reach out personally |
| Support ticket spike | Something broke or changed | Medium — investigate pattern |
| Champion departure (job change) | Internal advocate lost | Critical — immediate re-engagement |
| Payment failure | Technical issue or intent | High — resolve within 24 hours |
| No login for 14+ days | Abandonment risk | Medium — re-engagement sequence |
| Key feature unused | Not getting full value | Medium — education/training |
| Contract approaching without engagement | Silent renewal at risk | High — executive alignment call |

### Phase 2: Health Scoring

Score each account 0-100 across three dimensions:

**Product Usage (0-40 points):**
- Login frequency, key feature adoption, depth of usage, data volume.

**Engagement (0-30 points):**
- Response to CSM outreach, attendance at webinars/QBRs, community participation,
feature request activity (positive signal — they're invested).

**Relationship Health (0-30 points):**
- NPS/CSAT trend, champion strength, executive sponsor engagement, expansion
discussions, reference willingness.

**Risk Tiers:**
- **Red (<50):** immediate CSM personal outreach. Within 24 hours.
- **Yellow (50-74):** automated nurture with value reminders. Monitor weekly.

### Phase 3: Re-Engagement Playbooks

**Red — Critical Intervention:**
1. CSM calls within 24 hours. Not email — call.
2. Acknowledge the issue directly. "We noticed [specific signal]. How can we help?"
3. Create a 30-day success plan with specific milestones.
4. Executive sponsor alignment call if available.
5. Weekly check-ins until score returns to yellow.

**Yellow — Automated Nurture:**
1. Triggered email sequence: value reminder → success story → best practice guide.
2. In-app message highlighting unused features relevant to their use case.
3. Invitation to customer community or upcoming webinar.
4. Re-score after 30 days.

### Phase 4: Champion Departure Protocol

Champion leaves = #1 churn predictor. When detected:
1. Immediately congratulate the champion on LinkedIn/new role.
2. Ask for an introduction to their replacement.
3. Expedite relationship-building with the new stakeholder.
4. Document all value delivered to date — the new person needs to see the ROI
quickly.
5. If no replacement is identified within 2 weeks, escalate to executive sponsor.

**Where it fails**

- Lagging indicators only.
- Generic re-engagement.
- No champion monitoring.
- Equal treatment of all churn risks.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[cs-playbooks]]
- [[expansion-selling]]
- [[customer-marketing]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[cs-playbooks]]
- [[expansion-selling]]
- [[customer-marketing]]

### In

- [[Method Index]]
- [[cs-analytics-dashboards]]
- [[customer-onboarding]]
- [[expansion-selling]]
- [[saas-metrics-calculator]]
