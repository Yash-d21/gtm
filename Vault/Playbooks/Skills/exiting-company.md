---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/exiting-company.md`

# exiting-company

Companies are bought, not sold. The best exits happen when a strategic or financial

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Companies are bought, not sold. The best exits happen when a strategic or financial
buyer identifies you as the solution to their problem — not when you announce
a sale. This method covers **valuation drivers by buyer type**, diligence-ready
metrics, and the 12–24 month runway most exits require.

**Not legal or tax advice.** Use qualified counsel for transactions, earnouts,
and cap table mechanics (`equity-management`, `legal-for-founders`).

### Phase 0: Exit Optionality Gate

Score whether exit is realistic vs distraction before M&A prep. Load
`saas-outcomes/references/exit-potential-scorecard.md`:

- **<3.0 avg:** Fix retention and concentration — exit is distraction
- **3.0–3.9:** Passive readiness only (metrics pack, relationships)
- **≥4.0:** Proceed with Phase 2–4 readiness

### Phase 1: Valuation Drivers by Buyer Type

Load `references/valuation-drivers.md` and `saas-outcomes/references/exit-metrics-matrix.md`.

| Buyer type | Metrics they weight | Red flags |
|---|---|---|
| **Strategic** | Product fit, customer overlap, talent | Customer concentration; IP gaps |
| **PE** | EBITDA, NRR >110%, predictable renewals, efficient GTM | High burn; founder dependency |
| **Acqui-hire / small M&A** | Team, tech (Latka sub-$10M ARR) | No product velocity |
| **Bootstrap acquirer** | Profitability, clean cap table, low churn | Messy books; cap disputes |

**Scale thresholds (planning):** $1M ARR acqui-hire possible; $5M strategic
interest; $10M+ serious conversations; $20M+ banker-led if inbound.

**Multiples (indicative):** Strategic 5–15x ARR; PE 8–12x ARR or 15–25x EBITDA;
bootstrap 4–8x ARR or 3–6x SDE. See `templates/valuation-sensitivity-table.md`.

### Phase 2: Due Diligence Package

Prepare before anyone asks. Load `references/due-diligence-metrics-pack.md`.

**Financial:** 36 mo P&L; ARR bridge; cohort NRR/GRR; fully loaded CAC/LTV
**Legal:** Cap table; IP assignments (contractors critical); material contracts
**Technical:** SOC2 or equivalent; architecture; DR
**Commercial:** Concentration; churn reasons; documented playbook

### Phase 3: 12–24 Month Runway

Load `references/buyer-readiness-checklist.md` and `templates/exit-readiness-scorecard.md`.

| Phase | Focus |
|---|---|
| Months 1–6 | Cap table, IP, metrics pack, concentration plan |
| Months 7–12 | NRR trend, GTM repeatability, founder dependency ↓ |
| Months 13–18 | Market signals, partnerships, data room 80% |
| Months 19–24 | Counsel, LOI, diligence (60–90 days), close (30–60 days) |

### Phase 4: Exit Options

| Option | Valuation basis | Typical timeline |
|---|---|---|
| Strategic acquisition | ARR × growth + synergy | 6–12 months |
| PE (majority) | EBITDA + ARR growth | 4–8 months |
| Bootstrap sale (MicroAcquire/GetLatka) | ARR/SDE, churn | 3–6 months |
| Acqui-hire | Team value | 2–4 months |
| IPO | $100M+ ARR, Rule of 40 | 12–18 months |

Cross-ref: `saas-outcomes/references/bootstrap-vs-vc-paths.md` for hold vs sell.

### Phase 5: Deal Structure — Earn-Outs & Deferred Consideration

When LOI includes earn-out, seller note, or rollover — **model cash at close first**,
not headline EV. Load `references/negotiating-earn-out.md`:

| Topic | Founder sensibility |
|---|---|
| **When fair** | Real diligence gap; metrics you already run; want to stay 18–24 mo |
| **When trap** | >40% at risk; buyer controls OpEx; vague metrics; at-will + forfeiture |
| **Typical at risk** | 15–40% mid-market; bootstrap sales often lower earn-out % |
| **Walk** | Cash at close below floor; >50% at risk without audit/carve-outs |

**Negotiation artifacts:** `templates/earn-out-term-sheet-review.md` (worksheet),
`templates/valuation-sensitivity-table.md` (hold vs sell + deferred scenarios).

**Related structures (high level):**
- **Retention bonus** — time-based; prefer separate from performance earn-out

**Where it fails**

- Missing IP assignments.
- Customer concentration.
- Founder dependency.
- Optimizing ARR before NRR.
- Shopping the company.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[saas-outcomes]]
- [[saas-metrics-calculator]]
- [[financial-modeling]]
- [[fundraising-strategy]]
- [[equity-management]]
- [[soc2-compliance]]
- [[investor-updates]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[saas-outcomes]]
- [[saas-metrics-calculator]]
- [[financial-modeling]]
- [[fundraising-strategy]]
- [[equity-management]]
- [[soc2-compliance]]
- [[investor-updates]]

### In

- [[Method Index]]
- [[board-meeting-prep]]
- [[investor-updates]]
- [[saas-metrics-calculator]]
- [[saas-outcomes]]
