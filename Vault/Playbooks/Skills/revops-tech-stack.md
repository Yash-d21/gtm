---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/revops-tech-stack.md`

# revops-tech-stack

Audit CRM, enrichment, and sequencers.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Scott Brinker's annual MarTech Landscape has tracked vendor count from roughly
150 in 2011 to more than 15,000 by 2025 — a 100× proliferation that puts every
B2B company under constant pressure to add tools, not consolidate them. The
average B2B company uses 15+ GTM tools; most are underutilized or redundant.
This method prevents the most expensive outcome of tool sprawl: a stack where
every tool functions in isolation and the revenue motion is unmeasurable because
data lives in a dozen disconnected places.

The design principle, from Winning by Design's Revenue Architecture, is that
every tool in the stack must instrument a stage of the bowtie funnel —
acquisition, activation, close, onboard, expand, renew. Tools that cannot be
mapped to a documented process stage are candidates for elimination. Gartner's
guidance for advanced-maturity RevOps teams includes inventorying all sales,
marketing, and CS technology and eliminating redundant tooling as step one of
any ops improvement program.

### Phase 1: Stack Audit

Inventory every tool in the GTM motion. For each tool, record:

| Field | Description |
|---|---|
| Tool name | Vendor + product name |
| Category | CRM, enrichment, sequencing, CI, forecasting, etc. |
| Annual cost | Full contract value |
| Owner | Named individual responsible for the tool |
| Monthly active users | Unique users in last 30 days |
| Utilization % | MAU ÷ total licensed seats |
| CRM integration | Yes / No / Partial |
| Bowtie stage | Which funnel stage the tool instruments |
| Renewal date | Contract renewal month |

Categories to audit: CRM, enrichment, **visitor identification / intent**
(company vs person deanonymization), sequencing, conversation intelligence,

### Phase 2: Consolidation Analysis

Score each tool on five dimensions to build a keep/consolidate/cut
recommendation:

- **Utilization:** MAU ÷ licensed seats. Below 50% is a consolidation signal.
- **Overlap:** Two or more tools in the same category without documented
differentiation is a red flag.
- **Integration:** No CRM integration means data lives outside the single
source of truth — a structural liability.
- **Cost per active user:** Annual cost ÷ MAU. Above $200/month/user without
documented ROI is a cut signal.
- **Switching cost:** Deeply integrated tools (Salesforce, Outreach) cost
3-6 months to replace; point solutions (Calendly) cost one week.

Consolidation target: 15-25% reduction in GTM tool spend, computed from the
actual audit numbers — not asserted before the audit is run. See
`references/framework-notes.md` for the consolidation decision matrix and

### Phase 3: Target-State Architecture by ARR

Every retained tool maps to exactly one bowtie stage. Each category has exactly
one owner tool in the target state.

**< $1M ARR — Minimum viable stack:**
- CRM: HubSpot (free) or Attio
- Enrichment: LeadMagic, Apollo
- Sequencing: Smartlead or Instantly
- Analytics: Google Analytics + CRM reports
- Calendar/booking: Calendly

**$1–5M ARR — Scaled stack:**
- CRM: HubSpot (paid) or Salesforce Essentials
- Enrichment: LeadMagic + Clay waterfall
- Sequencing: Outreach or Salesloft
- Conversation intelligence: Gong or Chorus
- Analytics/BI: CRM dashboards + Looker or Metabase

### Phase 4: Integration Architecture

The CRM is the single source of truth. Every data flow reads from or writes to
the CRM; no closed loops between non-CRM tools.

- **Enrichment → CRM:** Clean, enriched records flow automatically within
48 hours of creation.
- **CRM → Sequencing:** Accounts and contacts assigned to sequences carry CRM
context (stage, persona, industry).
- **Sequencing → CRM:** Activity logged back — emails sent, calls made, replies
received, meetings booked.
- **CRM → Analytics:** Pipeline and activity data feeds the BI layer.
- **iPaaS layer:** Bridges tools without native CRM connectors; every
integration has a named owner and a documented data contract (source,
destination, field mapping, sync frequency).

### Phase 4b: Customer & Prospect Data Boundaries (GTM)

RevOps owns **where customer and prospect data may live** in the stack — not
encryption design.

| Rule | Why |
|---|---|
| CRM is system of record for GTM-sourced contacts | Sequencers and enrichment are spokes |
| No customer PII in outbound tools beyond lawful prospecting fields | Sequences are not file shares |
| Bulk exports require owner + retention date | Audit trail for enterprise buyers |
| Enrichment credits gated per role | Prevents shadow list hoarding |

When sales or CS exchanges files with customers (imports, POC data), route
through `references/gtm-data-exchange-playbook.md` — not ad hoc Slack/email.
Checklist → `deal-desk/templates/customer-data-exchange-checklist.md`.
Rep hygiene → `references/gtm-security-hygiene-basics.md`.

### Phase 4c: Stack Migration & Rollout Projects

Tool changes are GTM projects — not side quests between tickets.

1. **Charter** — `gtm-operations` → the `gtm-operations` skill (gtm-project-charter.md)
2. **RACI** — the `gtm-operations` skill (raci-matrix-template.md) Example 2 (CRM Migration) or
Example 4 (Vendor Evaluation); RevOps Lead **Accountable** on mapping,
integrations, and cutover
3. **Milestones** — audit complete → sandbox UAT → training → cutover → day-30 adoption
4. **PM tool** — ClickUp RevOps Projects Folder + Gantt (`clickup-gtm-workspace.md`)
5. **Spend** — `gtm-spend-management` approval before POC contracts

Do not add vendors from Phase 1 without a named project DRI and bowtie-stage owner.

### Phase 5: Cost Optimization

- **Consolidation:** Replace 3-4 overlapping point solutions with one platform.
HubSpot's paid tiers can replace 5-7 point solutions at $1-5M ARR.
- **License audit:** Remove departed-employee seats; downgrade active-but-not-
admin seats to viewer/read-only.
- **Contract negotiation:** Multi-year commits typically produce 20-30%
discounts; ramp pricing (lower year one, scales with usage) protects early
runway.
- **Savings baseline:** Compute 15-25% savings from audit actuals (cost per
active user × redundant or unused seats) — commit to a target only after the
audit data supports it.

**Where it fails**

- Adding tools before auditing existing ones.
- Tool decisions driven by tool fashion, not operating model.
- CRM disconnected from the integration hub.
- Asserting savings targets before running the audit.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[gtm-tool-cost-model]]
- [[crm-integration]]
- [[campaign-analytics]]
- [[clay-toolkit]]
- [[n8n-automation]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[gtm-tool-cost-model]]
- [[crm-integration]]
- [[campaign-analytics]]
- [[clay-toolkit]]
- [[n8n-automation]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[campaign-governance]]
- [[crm-toolkit]]
- [[customer-onboarding]]
- [[gtm-operations]]
- [[gtm-role-descriptions]]
- [[gtm-spend-management]]
- [[gtm-tool-cost-model]]
- [[hiring-by-role]]
- [[revenue-team-onboarding]]
- [[tool-selection-stack]]
- [[website-visitor-identification]]
