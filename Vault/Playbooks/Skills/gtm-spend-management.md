---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/gtm-spend-management.md`

# gtm-spend-management

GTM tool spend leaks through **personal cards**, **auto-renewals nobody owns**,

**Library:** [[LeadMagic gtm-skills]]

## How it does it

GTM tool spend leaks through **personal cards**, **auto-renewals nobody owns**,
and **one-off trials that become $800/mo**. Finance sees a Ramp statement;
RevOps sees 40 SaaS logos — neither has a **vendor roster** with owner, renewal
date, and cost per rep. The mistake: modeling TCO in a spreadsheet while
purchases bypass approval entirely.

This method operationalizes spend: **Ramp** (or equivalent) for cards + bill pay,
**approval matrix** by dollar tier, **virtual card per vendor** for GTM tools,
and a living **vendor spend register** synced to `gtm-tool-cost-model`.

TCO math → `gtm-tool-cost-model`. Contract terms → `vendor-contracts`.
Stack audit → `revops-tech-stack`. **Annual GTM budget (canonical opEx home):**
`references/gtm-budget-playbook.md` — this method owns **vendor/tool lines** inside that budget.

### Phase 1: Spend Control Plane (Ramp)

Load `references/ramp-playbook.md`.

| Capability | GTM use |
|---|---|
| **Physical card** | Events, travel, ad hoc |
| **Virtual card per vendor** | HubSpot, Clay, Gong — locked merchant |
| **Spend limits** | Per user / per department / per card |
| **Receipt policy** | Required >$25; auto-match to accounting |
| **Bill pay** | Annual SaaS invoices (Salesforce, ZoomInfo) |
| **Accounting sync** | QuickBooks, NetSuite, Xero — map GL codes |

**Ramp vs Brex (directional):**

| Factor | Ramp | Brex |
|---|---|---|

### Phase 2: Vendor Spend Register

Master list: `templates/vendor-spend-register.md`

Every GTM SaaS line item:

| Field | Why |
|---|---|
| Vendor | Legal name |
| Owner | RevOps / marketing / sales leader |
| Cost model | Seat / credit / platform |
| Annual $ | From `gtm-tool-cost-model` |
| Payment method | Ramp virtual card # / bill pay |
| Renewal date | 90-day alert |
| Auto-renew | Y/N + notice days |
| Seats active vs paid | True-down flag |

### Phase 3: Approval Matrix

Template: `templates/spend-approval-matrix.md`
Policy: `references/spend-governance.md`

| Annual spend | Approver | Required docs |
|---|---|---|
| <$2K | Manager + RevOps | 1-line business case |
| $2K–$10K | VP Sales / CMO + Finance | Stack overlap check |
| $10K–$50K | CRO/COO + Finance | TCO sheet + contract review |
| >$50K | CEO + board if material | `vendor-contracts` full procurement |

**Rules:**

- No new GTM tool without **owner** and **CRM integration plan**
- Trials must expire or convert — calendar kill date
- Shared cards forbidden — named virtual cards only

### Phase 4: GTM Tool Spend Categories

Map Ramp GL / accounting classes:

| Class | Examples | Owner |
|---|---|---|
| `GTM-Sales-Tools` | CRM, sequencer, Gong | RevOps |
| `GTM-Data` | Enrichment, Clay, **visitor ID / intent** (Clearbit/Breeze, RB2B, 6sense, Leadfeeder) | RevOps |
| `GTM-Marketing` | Ads, MA, events | Marketing |
| `GTM-Gifting` | Sendoso, Alyce | ABM / marketing |
| `GTM-Cloud` | AWS, n8n, warehouse | Engineering / RevOps |

Per-rep allocation: `gtm-tool-cost-model` cost-per-AE ÷ actual headcount monthly review.

### Phase 5: Virtual Card Architecture

Template: `templates/ramp-card-policy-gtm.md`

| Pattern | Setup |
|---|---|
| **One card per vendor** | Merchant lock; finance sees vendor in feed |
| **Department budget card** | Marketing ads — monthly cap |
| **Per-rep discretionary** | Rare; $50/mo max for trials only |
| **Gifting card** | Sendoso; monthly cap per `strategic-gifting` |

Rotate virtual card numbers on vendor churn or employee offboard.

### Phase 6: Renewal & Zombie Cleanup

**Quarterly spend review** (RevOps + Finance):

1. Export Ramp + vendor register
2. Flag: no login 90d, duplicate category, auto-renew <90d
3. True-down seats (`gtm-tool-cost-model`)
4. Negotiate via `vendor-contracts` before auto-renew hits

**Zombie signals:** Card charge with no owner; tool not in CRM integration map;
duplicate enrichment vendors.

### Phase 7: Ramp + Stack Audit Loop

**Where it fails**

- Ramp without register.
- Personal card reimbursement.
- One mega card for all SaaS.
- Approve tools outside stack audit.
- Ignore credit-based overages.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[gtm-tool-cost-model]]
- [[revops-tech-stack]]
- [[vendor-contracts]]
- [[financial-modeling]]
- [[campaign-governance]]
- [[strategic-gifting]]
- [[tool-selection-stack]]
- [[website-visitor-identification]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[gtm-tool-cost-model]]
- [[revops-tech-stack]]
- [[vendor-contracts]]
- [[financial-modeling]]
- [[campaign-governance]]
- [[strategic-gifting]]
- [[tool-selection-stack]]
- [[website-visitor-identification]]

### In

- [[Method Index]]
- [[analytics-toolkit]]
- [[campaign-governance]]
- [[customer-marketing]]
- [[gtm-operations]]
- [[saas-outcomes]]
- [[sequencing-toolkit]]
- [[solo-founder-gtm]]
- [[strategic-gifting]]
- [[support-toolkit]]
- [[website-visitor-identification]]
