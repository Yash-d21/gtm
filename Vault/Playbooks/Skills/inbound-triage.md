---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/inbound-triage.md`

# inbound-triage

Speed kills in inbound. A lead contacted within 5 minutes is 100x more likely

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Speed kills in inbound. A lead contacted within 5 minutes is 100x more likely
to convert than one contacted after 30 minutes. Yet most teams route leads
manually, respond in hours, and wonder why inbound doesn't convert.

This method designs an automated inbound triage system: enrichment on form fill,
ICP qualification in seconds, routing to the right rep, and SLAs enforced from
moment one. The output is a complete inbound workflow that captures every lead
and routes it faster than any human team.

### Phase 1: Define Lead Stages

| Stage        | Definition                      | Qualification Criteria                       | Owner           |
| ------------ | ------------------------------- | -------------------------------------------- | --------------- |
| Lead         | Any identified contact          | Has email, some interest signal              | Marketing       |
| MQL          | Fits ICP + engaged              | Firmographic fit + behavior threshold        | Marketing → SDR |
| SQL          | Ready for sales conversation    | MQL + explicit buying signal or demo request | Sales           |
| PQL (if PLG) | Used product, upgrade potential | Trial/freemium + usage threshold             | Product + Sales |
| SAL          | SQL accepted by rep             | Sales confirms qualification                 | Sales           |

### Phase 2: Build the Triage Workflow

**Website visitor intent (company ID):** Anonymous visits identified via
reverse-IP (`website-visitor-identification`) feed account-level intent scores.
Route to MQL only when ICP + engagement thresholds pass — not on every visit.
Person-level visitor alerts use separate guardrails; default path is company ID
→ SDR research queue. Playbook:
`website-visitor-identification/references/visitor-identification-playbook.md`.

1. **Form fill triggers enrichment.** Webhook from form (HubSpot, Typeform,
custom) fires enrichment on submit. Within 15 seconds, the lead is
enriched with firmographic and contact data.

2. **ICP filter runs.** Enriched data feeds into ICP scoring. Leads that
don't fit the ICP get an automated nurture email and are routed to the
marketing nurture track.

### Phase 3: Speed-to-Lead SLAs

| Touch     | Target Time | Action                                                 |
| --------- | ----------- | ------------------------------------------------------ |
| 1st touch | <5 minutes  | Auto-response with calendar link + qualifying question |
| 2nd touch | <15 minutes | Value drop + booking link                              |
| 3rd touch | <2 hours    | Nudge + social proof                                   |
| 4th touch | Same day    | Call + personalized email                              |
| 5th touch | 24 hours    | Final attempt before nurture                           |

### Phase 4: Exceptions and Escalation

- **Enterprise leads** (>target ACV): immediate AE assignment, skip SDR
- **Partner referrals**: warm intro process, founder or AE handles
- **Support disguised as sales**: route to support, don't waste SDR time
- **Competitors/spam**: auto-archive, suppress from future routing

**Where it fails**

- Manual routing.
- No enrichment before routing.
- Vague stage definitions.
- SLA theater.
- Over-qualifying inbound.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[signal-scoring]]
- [[pipeline-management]]
- [[crm-integration]]
- [[sales-enablement]]
- [[website-visitor-identification]]
- [[icp-scoring]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[signal-scoring]]
- [[pipeline-management]]
- [[crm-integration]]
- [[sales-enablement]]
- [[website-visitor-identification]]
- [[icp-scoring]]

### In

- [[Method Index]]
- [[What we are missing]]
- [[review-platforms]]
- [[webinar-strategy]]
- [[website-visitor-identification]]
