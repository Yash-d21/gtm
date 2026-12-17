---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/salesforce-setup.md`

# salesforce-setup

Salesforce objects, stages, and lead process.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Salesforce is the enterprise CRM standard. It's infinitely customizable and
infinitely misconfigurable. This method covers GTM-specific Salesforce setup:
object model for B2B SaaS, opportunity pipelines, lead management, Flows
automation, reporting, and enrichment integration. Designed for teams that
have outgrown HubSpot or require enterprise-grade customization.

### Phase 1: Object Model

Standard B2B SaaS object hierarchy: Lead → Account → Contact → Opportunity.

**Contacts vs leads:** Use the **Lead** object when SDRs qualify inbound before
opportunities exist. Convert Lead → Account + Contact + (optional) Opportunity.
Skip Leads only for low-volume founder-led motions — see **crm-toolkit**
contacts-vs-leads reference. Do not mirror HubSpot lifecycle as custom Lead fields
without a conversion path.

**Enterprise motion:** Load **crm-toolkit** → benioff-enterprise-playbook — land-and-expand
opp structure, CS fields, trust/commitment logging on Opportunity.

Custom objects for SaaS-specific needs: Subscription (track recurring revenue),
Customer Success Plan (health score, QBRs), Integration (partner tracking).

Key custom fields on Opportunity: MEDDICC dimensions (Economic Buyer, Decision
Criteria, Champion, etc.), ICP fit score, enrichment status, lead source detail,
competitors in deal.

### Phase 2: Opportunity Pipeline

**Sales process:** Define path per record type. Standard: Prospecting →
Qualification → Discovery → Demo → Proposal → Negotiation → Closed Won/Lost.

**Stage requirements:** Required fields per stage. Qualification: MEDDIC
dimensions populated. Proposal: Amount, Close Date, Competitors. Negotiation:
Decision Process documented.

**Validation rules:** Close Date cannot be in the past. Amount > $0. Next Step
required when stage changes. Stage cannot skip forward.

### Phase 3: Lead Management

**Lead conversion:** Lead → Account + Contact + Opportunity. Required mapping:
company name → Account Name, email → Contact Email. Auto-assignment rules
based on territory, deal size, or round-robin.

**Web-to-Lead:** Form submission creates Lead. Auto-enrich via Flow before
assignment. Score leads based on ICP fit + engagement.

### Phase 4: Flows Automation

Replace Process Builder and Workflow Rules with Flows (Salesforce's modern
automation tool). Key Flows:
- Auto-create task when opportunity stage changes
- Alert manager when deal stalls >14 days
- Create renewal opportunity 90 days before contract end
- Enrich contact on create via external service webhook

### Phase 5: Reports and Dashboards

**Sales dashboards:** Pipeline by stage, rep activity, forecast vs quota, win
rate by source, deal velocity.

**Revenue dashboards:** MRR/ARR trending, churn analysis, expansion revenue,
cohort retention.

**Data quality dashboards:** Missing required fields, stale opportunities,
duplicate detection, enrichment gaps.

### Phase 6: Enrichment Integration

**One-direction push:** External enrichment (Clay, LeadMagic) → Salesforce.
Never Salesforce → enrichment platform.

**Flow-triggered enrichment:** Contact created → Flow calls external webhook →
enrichment data writes back to Contact/Account fields.

**Scheduled enrichment:** Weekly batch job re-verifies emails >90 days old,
refreshes firmographic data on key accounts.

**Where it fails**

- Over-customization before process.
- No validation rules.
- Process Builder instead of Flows.
- Lead assignment without enrichment.
- Report sprawl.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Salesforce]]
- [[crm-integration]]
- [[hubspot-setup]]
- [[attio-setup]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Salesforce]]
- [[crm-integration]]
- [[hubspot-setup]]
- [[attio-setup]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[attio-setup]]
- [[crm-integration]]
- [[crm-toolkit]]
- [[hubspot-setup]]
