---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/crm-integration.md`

# crm-integration

Lifecycle stages, field ownership, conflict rules.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most CRM problems are process problems disguised as software problems. Teams add fields, automations, and sync rules before deciding what the CRM is supposed to be the source of truth for.

This method designs a CRM integration that supports GTM execution without turning into rep admin theater: clear lifecycle stages, field ownership, enrichment sync, dedupe, and stage-gate rules.

### Phase 1: Define Source-of-Truth Rules

| Data Type | Source of Truth | Write Access |
|---|---|---|
| Contact identity | CRM | CRM + enrichment upsert |
| Lifecycle stage | CRM | Automation + owner override |
| Deal stage | CRM | Deal owner |
| Enrichment fields | Enrichment pipeline | Enrichment system only |
| Suppression/opt-out | CRM/compliance | Compliance automation only |
| Activity history | CRM | Integrated tools |

No integration should write fields it does not own.

### Phase 2: Build Lifecycle Stages

Recommended stages: subscriber/raw lead, lead, MQL, SQL, opportunity, customer, expansion candidate, evangelist/referral source. Each stage needs entry criteria and exit criteria.

### Phase 3: Design Deal Stages

| Stage | Required Exit Criteria |
|---|---|
| Discovery | Pain, persona, account fit captured |
| Qualified | Need, authority, timeline, next step confirmed |
| Demo / Evaluation | Success criteria and stakeholders documented |
| Proposal | Scope, pricing, decision process known |
| Negotiation | Procurement/legal path identified |
| Closed Won/Lost | Reason code and next action captured |

Enterprise motions can add MEDDICC fields. SMB motions should keep required fields lighter.

### Phase 4: Integrate Enrichment

Enrichment writes only enrichment-owned fields, never overwrites manually corrected CRM fields without confirmation, uses source + timestamp columns, and exposes failed enrichment as a visible status.

### Phase 5: Reporting and Governance

Minimum dashboards: funnel conversion by lifecycle stage, pipeline by stage and owner, stage aging, source-to-revenue attribution, data completeness, enrichment coverage and freshness.

**Where it fails**

- Two-way sync everywhere.
- Too many required fields.
- No stage exit criteria.
- CRM as the process.
- No data freshness.
- No lost reason taxonomy.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[hubspot-setup]]
- [[salesforce-setup]]
- [[attio-setup]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[hubspot-setup]]
- [[salesforce-setup]]
- [[attio-setup]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[api-enrichment]]
- [[attio-setup]]
- [[attribution]]
- [[campaign-governance]]
- [[crm-toolkit]]
- [[gtm-operations]]
- [[hubspot-setup]]
- [[inbound-triage]]
- [[leadmagic-integrations]]
- [[mcp-setup]]
- [[n8n-automation]]
- [[n8n-toolkit]]
- [[pipeline-management]]
- [[revops-tech-stack]]
- [[salesforce-setup]]
