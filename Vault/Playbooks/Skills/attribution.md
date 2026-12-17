---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/attribution.md`

# attribution

Attribution answers the existential marketing question: which of our activities actually produce revenue? The core principle is that single-touch attribution lies. First-touch attribution over-credits awareness channels.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Attribution answers the existential marketing question: which of our activities actually produce revenue? The core principle is that single-touch attribution lies. First-touch attribution over-credits awareness channels. Last-touch attribution over-credits bottom-of-funnel conversion channels. Both lead to systematically bad investment decisions — over-funding channels that appear in the credited position and starving channels that create the conditions for conversion.

The non-obvious rule: the "best" attribution model depends on your GTM motion. Product-led growth companies should weight product-qualified signals higher. Sales-led companies should weight sales engagement higher. Channel-led companies should weight partner influence. There is no universal attribution model — only the model that matches how your customers actually buy.

This method produces: a Multi-Touch Attribution Model Report comparing 4-6 attribution models on revenue credit allocation, channel ROI calculations with cost and revenue attribution, a UTM governance framework with taxonomy and enforcement rules, a source-of-truth reporting structure, and optimization recommendations for budget reallocation.

### Phase 1: Intake

Gather required information from the user. Ask all questions at once. Do not proceed until all answers are received.

Required intake questions:

1. **GTM motion**: What is your primary GTM motion? (Product-led growth, sales-led, channel/partner-led, marketing-led, hybrid?)
2. **Average sales cycle**: How long from first touch to closed-won? (30 days, 90 days, 180 days, 12+ months?) This determines the lookback window.
3. **Buying group size**: How many people typically influence a purchase? (Single decision-maker, 3-5 person committee, 6+ enterprise buying group?) Determines person-level vs account-level attribution.
4. **Channel mix**: What channels are active? (Outbound email, inbound/content, paid ads, events, partners, referrals, social, direct, product-led?)
5. **Data sources**: Where are touchpoints tracked? (CRM, marketing automation, product analytics, ad platforms, webinar platform?)
6. **Current attribution**: What attribution model, if any, is currently in use? What metrics does marketing currently report? What does sales report?
7. **UTM status**: Are UTMs consistently applied? Is there a UTM taxonomy documented? Who enforces it?
8. **Budget data**: Can you provide spend data by channel for the analysis period?

### Phase 2: UTM Governance and Hygiene Audit

UTM parameters are the foundation of attribution accuracy. Bad UTMs = bad attribution.

1. **UTM taxonomy design** — enforce the standard 5 parameters:
- `utm_source`: The platform/site sending traffic (google, linkedin, hubspot, marketo, outreach). Must be a controlled value from an approved list.
- `utm_medium`: The marketing medium (cpc, organic_social, email, display, referral, partner, event). Must be a controlled value.
- `utm_campaign`: The specific campaign name. Use a consistent naming convention: `[quarter]-[channel]-[audience]-[offer]-[variant]`. Example: `q1-2024-email-enterprise-compliance-toolkit-v2`.
- `utm_content`: What was clicked (cta-text, banner-blue, subject-line-test-a). Used for A/B testing within campaigns.
- `utm_term`: Search keywords (only for paid search). Optional.

2. **UTM hygiene audit** — scan all URLs for common errors:
- Missing `utm_source` (most common error — without it, traffic is "direct")
- Inconsistent source naming: "linkedin," "LinkedIn," "linkedin.com," "LinkedIn Ads" are 4 different sources.
- Using `utm_medium=cpc` for non-paid traffic
- Spaces in UTM values (should use hyphens or underscores, never spaces)

### Phase 3: Touchpoint Data Assembly

Build the unified touchpoint timeline:

1. **Define the touchpoint taxonomy** — categorize every interaction:
- **Marketing touches**: Email click, content download, webinar attendance, ad click, website visit, form fill, social engagement, event booth visit.
- **Sales touches**: Sales email, sales call, meeting held, demo delivered, proposal sent, LinkedIn connection/inmail.
- **Product touches**: Signup, activation event, invite team member, upgrade feature usage, PQL trigger.
- **Partner touches**: Partner referral, co-marketing event, marketplace listing click.

2. **Build touchpoint timelines** for each opportunity:
- For every closed-won and closed-lost opportunity, assemble all touchpoints from first interaction to close date.
- Each touchpoint records: timestamp, channel, touch type, campaign association, and whether it was marketing or sales initiated.
- For account-level attribution: roll up all contacts under the account and create a merged timeline.

3. **Define the attribution window (lookback period)**:
- Standard: 90 days for SMB (shorter sales cycles), 180 days for mid-market, 365 days for enterprise.

### Phase 4: Multi-Touch Attribution Model Construction

Build and compare multiple attribution models:

**Model 1: First-Touch Attribution**
- 100% of credit to the very first touch.
- Best for: understanding which channels create awareness and initial interest.
- Worst for: understanding which channels close deals.
- Bias: over-credits top-of-funnel channels (content, social, ads).

**Model 2: Last-Touch Attribution**
- 100% of credit to the touch immediately before opportunity creation or deal close.
- Best for: understanding which channels drive conversion.
- Worst for: understanding the full buyer journey.
- Bias: over-credits bottom-of-funnel channels (direct, branded search, sales outreach).

**Model 3: Linear Attribution**

### Phase 5: Model Comparison and Selection

Compare attribution models side by side:

1. **Revenue attribution by channel** across all models:
- Create a matrix: channels as rows, models as columns, cell = % of total revenue attributed.
- Calculate variance: for each channel, what's the range between the most and least generous model?
- Channels with wide variance are sensitive to model choice — important to get right.
- Channels with narrow variance are robust — model choice doesn't matter much.

2. **Model selection criteria**:
- **GTM motion fit**: Sales-led → W-shaped or U-shaped (both marketing and sales get credit). Product-led → time-decay (product activation signals should weight highest). Marketing-led → linear or U-shaped (full funnel view).
- **Data completeness**: If you can't reliably identify first touch (cookie gaps, long history), don't use first-touch or U-shaped. If you can't identify lead creation moment, don't use W-shaped.
- **Stakeholder alignment**: The model both marketing and sales agree on is better than the "correct" model only marketing trusts. Attribution is as much political as analytical.
- **Simplicity**: A linear model that everyone understands and acts on beats a custom algorithmic model that nobody trusts or can explain.

3. **Recommend a primary model** with justification. Also report 1-2 comparison models so stakeholders see the sensitivity.

### Phase 6: Channel ROI Calculation

Calculate return on investment by channel:

1. **Channel cost assembly** — collect all costs per channel:
- People cost: fully loaded salary for team members dedicated to the channel
- Media spend: ad spend, sponsorship, content promotion
- Tool cost: channel-specific tools (Apollo for outbound, SEMrush for SEO, webinar platform)
- Content cost: content created specifically for the channel
- Agency/vendor cost: external support for the channel
- Event cost: travel, booth, sponsorship, swag for event channel

2. **Channel revenue attribution** — using the selected primary model:
- For each channel, sum attributed revenue from closed-won deals in the analysis period.
- Separate new customer revenue from expansion revenue (different channels may drive each).

3. **Channel ROI calculation**:

### Phase 7: Source-of-Truth Reporting

Build the reporting structure that all teams align around:

1. **Single source of truth** — designate one system as authoritative:
- CRM for revenue numbers (opportunities, deal amounts, close dates)
- Marketing automation for campaign costs and marketing touches
- Unified attribution report for channel credit allocation
- Document the data flow: which system feeds which metric

2. **Reporting cadence and audience**:
- Weekly: marketing team — channel performance dashboards (leads, MQLs, opportunities created)
- Monthly: marketing + sales leadership — opportunity-level attribution, channel ROI
- Quarterly: executive team + board — revenue attribution by channel, cost per acquisition trends, model comparison

3. **Dashboard design** for source-of-truth:
- **Channel Contribution View**: pie/bar chart showing revenue attribution by channel under the primary model.

**Where it fails**

- Using last-touch attribution for everything.
- Building attribution without UTM governance.
- Selecting an attribution model without stakeholder buy-in.
- Ignoring offline touches.
- Not handling multi-person buying groups.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[campaign-analytics]]
- [[gtm-metrics]]
- [[pipeline-management]]
- [[crm-integration]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[campaign-analytics]]
- [[gtm-metrics]]
- [[pipeline-management]]
- [[crm-integration]]

### In

- [[Method Index]]
- [[1p-tagging-pixels]]
- [[campaign-governance]]
- [[content-marketing]]
- [[event-analytics]]
- [[gtm-metrics]]
- [[marketing-strategy]]
- [[paid-advertising]]
- [[paid-social-strategy]]
- [[tracking-plan]]
- [[website-visitor-identification]]
