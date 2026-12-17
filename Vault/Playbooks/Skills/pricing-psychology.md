---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/pricing-psychology.md`

# pricing-psychology

Most SaaS companies price by guessing or copying competitors. The mistake:

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most SaaS companies price by guessing or copying competitors. The mistake:
setting price based on cost-plus or competitor-minus-10% instead of
value-based pricing anchored in how humans actually perceive value. Pricing
is the highest-leverage revenue lever — a 1% price increase typically delivers
11% profit increase (McKinsey). This method covers the psychology of pricing,
research methods, tier architecture, and testing frameworks.

### Phase 1: Pricing Research

**Willingness-to-Pay (WTP) Research (Ramanujam method):**

1. **Feature prioritization:** List 10-20 features. Ask prospects: "Which of
these would you pay for? Rank by value."
2. **Van Westendorp Price Sensitivity Meter:** Ask 4 questions:
- At what price would this be so expensive you'd never consider it? (Too expensive)
- At what price would this be expensive but you'd still consider it? (Expensive/high)
- At what price would this be a bargain? (Cheap/good value)
- At what price would this be so cheap you'd question its quality? (Too cheap)
3. **Gabor-Granger:** Start at a high price, ask "would you buy at $X?"
If yes, increase. If no, decrease. Find the maximum acceptable price.
4. **Conjoint analysis:** Present trade-offs: "Feature A at $X vs Feature B at
$Y vs Feature C at $Z." What do they choose?

### Phase 2: Tier Architecture

**The 3-Tier Rule (Jason Cohen):**
- **Good:** The entry point. Low friction, low commitment. Goal: adoption.
- **Better:** The target. Where you want most customers. Goal: value capture.
- **Best:** The anchor. Expensive. Goal: make Better look great.

**Tier design principles:**

1. **Limit dimensions.** 3-5 pricing dimensions max. Common SaaS dimensions:
- Users/seats
- Usage volume (emails, API calls, contacts, events)
- Features (access to specific capabilities)
- Support level (email → chat → dedicated CSM)
- SSO/Security (enterprise gate)

2. **Use the decoy.** The middle tier should be the obvious choice. The top

### Phase 3: Pricing Page Psychology

**Left-to-right pricing (most common):**
Cheapest → Mid → Most expensive
Starter → Growth → Enterprise

**Right-to-left pricing (anchoring play):**
Most expensive → Mid → Cheapest
Enterprise → Growth → Starter

**Which to use:** Left-to-right is safer. Right-to-left works when you have
a genuinely premium product and want to anchor high. Test both.

**Pricing page rules:**

1. **One recommended tier.** Highlight it. "Most Popular" badge. This reduces
choice paralysis. 70-80% of customers will choose the recommended tier
if it's well-positioned.

### Phase 4: Testing Pricing

**What to test:**
1. Price points ($49 vs $59 vs $69 for Starter)
2. Tier count (3 vs 4 tiers)
3. Tier names (Starter/Growth/Enterprise vs Basic/Pro/Business)
4. Metric (per-user vs per-contact vs flat-rate)
5. Annual discount (10% vs 17% vs 20%)

**Testing methodology:**
- A/B test on pricing page (requires enough traffic — 1,000+ visits/month per variant)
- Customer interviews: "At what price would you walk away?"
- Sales team feedback: "What are the top 3 pricing objections?"
- Win/loss analysis: correlate price point with close rate

**How to raise prices on existing customers:**

### Phase 5: Discounting Psychology

**When to discount:**
- Annual prepay (10-20% — standard, expected)
- Multi-year contracts (lock in revenue, give discount)
- Volume (legitimate scaling discount)
- Non-profit/education (segment-based)

**When NOT to discount:**
- First-call discounts ("50% off if you sign today") — desperate, trains bad behavior
- Competitor-match discounts — race to the bottom
- "I need to check with my manager" discounts — destroys pricing integrity

**Discount framing:**
- BAD: "We'll give you 20% off" (sounds like your price was fake)
- GOOD: "The annual plan includes a 17% discount" (standard, expected)

**Where it fails**

- Cost-plus pricing.
- Competitor-minus pricing.
- Too many tiers.
- Flat pricing with no expansion.
- Founder discount reflex.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[pricing-strategy]]
- [[roi-calculator]]
- [[deal-desk]]
- [[sales-enablement]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[pricing-strategy]]
- [[roi-calculator]]
- [[deal-desk]]
- [[sales-enablement]]

### In

- [[Method Index]]
- [[financial-modeling]]
- [[freemium-optimization]]
