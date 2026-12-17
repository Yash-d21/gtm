---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/cs-playbooks.md`

# cs-playbooks

Customer Success is not reactive support — it is proactive value delivery that

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Customer Success is not reactive support — it is proactive value delivery that
drives retention and expansion. This method builds the CS operating system:
Desired Outcome mapping (Lincoln Murphy), health scoring with leading indicators
(Gainsight), CSQL identification for expansion, and playbooks per customer
lifecycle stage.

### Phase 1: Map the Customer Journey

Define stages: Onboarding → Activation (Day 1-7, aha moment) → Habit Formation
(Week 2-6, usage signals) → Indispensability (Month 2-6, workflow integration)
→ Expansion → Renewal. Each stage has a milestone metric.

### Phase 2: Build Health Scoring

Score 0-100: product usage (0-40), engagement depth (0-30), relationship
health (0-30). Red (<50): immediate CSM outreach. Yellow (50-74): automated
nurture. Green (75+): expansion targeting.

### Phase 3: Define CSQLs (Customer Success Qualified Leads)

Behavioral signals of expansion readiness: usage nearing plan limits, feature
adoption in new department, new stakeholders in meetings, "can we do X?"
questions, willingness to be a reference.

### Phase 4: Build Playbooks per Stage

- Onboarding play: time-to-first-value target, guided setup, success milestone
- Adoption play: usage monitoring, best practice sharing, feature education
- Expansion play: triggered by CSQLs, framed as "logical next step" not upsell
- Risk play: early warning signals, intervention cadence, executive alignment
- Renewal play: value review, ROI documentation, future roadmap alignment

### Phase 5: Incident & Crisis Customer Comms

**Canonical:** `references/crisis-management-playbook.md` · Pattern 33 · Executive home: `gtm-leadership`

| Role | CS responsibility |
|---|---|
| CS captain | Own customer email to affected segment; ticket macros |
| CSMs | Proactive outreach to red health accounts during outage |
| Support | Single FAQ source — the `gtm-leadership` skill (crisis-faq-for-support.md) |

**Sequence:** Internal memo → holding statement / status page → affected customer email → FAQ for sales/support.

**ACKNOWLEDGE → OWN → ACT → FOLLOW UP** in all customer-facing copy. Legal review Sev 3+ before admitting data impact.

**Post-incident:** Retention play for accounts that churn-threatened; link `churn-prevention` and Retention stage in `references/gtm-lifecycle-stages.md`.

**Cross-links:** `customer-onboarding` (trust rebuild) · `references/gtm-data-exchange-playbook.md` (breach path)

**Where it fails**

- Measuring activity, not outcomes — logins are not value.
- CS as firefighting — if CSMs only engage when something is wrong, they
- No expansion motion — CS owns the relationship.
- One-size health score — different segments need different health models.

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
- [[churn-prevention]]
- [[cs-analytics-dashboards]]
- [[customer-marketing]]
- [[customer-onboarding]]
- [[expansion-selling]]
- [[headless-support]]
- [[referral-programs]]
- [[review-platforms]]
- [[sla-management]]
- [[support-tool-stack]]
- [[support-toolkit]]
