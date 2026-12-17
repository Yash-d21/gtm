---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/crm-toolkit.md`

# crm-toolkit

Most CRM failures are **architecture mistakes**, not missing features: wrong platform

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most CRM failures are **architecture mistakes**, not missing features: wrong platform
for stage, Lead/Contact confusion, enrichment synced both ways, or fifteen pipeline
stages nobody inspects. This method is the **anchor** for CRM work in gtm-skills —
selection, object model, platform blueprints, partners, and hygiene — with
rollout delegated to `hubspot-setup`, `salesforce-setup`, and `attio-setup`.

**Tool vs process:** `tools/crm-toolkit` = config reference and blueprints.
`automation/crm-integration` + platform setup skills = operating model and rollout.

### Phase 1 — Operating Model (before software)

Load `crm-integration` if not done. Minimum:

- [ ] GTM motion defined (inbound, outbound, PLG, hybrid)
- [ ] 5–7 deal stages with Goal + Exit Criteria (`pipeline-management`)
- [ ] Owner per stage (SDR vs AE vs CS)
- [ ] Dedupe key: email (people), domain (companies)

### Phase 2 — Platform Selection

Use `references/crm-selection.md` scorecard.

| ARR / team | Default recommendation |
|---|---|
| <$1M ARR, founder-led | Attio or HubSpot Starter |
| $1–10M ARR, sales-led | HubSpot Pro |
| $10M+ ARR, territories | HubSpot Enterprise or Salesforce |
| Enterprise procurement | Salesforce |

### Phase 3 — Contacts vs Leads

**Mandatory read:** `references/contacts-vs-leads.md`

| Platform | Model |
|---|---|
| Salesforce | Lead object optional but default for SDR + inbound quarantine |
| HubSpot | Lifecycle stages on Contact — never duplicate "lead" records |
| Attio | `status` on People + dynamic lists — no conversion ceremony |

### Phase 4 — Platform Blueprint

| Platform | Blueprint | Setup skill |
|---|---|---|
| HubSpot | `references/hubspot-blueprint.md` | `hubspot-setup` |
| Salesforce | `references/salesforce-blueprint.md` | `salesforce-setup` |
| Attio | `references/attio-blueprint.md` | `attio-setup` |

Index: `references/platform-setup-index.md`

### Phase 5 — Enrichment Integration

**One-direction:** Clay / LeadMagic → CRM. Never two-way Clay ↔ CRM sync.

| Event | Pattern |
|---|---|
| Contact/Person created | Webhook or workflow → enrich → write properties |
| Inbound form | Enrich before assignment |
| Quarterly hygiene | Re-verify email; refresh firmographics on Tier A accounts |

Skills: `leadmagic-toolkit` (verify), `clay-toolkit` (waterfall), `n8n-toolkit` (routing).

### Phase 6 — Implementation Partners

If estimated config > 40 hours or Salesforce net-new:

1. Document process (`pipeline-management`, `crm-integration`)
2. Read `references/implementation-partners.md`
3. Run 90-day pilot with scorecard (`hiring-agencies`)

### Phase 7 — Enterprise Motion (Salesforce / land-expand)

When enterprise or NRR-led growth is the motion, load `references/benioff-enterprise-playbook.md`:

- V2MOM cascade from company vision → GTM measures (`gtm-leadership`)
- Land opp + expansion opps on same Account (`templates/land-expand-account-plan.md`)
- CS health, renewal, and success criteria in CRM — not pipeline-only

### Phase 8 — Data Hygiene

| Rule | Implementation |
|---|---|
| No person without email | Required field / validation |
| No open deal without amount + close date | Stage validation |
| Duplicate detection | Email match; domain for companies |
| Stale deals | 60d same stage → task or auto-close policy |
| Enrich on create | Default for all inbound |

**Where it fails**

- Salesforce Leads in HubSpot.
- CRM before process.
- Two-way Clay sync.
- Salesforce at $500K ARR.
- Agency without playbook.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[crm-integration]]
- [[hubspot-setup]]
- [[salesforce-setup]]
- [[attio-setup]]
- [[pipeline-management]]
- [[leadmagic-toolkit]]
- [[clay-toolkit]]
- [[n8n-toolkit]]
- [[revops-tech-stack]]
- [[hiring-agencies]]
- [[saas-outcomes]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[crm-integration]]
- [[hubspot-setup]]
- [[salesforce-setup]]
- [[attio-setup]]
- [[pipeline-management]]
- [[leadmagic-toolkit]]
- [[clay-toolkit]]
- [[n8n-toolkit]]
- [[revops-tech-stack]]
- [[hiring-agencies]]
- [[saas-outcomes]]

### In

- [[Method Index]]
- [[deal-desk]]
