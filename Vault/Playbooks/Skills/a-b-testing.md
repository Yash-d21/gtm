---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/a-b-testing.md`

# a-b-testing

A/B Testing brings experimental rigor to GTM optimization. The core principle: most "optimizations" are guesswork dressed as strategy. Teams change subject lines because someone "feels" they're better, rewrite copy based on a single positive reply, or abandon channels because of

**Library:** [[LeadMagic gtm-skills]]

## How it does it

A/B Testing brings experimental rigor to GTM optimization. The core principle: most "optimizations" are guesswork dressed as strategy. Teams change subject lines because someone "feels" they're better, rewrite copy based on a single positive reply, or abandon channels because of one bad week. This method prevents the waste of optimizing based on noise rather than signal.

The non-obvious rule: statistical significance is necessary but insufficient. A statistically significant 10% improvement in open rate that produces 0% more meetings is a distraction. Optimize for downstream revenue metrics — reply rate, meeting rate, conversion rate — not vanity metrics. Every test must trace its impact through the full funnel.

This method produces: an Experiment Design Document with hypothesis, success metrics, power analysis, and methodology; a prioritized ICE/PIE test backlog; a 30/60/90-day testing roadmap; and a Results Analysis Report with statistical tests, confidence intervals, and scale/stop/kill recommendations.

### Phase 1: Intake

Gather required information from the user. Ask all questions at once. Do not proceed until all answers are received.

Required intake questions:

1. **What are you testing?** Subject line, email body copy, CTA, send time, sender name, personalization level, sequence structure, channel, offer, landing page, or other.
2. **What is the current baseline?** Current metric value for the element being tested (e.g., current reply rate is 2.1%).
3. **What is the minimum detectable effect?** What improvement would be practically meaningful? (e.g., "We want to detect a 30% relative improvement from 2.1% to 2.7%")
4. **What is your primary success metric?** What metric determines if the test wins? Must be a downstream metric (reply rate, meeting rate, conversion rate), not a vanity metric (open rate).
5. **What is your current sending volume?** How many emails per day/week can you allocate to this test?
6. **What is the test duration constraint?** How long can the test run? (1 week? 2 weeks? 4 weeks?)
7. **What are the risk constraints?** Is there a maximum acceptable performance drop? (e.g., "We can tolerate up to a 20% decrease in reply rate")

### Phase 2: Experiment Design

Design the experiment with statistical rigor:

1. **Formulate the hypothesis** in if-then-because format:
- IF we [change specific element], THEN [metric] will [direction] by [magnitude], BECAUSE [behavioral rationale].
- Example: "IF we replace the direct meeting ask CTA with a low-friction 'worth a conversation?' question, THEN reply rate will increase by 30%, BECAUSE recipients perceive lower commitment in responding to a question versus scheduling a meeting."

2. **Define primary and guardrail metrics**:
- **Primary metric**: The metric you're trying to improve (must be downstream: reply rate, meeting rate, conversion).
- **Guardrail metrics**: Metrics that must not degrade significantly (e.g., unsubscribe rate must stay <0.5%, spam complaint rate must stay <0.1%, positive reply sentiment must stay >70% of replies).
- **Vanity check metrics**: Open rate, click rate — tracked but not used for decisions unless they trigger guardrail violations.

3. **Power analysis — determine required sample size**:

Simplified approximation for common GTM test scenarios:

| Baseline Rate | Minimum Detectable Effect (MDE) | Required Sample Per Variant |
|---------------|-------------------------------|----------------------------|

### Phase 3: Test Execution

Execute the experiment as designed:

1. **Pre-launch checklist**:
- [ ] Hypothesis documented in if-then-because format
- [ ] Primary metric and guardrail metrics defined with thresholds
- [ ] Required sample size calculated and achievable within test duration
- [ ] Control group included
- [ ] Randomization confirmed (platform supports true random split)
- [ ] Test duration set with fixed end date
- [ ] All variants proofread and QA'd (broken links, placeholder text, personalization errors)
- [ ] Tracking confirmed: reply attribution, meeting attribution, CRM pipeline tracking all functional
- [ ] Stakeholders informed: test will run for X days, no decisions until completion

2. **Launch the test**:

### Phase 4: Statistical Analysis

Analyze results with proper statistical methods:

1. **Calculate observed metrics per variant**:
- Control: open rate X%, reply rate Y%, meeting rate Z%
- Variant A: open rate X%, reply rate Y%, meeting rate Z%
- Calculate relative lift: (Variant - Control) ÷ Control × 100%

2. **Statistical significance test selection**:
- **For proportions (open rate, reply rate, meeting rate)**: Use chi-square test of independence.

Build a 2×2 contingency table:
| | Control | Variant |
|---|---|--------|
| Replied | A | B |
| Didn't Reply | C | D |

### Phase 5: Decision Framework — Stop, Scale, Iterate

Apply the decision framework to test results:

**SCALE — deploy the winning variant to all traffic**:
- Criteria: Statistically significant improvement on primary metric (p < 0.05), guardrail metrics all within acceptable range, practical significance confirmed (effect size meaningful), segment analysis does not reveal harm in key segments.
- Action: Deploy variant as new control. Document expected annualized impact.
- Time to deploy: Within 1 week of test completion.

**ITERATE — run a follow-up test**:
- Criteria: Directionally positive but not statistically significant (p between 0.05 and 0.20), or statistically significant on a secondary but not primary metric, or significant overall but mixed by segment.
- Action: Design follow-up test with larger sample size, refined variant, or segment-specific targeting.
- Time to follow-up: Within 2 weeks.

**STOP — do not deploy, archive the learning**:
- Criteria: Not statistically significant and directionally neutral or negative (p > 0.20), or statistically significant degradation, or guardrail violations.
- Action: Document what was learned. The hypothesis was wrong — that's valuable information. Archive in a "negative results" library to prevent future teams from repeating.

### Phase 6: Test Backlog Management (ICE/PIE)

Build and maintain a prioritized test backlog:

1. **Collect test ideas** from all sources: campaign analytics insights, copy analysis findings, team suggestions, competitor observations, customer feedback, qualitative research.

2. **ICE Scoring** (Impact, Confidence, Ease — GrowthHackers model):
- **Impact (1-10)**: If this test wins, how much will it improve the primary business metric? 10 = transformative, 1 = negligible.
- **Confidence (1-10)**: How confident are you this change will produce the expected effect? 10 = backed by strong data/prior test, 1 = wild guess.
- **Ease (1-10)**: How easy is this test to implement? 10 = change one line of copy in existing sequence, 1 = requires engineering, design, and legal review.
- ICE Score = (Impact + Confidence + Ease) ÷ 3. Sort by descending score.

3. **PIE Scoring** (Potential, Importance, Ease — WiderFunnel model. Better for larger organizations):
- **Potential (1-10)**: How much improvement is possible on this page/step? 10 = currently at 0.5% conversion, could be 5%, 1 = already optimized to near-maximum.
- **Importance (1-10)**: How valuable is this page/step to the business? 10 = pricing page (direct revenue impact), 1 = blog sidebar.
- **Ease (1-10)**: Same as ICE Ease.
- PIE Score = (Potential + Importance + Ease) ÷ 3.

### Phase 7: Testing Roadmap (30/60/90 Day)

Build a structured testing cadence:

**30-Day Sprint**: Launch 2-4 tests
- Week 1-2: Run 2 quick tests (high ICE, low sample requirement)
- Week 2-4: Run 1-2 longer tests (higher sample requirement)
- End of 30 days: Review results, update backlog, plan next sprint

**60-Day Review**: Intermediate assessment
- Which test types are producing the most wins? (e.g., CTA tests outperform subject line tests 3:1)
- Are you testing the full funnel or only top-of-funnel (subject lines, open rates)?
- Is testing velocity sufficient? Target: 1 test launched per week minimum.
- Are null results being documented or ignored?

**90-Day Strategic Review**: Long-term assessment
- Cumulative improvement: across all winning tests, what is the total estimated impact on the primary business metric?

**Where it fails**

- Peeking and early stopping.
- Testing for statistical significance on vanity metrics.
- Insufficient sample size.
- No control group.
- Multiple comparisons without correction.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[campaign-analytics]]
- [[cold-email-copywriting]]
- [[landing-pages]]
- [[cold-email-strategy]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[campaign-analytics]]
- [[cold-email-copywriting]]
- [[landing-pages]]
- [[cold-email-strategy]]

### In

- [[Method Index]]
- [[ad-creative-strategy]]
- [[analytics-toolkit]]
- [[event-analytics]]
- [[freemium-optimization]]
- [[landing-page-copy]]
- [[landing-pages]]
- [[paid-advertising]]
- [[tracking-plan]]
- [[ui-ux-gtm]]
