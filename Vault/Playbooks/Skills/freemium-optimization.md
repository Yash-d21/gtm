---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/freemium-optimization.md`

# freemium-optimization

"Free" gets users. "Free" doesn't pay the bills. The gap between free and paid

**Library:** [[LeadMagic gtm-skills]]

## How it does it

"Free" gets users. "Free" doesn't pay the bills. The gap between free and paid
is where most PLG companies die — and the common mistake is optimizing
conversion rate in isolation rather than full-funnel math. Kyle Poyar's 2026
Free-to-Paid Conversion Report (200 B2B products, with ChartMogul and
ProductLed) shows that freemium drives roughly 90 signups per 1,000 visits vs
45 for free trials, meaning a lower per-signup conversion rate (8-12% GREAT for
freemium vs 10-15% for no-CC trial) can still produce more customers
end-to-end. Optimizing conversion rate in isolation causes teams to abandon
freemium prematurely.

The second mistake: skipping activation instrumentation and jumping straight
to conversion optimization. ProductLed's State of B2B SaaS 2025 (446
companies) found only 34% of companies track activation — but you cannot
improve conversion from an experience users have not completed. OpenView's
2023 Product Benchmarks (with Pendo) found that tracking PQLs/PQAs increased
the likelihood of fast growth by 61% — the single most influential lever in
their study.

### Phase 1: Model Decision with Full-Funnel Math

Before optimizing, select (or audit) the right model using full-funnel math —
not conversion rate alone.

| Model | Signups / 1,000 visits | GOOD conv rate | GREAT conv rate | When to use |
|---|---|---|---|---|
| Freemium (forever free) | ~90 | 3-5% | 8-12% | Core value deliverable in free; large TAM; viral/network effects |
| Free trial (no CC) | ~45 | 4-6% | 10-15% | Complex product; hands-on trial needed; mid-market motion |
| Free trial (CC required) | ~15-20 | 25-35% | 50-60% | High-intent buyers; self-serve checkout; lower volume acceptable |

Source: Poyar/ChartMogul/ProductLed 2026. The CC-gated model shows the highest
conversion rate but suppresses signup volume 4-6×. Run the full-funnel math
(signups × conversion rate = customers per 1,000 visits) before choosing it.
See `references/framework-notes.md` for the benchmark table by ACV bracket.

**Model intentionality test (ProductLed 2025):** Score your free model 1-10 on

### Phase 2: Activation Design

**Define the activation moment before measuring anything else.** Activation
is the point where a free user experiences your product's core value for the
first time. Without a named definition, there is no baseline and no conversion
target.

1. Name the activation event as a specific product event — for example:
"User completes first export," "Two team integrations connected,"
"Live-data report viewed."
2. Measure current time-to-activation (median and p90). Target: median under
7 days.
3. Apply Wes Bush's bowling-alley model: in-app guide rails for the critical
path, email bumpers for users who stall between steps.
4. Fill empty states with sample data showing what the user will see at

### Phase 3: Paywall Design and Placement

**Paywall timing:** After activation, before habit. A user who has experienced
core value but is not yet a daily user is at peak upgrade motivation. Show the
paywall before activation and they leave; after habit is formed, urgency
diminishes.

**Paywall triggers — map to product events, not just calendar time:**
- Usage limit reached (volume-based gate)
- Feature in paid tier requested (feature gate)
- Team invite sent (collaboration requires paid tier)
- Time-based trial expiration (fallback trigger only)
- Export/share/publish (output-based gate)

**Free tier design principle:** Enough to love, not enough to stay forever.
Free must deliver the core value experience so users activate and form intent

### Phase 4: PQL Scoring and Routing

OpenView 2023: tracking PQLs/PQAs increased likelihood of fast growth by 61% —
the highest-impact lever in the benchmark. Despite this, only 24-25% of PLG
companies currently use PQLs (ProductLed 2025).

**Default scoring skeleton — calibrate weights to your product:**

| Signal | Weight |
|---|---|
| Activation event completed | 30 |
| Usage depth (key feature engagement) | 25 |
| Usage frequency (days active / last 14 days) | 20 |
| ICP fit (firmographic match) | 15 |
| Expansion signals (team invites, integrations connected) | 10 |

**Routing thresholds:**

### Phase 5: Experiment Backlog

Structure experiments against full-funnel stages, ordered from top of funnel
to bottom:

1. **Activation experiments:** Reduce time-to-activation; test guided vs
self-directed onboarding; test sample-data pre-fill; test step reduction.
2. **Paywall experiments:** Test trigger placement (usage limit vs feature gate
vs time); test paywall copy and upgrade-value framing; test pricing page
layout.
3. **PQL routing experiments:** Test outreach timing (immediate vs 24-hour
delay post-score); test channel (email vs in-app vs sales call).
4. **Model experiments:** If evidence supports it, test CC-gate vs no-CC gate
on a traffic split — measure customers-per-1,000-visits as the primary
metric, not conversion rate.

**Where it fails**

- Optimizing conversion rate instead of full-funnel customers-per-visit.
- Skipping activation instrumentation.
- Free tier that replaces paid.
- PQL scoring without routing.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[plg-strategy]]
- [[growth-experimentation]]
- [[onboarding-sequences]]
- [[pricing-psychology]]
- [[a-b-testing]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[plg-strategy]]
- [[growth-experimentation]]
- [[onboarding-sequences]]
- [[pricing-psychology]]
- [[a-b-testing]]

### In

- [[Method Index]]
- [[developer-gtm]]
- [[growth-hacking-tactics]]
- [[plg-strategy]]
