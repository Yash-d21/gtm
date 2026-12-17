---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/campaign-analytics.md`

# campaign-analytics

Delivery through revenue, by segment.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Campaign Analytics provides a systematic framework for measuring, diagnosing, and optimizing outbound and inbound campaign performance. The core principle is that campaigns fail at specific layers in the infrastructure-to-revenue stack — fixing the wrong layer wastes time and money. This method prevents the common mistake of tweaking copy when deliverability is broken, or adjusting targeting when the offer is wrong.

The non-obvious rule: every campaign metric exists in a dependency chain. Deliverability gates open rates. Open rates gate reply rates. Reply rates gate meetings. Meetings gate pipeline. You cannot fix layer 5 if layer 2 is broken. This method enforces layer-by-layer diagnosis before optimization.

This method produces a Campaign Performance Diagnostic Report containing: a 6-layer health scan, a diagnostic decision tree with root cause identification, winning copy extraction with statistical confidence, benchmark comparisons across three reference sets, and a prioritized optimization action plan with expected impact estimates.

### Phase 1: Intake

Gather required information from the user. Ask all questions at once. Do not proceed until all answers are received.

Required intake questions:

1. **Campaign scope**: Which campaigns, sequences, or time periods should be analyzed? Define start and end dates.
2. **Data sources**: Where is campaign data stored? (Smartlead, Instantly, CRM, spreadsheet?) Request export or access.
3. **Goals**: What were the campaign objectives? (Meetings booked, pipeline generated, revenue closed?) What targets were set?
4. **Segments**: Were there audience segments, ICP tiers, or personas targeted? List them for cohort analysis.
5. **Variants tested**: Were A/B tests run? If so, what was varied (subject lines, copy, offer, timing, channel)?
6. **Budget context**: Total spend including tools, data enrichment, and team time. Needed for cost-per-meeting and ROI calculations.
7. **Benchmark context**: Company stage (seed, Series A, growth), ACV range, ICP type (SMB, mid-market, enterprise), and industry vertical for appropriate benchmark selection.

### Phase 2: Data Assembly

Load and validate campaign data before analysis. This phase ensures data integrity.

1. **Import all data sources** into a unified analysis structure. Map fields to a canonical schema: campaign_id, variant_id, send_date, recipient_count, delivered, opened, clicked, replied, bounce_type, meeting_booked, meeting_date, opportunity_created, opportunity_value, deal_closed, deal_value, segment, persona, channel.

2. **Validate data integrity**:
- Check for missing data in critical fields (delivered, opened, replied)
- Verify send date consistency — no future dates, gaps explained
- Confirm recipient counts match between sending platform and CRM
- Flag any campaigns where delivered count < 50% of sent (possible infrastructure issue)
- Test reply attribution: do meeting_booked counts align with replied-to-meeting conversion rates that make sense?

3. **Calculate raw metrics** for every campaign/variant:
- Delivery Rate = delivered ÷ sent
- Open Rate = unique opens ÷ delivered
- Click Rate = unique clicks ÷ delivered
- Reply Rate = replies ÷ delivered
- Meeting Rate = meetings_booked ÷ delivered

### Phase 3: 6-Layer Diagnostic Stack

Run the complete 6-layer diagnostic. Each layer must be healthy before diagnosing the next.

**Layer 1: Infrastructure & Deliverability**

Metrics checked: Delivery rate, bounce rate by type (hard vs soft), spam complaint rate, inbox placement rate.

Diagnostic thresholds:
- Delivery rate < 95% → critical. Check DNS (SPF/DKIM/DMARC), blacklist status, sending reputation.
- Hard bounce rate > 2% → critical. Pause campaign. Data source or verification process is failing.
- Soft bounce rate > 3% → warning. Possible mailbox full, temporary server issues, rate limiting.
- Spam complaint rate > 0.1% → critical. Content or targeting problem. Google/Microsoft thresholds are 0.1-0.3%.

Only proceed to Layer 2 if Layer 1 passes all thresholds.

**Layer 2: Audience & Targeting**

Metrics checked: Open rate, open-to-reply rate, unsubscribe rate, negative reply sentiment ratio.

Diagnostic thresholds:
- Open rate < 30% (cold) or < 50% (warm) → audience mismatch or subject line failure. Check: is ICP definition accurate? Are contacts still at company? Are job titles current?
- Unsubscribe rate > 0.5% → targeting or frequency problem. Audience doesn't want this message.

### Phase 4: Diagnostic Decision Trees

For each underperforming metric, follow the decision tree to isolate root cause:

**Low Open Rate Decision Tree:**

1. Is delivery rate > 95%? → NO: Layer 1 issue. Fix deliverability first. → YES: Continue.
2. Is the sender domain warm (sending 4+ weeks)? → NO: Warmup incomplete. Reduce volume. → YES: Continue.
3. Are subject lines tested across variants? → NO: Run subject line A/B test with 3+ variants. → YES: Continue.
4. Does the from name match recipient expectations? → NO: Test recognizable from names. → YES: Continue.
5. Are recipients still at the company (no bounce, no auto-reply)? → NO: Data decay problem. Re-verify list. → YES: Audience-product mismatch. Revisit ICP.

**Low Reply Rate Decision Tree:**

1. Is open rate > 30%? → NO: Fix open rate first (subject line, sender, targeting). → YES: Continue.
2. Does copy follow a proven framework (3-line, AIDA, PAS, BAB)? → NO: Rewrite using cold-email-copywriting skill. → YES: Continue.
3. Does the CTA ask for a meeting directly vs. a low-friction reply? → Meeting ask in first email: CTA too aggressive. Switch to low-friction ask. → YES (low-friction CTA): Continue.
4. Is there personalization beyond {{first_name}}? → NO: Add research-based personalization (1-2 specific observations). → YES: Continue.
5. Is the value proposition specific and quantified? → NO: Make it concrete with numbers, outcomes, or specific problems. → YES: Offer-timing mismatch. Test different triggers or timing.

**Low Meeting Rate Decision Tree:**

### Phase 5: Winning Copy Extraction

When multiple variants exist with statistically significant performance differences, extract winning patterns:

1. **Identify comparison pairs**: Find variants where the difference in reply rate or meeting rate is statistically significant (p < 0.05 using chi-square test).
- Minimum sample: 200+ sends per variant for reliable comparison
- Minimum effect size: 30% relative improvement to be practically meaningful

2. **Structural analysis**: Deconstruct top-performing emails:
- Word count distribution (subject line: 3-7 words optimal; body: 50-125 words optimal for cold)
- Sentence count and average sentence length
- Paragraph count and structure (single-paragraph vs multi-paragraph)
- Question count (emails with 1-2 questions outperform zero-question emails 3:1)
- Personalization token count and type (name, company, role, trigger event, observation)

3. **Content analysis**: Extract linguistic patterns:
- Opening hook pattern (observation, question, compliment, data point, trigger)
- Value proposition format (problem-solution, ROI, time-saver, risk-reducer)
- Social proof usage (customer name, metric, category)

### Phase 6: Benchmarking

Compare campaign performance against three reference sets:

**Industry Benchmarks** (sourced from Mailshake, Mixmax, Woodpecker annual reports):

| Metric | Cold Outbound | Warm Outbound | Inbound Follow-Up |
|--------|---------------|---------------|-------------------|
| Open Rate | 20-40% | 40-60% | 50-70% |
| Reply Rate | 1-5% | 5-15% | 10-25% |
| Meeting Rate | 0.5-2% | 2-8% | 5-15% |
| Bounce Rate | <2% | <1% | <0.5% |
| Unsubscribe | <0.5% | <0.3% | <0.2% |

**Segment Benchmarks** (stage and ACV adjusted):

| Segment | Expected Reply Rate | Expected Meeting Rate | Expected Cost/Meeting |
|---------|-------------------|-----------------------|----------------------|
| SMB (< $10K ACV) | 3-5% | 1.5-3% | $50-150 |
| Mid-Market ($10-50K) | 2-4% | 1-2% | $150-400 |

### Phase 7: Optimization Recommendations

Generate prioritized recommendations based on diagnostic findings:

1. **Rank all identified issues** by estimated impact on downstream revenue (not on upstream metrics). A deliverability fix that improves delivery rate from 85% to 95% has 10% impact on all downstream metrics — higher total impact than a copy fix that improves reply rate from 1% to 2%.

2. **Assign each recommendation an effort level**: Low (configuration change, < 1 hour), Medium (copy rewrite, 1-4 hours), High (list rebuild, targeting change, new sequence, 4+ hours).

3. **Create an optimization roadmap** in priority order:
- Priority 1: Infrastructure fixes (deliverability, authentication, warmup)
- Priority 2: Targeting fixes (list hygiene, ICP refinement, data re-verification)
- Priority 3: Messaging fixes (copy rewrites, A/B test plan)
- Priority 4: Process fixes (response time, follow-up cadence, scheduling)
- Priority 5: Strategic changes (offer redesign, channel mix, ICP expansion)

4. **Estimate impact**: For each recommendation, model the expected improvement:
- If delivery rate improves from X% to Y%, expect Z additional delivered emails
- At current open rate, that produces A additional opens
- At current reply rate, B additional replies
- At current meeting rate, C additional meetings

**Where it fails**

- Skipping Layer 1 diagnosis.
- Over-indexing on open rates.
- Ignoring statistical significance.
- Benchmarking without context.
- Treating metrics as independent.
- Optimizing for the wrong time horizon.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]

### In

- [[Daxko]]
- [[Method Index]]
- [[Skill Catalog]]
- [[a-b-testing]]
- [[analytics-toolkit]]
- [[api-enrichment]]
- [[attribution]]
- [[campaign-governance]]
- [[content-syndication]]
- [[deliverability-monitoring]]
- [[event-analytics]]
- [[gtm-metrics]]
- [[gtm-operations]]
- [[paid-social-strategy]]
- [[revops-tech-stack]]
- [[tracking-plan]]
