---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/gtm-operations.md`

# gtm-operations

Most failed RevOps builds share one failure mode: the function is stood up as

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most failed RevOps builds share one failure mode: the function is stood up as
an org-chart change rather than an operational integration. Gartner's
definition is precise — RevOps is a coalition of GTM stakeholders whose
individual functions stay separate but whose operations (data, process, KPIs)
are integrated across sales, marketing, and customer success. The mistake this
skill prevents is treating RevOps as a re-org when it is an infrastructure
build.

Gartner's outcome data makes the case: companies at advanced RevOps maturity
are 2× as likely to exceed revenue goals and 2.3× as likely to exceed profit
goals compared to companies at developing or intermediate maturity. By 2024,
75% of the highest-growth companies had deployed a RevOps model, up from fewer
than 30% in 2021. Centralized RevOps grew from 15% to 40% of B2B organizations
between Forrester's 2019 and 2021 surveys.

### Phase 1: Maturity Assessment

Before building, measure where you are using Gartner's three maturity stages:

| Stage | Signals | Outcome expectation |
|---|---|---|
| **Developing** | Spreadsheets, tribal knowledge, no shared KPIs | Baseline |
| **Intermediate** | CRM configured, processes documented, RevOps team of 1-2 | Moving toward aligned reporting |
| **Advanced** | Processes enforced in systems, predictive analytics, RevOps as strategic partner | 2× revenue goal attainment; 2.3× profit goal attainment (Gartner) |

The gap from developing to intermediate is a data and process problem. The gap
from intermediate to advanced is a systems-enforcement and analytics problem.
Build toward advanced incrementally — skipping intermediate produces a
fragile stack.

### Phase 2: Process Design (Bowtie-Mapped)

Document the six core GTM processes. Each maps to a Winning by Design bowtie
stage so the process owner can trace every handoff to a revenue outcome:

1. **Lead-to-Account** (pre-acquisition stage): How a lead becomes an account
in CRM. Deduplication rules, company hierarchy, account ownership. SLA:
matched within 24 hours of creation.
2. **Lead Routing** (acquisition stage): Round-robin vs territory vs
account-based routing. Speed-to-lead targets by source. Unrouted lead SLA:
4 business hours.
3. **Opportunity Management** (close stage): Stage definitions with entry and
exit criteria. Required fields per stage. Forecasting categories. No stage
advancement without required data in CRM.
4. **Quote-to-Cash** (close stage): CPQ, pricing approval thresholds, contract

### Phase 3: Data Model and Governance

**Core CRM objects:** Lead, Contact, Account, Opportunity.

**Data quality per DAMA-DMBOK — six dimensions applied to CRM:**

- **Completeness:** Required fields enforced at each stage gate; no null
company name, email, or owner on active records.
- **Uniqueness:** Duplicate detection on email domain + company name; merge
policy documented and enforced by a named owner.
- **Timeliness:** Enrichment runs within 48 hours of record creation; stale
records (90+ days no activity) flagged in a hygiene dashboard.
- **Validity:** Picklists for all critical dimensions (stage, lead source, loss
reason) — no free-text fields in key reporting columns.
- **Accuracy:** Enrichment provider cross-checks CRM-entered data; discrepancies
flagged for human review, not auto-overwritten.

### Phase 4: Operating Cadence

| Cadence | Audience | Purpose |
|---|---|---|
| Daily | Reps + SDRs | Pipeline dashboard, open tasks, dial metrics |
| Weekly | Manager + reps | Pipeline review; forecast call (leadership) |
| Monthly | RevOps + leadership | QBR prep, territory review, compensation |
| Quarterly | All GTM | Full QBR, territory planning, quota setting, tool audit |

Forrester's warning: quarterly targets must not crowd out longer-horizon
investments. Each monthly review should include both a tactical metrics block
and a capability roadmap update.

### Phase 5: Tech Stack by ARR Stage

| ARR | CRM | Enrichment | Sequencing | Analytics |
|---|---|---|---|---|
| <$1M | HubSpot (free) or Attio | LeadMagic, Apollo | Smartlead or Instantly | GA + CRM reports |
| $1–5M | HubSpot (paid) or Salesforce | LeadMagic + Clay waterfall | Outreach or Salesloft | CRM dashboards + Gong |
| $5M+ | Salesforce | Clay waterfall + enrichment ops | Outreach/Salesloft | Data warehouse + BI + Clari |

Full stack design and audit process: see `revops-tech-stack` skill.

### Phase 6: GTM Project Management (Canonical Home)

Load `references/gtm-project-management-playbook.md` for full detail.

**Project types:** campaign launch, tool rollout, QBR prep, onboarding cohort,
vendor evaluation. Default to **lightweight PM** (<$20M ARR): one-page charter,
weekly 15-min standup, 3–5 milestones. Heavyweight when compliance or CRM
replacement demands phase gates.

**Status cadence:**
- Weekly: four questions (shipped, blocked, due, scope change) — async Slack OK
- Monthly: portfolio review — max ~5 active projects per RevOps FTE
- Milestones: On track / At risk / Blocked / Done (with dates)

**Organizing work:** SSOT per layer — tasks in PM tool, playbooks in docs, records
in CRM, metrics in dashboards. See `references/gtm-organization-principles.md`.
Naming for campaigns links to `campaign-governance` (no duplicate UTM spec).

**Where it fails**

- Treating RevOps as a re-org.
- Vague data quality standards.
- Processes documented but not enforced.
- Sacrificing long-term capability investment for quarterly targets.
- Projects without RACI or DRI.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[revops-tech-stack]]
- [[gtm-tool-cost-model]]
- [[gtm-spend-management]]
- [[crm-integration]]
- [[pipeline-management]]
- [[gtm-metrics]]
- [[campaign-analytics]]
- [[campaign-governance]]
- [[gtm-leadership]]
- [[revenue-team-onboarding]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[revops-tech-stack]]
- [[gtm-tool-cost-model]]
- [[gtm-spend-management]]
- [[crm-integration]]
- [[pipeline-management]]
- [[gtm-metrics]]
- [[campaign-analytics]]
- [[campaign-governance]]
- [[gtm-leadership]]
- [[revenue-team-onboarding]]

### In

- [[Method Index]]
- [[campaign-governance]]
- [[gtm-leadership]]
