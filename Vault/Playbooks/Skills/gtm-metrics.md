---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/gtm-metrics.md`

# gtm-metrics

GTM Metrics establishes the canonical measurement framework for evaluating go-to-market health. The core principle: most SaaS companies measure the wrong things or measure the right things incorrectly.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

GTM Metrics establishes the canonical measurement framework for evaluating go-to-market health. The core principle: most SaaS companies measure the wrong things or measure the right things incorrectly. They track MRR without segmenting by cohort, calculate CAC without fully loading costs, and report NRR without distinguishing expansion from contraction. This method prevents the existential mistake of running a GTM organization on bad math.

The non-obvious rule: every SaaS metric is stage-dependent. A 3-month CAC payback is spectacular at the enterprise level and mediocre in SMB. A 90% NRR is catastrophic for enterprise SaaS and acceptable for SMB. Benchmarks are meaningless without stage context. This method applies stage-aware benchmarking to every metric.

This method produces a complete GTM Metrics Dashboard including: the 6-metric core stack with stage-aware benchmarks, a Winning by Design GTM Index assessment scoring the organization 1-10 across 6 models, pipeline velocity analysis with bottleneck identification, cohort trend charts, and a board-ready executive summary with red/yellow/green status indicators.

### Phase 1: Intake

Gather required information from the user. Ask all questions at once. Do not proceed until all answers are received.

Required intake questions:

1. **Company context**: Current ARR, growth rate, funding stage (seed, Series A, B, C+, bootstrapped), primary GTM motion (product-led, sales-led, hybrid), average ACV, target customer profile (SMB, mid-market, enterprise).

2. **Data access**: Can you provide CRM export (opportunities), financial data (S&M spend), billing data (MRR by customer), and headcount? What time period? (Minimum 12 months.)

3. **Metric purpose**: What decision is this analysis informing? (Board meeting, fundraising, operational planning, team restructuring, budget allocation?)

4. **Prior metrics**: Have you calculated these metrics before? If yes, what were the values and what methodology was used? This avoids restating conflicting numbers.

5. **Segmentation needs**: Do you need metrics segmented by: customer segment, geography, product line, acquisition channel, cohort (vintage)?

6. **Benchmark comparison**: Do you want comparison to industry benchmarks? If yes, confirm stage and segment for appropriate benchmark selection.

### Phase 2: Data Assembly and Validation

Assemble and validate all metric inputs:

1. **Revenue data validation**:
- Reconcile CRM revenue with billing system revenue — they must match within 2%.
- Classify revenue by type: new customer MRR, expansion MRR, contraction (downgrade) MRR, churned MRR.
- Verify ARR calculation: MRR × 12 (do not include non-recurring revenue in ARR).

2. **S&M spend assembly**:
- Fully-loaded cost basis: base salary + commission/bonus + benefits (30% load) + tools + training + travel for all revenue team members.
- Classify spend: people cost, program spend (events, ads, content), tools/software, agency/vendor.
- Allocate spend: direct acquisition cost vs brand/demand gen vs enablement.
- Period alignment: match spend period to customer acquisition period (trailing 12 months recommended).

3. **Pipeline data standardization**:
- Normalize CRM stage definitions across the dataset. Map all historical stages to a standard framework: Prospecting → Qualification → Discovery → Evaluation → Negotiation → Closed Won/Lost.

### Phase 3: Core Metric Stack Calculation

Calculate the complete 6-metric core stack:

**Metric 1: Pipeline Velocity**

Pipeline velocity measures how quickly revenue moves through your pipeline.

Where:
- Qualified Opportunities: count of opportunities that entered the pipeline in the period
- Average Deal Size: mean ACV of closed-won deals in the period
- Win Rate: closed-won ÷ (closed-won + closed-lost) for the period
- Sales Cycle Length: median days from opportunity creation to close (won only)

Calculate for each quarter. Also calculate by segment and by acquisition channel.

**Diagnostic thresholds for velocity components**:
- Win rate < 15% → qualification or competitive positioning problem
- Sales cycle > 90 days for ACV < $25K → process inefficiency or poor qualification

### Phase 4: Winning by Design GTM Index Scoring

Score the GTM organization 1-10 across the 6 WbD models:

**Model 1: Revenue Model (1-10)**
How do you monetize? Scoring criteria:
- 1-3: Revenue undefined. No clear pricing. Giving product away.
- 4-5: Simple pricing exists but not optimized. One-size-fits-all.
- 6-7: Tiered pricing with clear value metrics. Usage-based or seat-based aligned to value.
- 8-9: Pricing optimized by segment. Value-based pricing. Expansion built into pricing.
- 10: Revenue model is competitive advantage. Pricing drives land-and-expand. Customers self-select into higher tiers.

**Model 2: Data Model (1-10)**
How do you measure? Scoring criteria:
- 1-3: No CRM or spreadsheet only. No pipeline visibility. Metrics guessed.
- 4-5: CRM exists but data quality poor. Pipeline not trusted. Key metrics tracked manually.

### Phase 5: Cohort Trend Analysis

Build cohort views to separate signal from noise:

1. **Revenue cohort chart**: For each monthly cohort, plot MRR over the first 12-24 months. This reveals whether newer cohorts are performing better or worse than older cohorts at the same maturity.

2. **CAC payback by cohort**: How quickly does each cohort pay back CAC? Are newer cohorts paying back faster (efficiency improving) or slower (efficiency declining)?

3. **Logo retention by cohort**: What % of customers from each cohort are still active at month 12, 24, 36? Are retention rates improving or declining?

4. **NRR by cohort vintage**: Do older cohorts expand more (product stickiness increases with tenure) or contract (product loses relevance over time)?

5. **Channel cohort performance**: If cohorts can be tagged by primary acquisition channel, compare cohort performance by channel. This reveals which channels produce the best long-term customers, not just the cheapest acquisition.

### Phase 6: Dashboard Assembly and Benchmarking

Build the final dashboard with benchmarks:

1. **Core metric table**: Each of the 6 metrics with: current value, previous period value, quarter-over-quarter trend, stage-appropriate benchmark, benchmark comparison (above/below/at benchmark), and RAG status (green/yellow/red).

2. **GTM Index radar chart**: Visual representation of the 6 model scores. Identify the lowest-scoring models as priority improvement areas.

3. **Pipeline waterfall**: Starting pipeline → new opportunities → won → lost → ending pipeline. Shows pipeline generation and conversion health in one view.

4. **Executive summary** (board-ready):
- 3-sentence GTM health assessment
- Top 3 metrics performing above benchmark
- Top 3 metrics requiring attention
- Key cohort insight (single most important trend)
- Recommended action for the next quarter

**Where it fails**

- Calculating LTV without gross margin.
- Using unloaded CAC.
- Mixing monthly and annual metrics.
- Comparing NRR across different segments.
- Interpreting Magic Number without considering sales cycle.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[campaign-analytics]]
- [[attribution]]
- [[saas-metrics-calculator]]
- [[pipeline-management]]
- [[saas-outcomes]]
- [[financial-modeling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[campaign-analytics]]
- [[attribution]]
- [[saas-metrics-calculator]]
- [[pipeline-management]]
- [[saas-outcomes]]
- [[financial-modeling]]

### In

- [[Method Index]]
- [[1p-tagging-pixels]]
- [[analytics-toolkit]]
- [[attribution]]
- [[campaign-governance]]
- [[cs-analytics-dashboards]]
- [[event-analytics]]
- [[gtm-operations]]
- [[paid-advertising]]
- [[pipeline-management]]
- [[proactive-alerts]]
- [[revenue-forecasting]]
- [[saas-metrics-calculator]]
- [[tracking-plan]]
