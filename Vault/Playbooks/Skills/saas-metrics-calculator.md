---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/saas-metrics-calculator.md`

# saas-metrics-calculator

SaaS metrics answer whether your business model works. The mistake: cherry-picking

**Library:** [[LeadMagic gtm-skills]]

## How it does it

SaaS metrics answer whether your business model works. The mistake: cherry-picking
the metric that makes you look good (usually ARR growth) and ignoring the metric
that tells the truth (usually churn or CAC payback). This method calculates all
key metrics from minimal inputs, applies stage-aware benchmarks, diagnoses which
lever to pull first, and produces board-ready, investor-ready output. Every
formula is documented. Every benchmark is sourced. For **exit weight by buyer
type**, load `references/metric-definitions-exit-weight.md`.

### Phase 1: Input Collection

**Minimum inputs needed (these 10 numbers):**

| # | Input | Where to Find It |
|---|---|---|
| 1 | Current MRR | Stripe/Chargebee/Recurly dashboard |
| 2 | Last month's MRR | Same source, prior period |
| 3 | Paying customers (current) | Billing system |
| 4 | New customers acquired (month) | CRM — opportunity closed-won |
| 5 | Customers lost (month) | CRM — opportunity closed-lost (churn reason) |
| 6 | Expansion MRR added (month) | Billing system — upgrades |
| 7 | Contraction MRR (month) | Billing system — downgrades |
| 8 | Churned MRR (month) | Billing system — cancellations |
| 9 | Total S&M spend (month, fully loaded) | Accounting system |

### Phase 2: Calculation

Calculate all 18 metrics using the formulas above. Present in three buckets:
1. Revenue & Growth (MRR, ARR, ARPA, ARR/Employee)
2. Retention & Health (Churn, NRR, GRR, Quick Ratio)
3. Efficiency & Unit Economics (LTV, CAC, LTV:CAC, CAC Payback, Magic Number,
Burn Multiple, Rule of 40)

### Phase 3: Stage-Aware Benchmarking

| Metric | Pre-Seed | Seed ($500K-2M) | Series A ($2-10M) | Series B ($10-50M) | Growth ($50M+) |
|---|---|---|---|---|---|
| **YoY Growth** | N/A (PMF) | 100-300%+ | 80-150% | 50-100% | 30-50% |
| **NRR** | >100% (aspirational) | >100% | >105% | >110% | >115% |
| **GRR** | >80% | >85% | >88% | >90% | >92% |
| **Logo Churn (mo)** | <3% | <2.5% | <2% | <1.5% | <1% |
| **LTV:CAC** | >3x | 3-5x | 3-5x | 3-5x | 4-6x |
| **CAC Payback (mo)** | <12 | <12 | <12 | <15 | <18 |
| **Magic Number** | >0.5 | >0.75 | >0.75 | >0.75 | >1.0 |
| **Burn Multiple** | >3x (investing) | <2x | <1.5x | <1.5x | <1x |
| **Rule of 40** | N/A | >20% | >30% | >35% | >40% |
| **Gross Margin** | >70% | >72% | >75% | >75% | >78% |

### Phase 4: Diagnosis and Recommendations

**Diagnostic decision tree:**

1. **If Churn > 2% monthly:** Fix retention before scaling growth. High churn
makes every marketing dollar less valuable. Root cause: onboarding, product
gaps, or wrong ICP.
2. **If CAC Payback > 18 months:** Fix GTM efficiency before adding headcount.
Root cause: low conversion rates, undersized ACV, or expensive channels.
3. **If NRR < 100%:** You're leaking revenue faster than you can fill. Fix
expansion (upsells, cross-sells) before hiring more SDRs.
4. **If Magic Number < 0.5:** Stop spending on growth. Fix conversion rates,
target better ICP, or increase ACV.
5. **If Burn Multiple > 2x:** You're burning too much per dollar of growth.
Either growth is too slow or costs are too high. PE and late-stage buyers

**Where it fails**

- Raw-revenue LTV.
- Under-counting CAC.
- Mixing time periods.
- Company-wide averages hiding problems.
- Ignoring the Burn Multiple.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[financial-modeling]]
- [[gtm-metrics]]
- [[pricing-strategy]]
- [[churn-prevention]]
- [[expansion-selling]]
- [[board-meeting-prep]]
- [[saas-outcomes]]
- [[exiting-company]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[financial-modeling]]
- [[gtm-metrics]]
- [[pricing-strategy]]
- [[churn-prevention]]
- [[expansion-selling]]
- [[board-meeting-prep]]
- [[saas-outcomes]]
- [[exiting-company]]

### In

- [[Method Index]]
- [[board-meeting-prep]]
- [[building-saas]]
- [[exiting-company]]
- [[expansion-selling]]
- [[financial-modeling]]
- [[fundraising-strategy]]
- [[gtm-metrics]]
- [[investor-updates]]
- [[plg-strategy]]
- [[roi-calculator]]
- [[saas-outcomes]]
- [[soc2-compliance]]
- [[solo-founder-gtm]]
- [[vc-outreach]]
