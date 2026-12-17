---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/referral-programs.md`

# referral-programs

Nielsen research shows ~88% of people trust recommendations from someone

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Nielsen research shows ~88% of people trust recommendations from someone
they know over any other channel. That trust advantage is the mechanism behind
referral programs — it cannot be bought with ad spend. The mistake teams make:
having no formal referral program and relying on customers to refer spontaneously.
Schmitt, Skiera & Van den Bulte's 2011 study in the *Journal of Marketing*
found referred customers had ~16% higher lifetime value, higher contribution
margin, AND higher retention than non-referred customers — but the effect was
not uniform. Referral programs are less effective at acquiring older or low-margin
customers, which means design matters: the right incentive targets the right
segment, or the economics invert. This method builds referral programs with
correct incentive structure, fraud-proof mechanics, benchmark-anchored
measurement, and a concrete output reviewable before launch.

### Phase 1: Segment and Incentive Design

**Target the right segment first.** Per Schmitt et al., the CLV lift is real
but not uniform. Before setting incentives, identify the customer cohort most
likely to produce high-value referred customers: typically the customer who
(a) uses the product frequently, (b) operates in networks of similar companies,
and (c) has seen a concrete, shareable outcome. Build the ask sequence around
this cohort — not your entire install base.

**Referral types by motion:**

| Type | Referrer | Referred | Use When |
|---|---|---|---|
| Customer referral | Existing paying customer | Prospect in their network | B2B SaaS; relationship-based sales |
| Affiliate / partner | External promoter or partner | Prospect | High-volume, transactional products |
| Employee referral | Staff member | Job candidate or customer | Talent pipeline; lower frequency |

### Phase 2: Economics and Compensation Structure

**Standard B2B referral comp:** 10-15% of first-year contract value. Pay as a
one-time reward on first payment — not on sign-up. Paying on sign-up means you
absorb cost from leads that never convert; paying on collection eliminates that
fraud vector.

**Three-tier structure (base → Silver → Gold):**

| Tier | Referrals | Commission | Additional Benefits |
|---|---|---|---|
| Base | 1-5 | 10% of year-1 ACV | Referral dashboard; public acknowledgment |
| Silver | 6-15 | 12% of year-1 ACV | Priority support; early feature access |
| Gold | 16+ | 15% of year-1 ACV | Co-marketing; executive sponsor; advisory input |

Non-monetary benefits at each tier increase stickiness and reduce pure cash
dependency — SaaSquatch data shows credit and product rewards often outperform

### Phase 3: Mechanics and Referral Flow

**Standard referral flow:**
1. Referrer receives unique trackable link (auto-generated on signup or via portal)
2. Referrer shares via email, social, or 1:1 message
3. Prospect clicks link → tagged with referrer ID at landing page
4. Prospect signs up → attribution recorded
5. Prospect completes first payment → referrer reward triggered
6. Referrer sees conversion status in live dashboard

**In-app prompt placement:** Per GrowSurf research, in-app referral prompts
generate ~4x more shares than email-only asks. Place prompts at activation
milestones (first meaningful outcome reached) and after positive NPS responses,
not on the day of signup.

**Fraud prevention rules (hard rules, not suggestions):**

### Phase 4: Tooling

For B2B SaaS, tool selection by scale:

| Tool | Best For | Notable Features |
|---|---|---|
| PartnerStack | B2B SaaS partner + customer referral | Multi-program, payout management, partner portal |
| Rewardful | Stripe-native SaaS affiliate/referral | Simple setup, Stripe integration, low overhead |
| FirstPromoter | SaaS affiliate and referral | Real-time dashboards, tiered commissions |
| Referral Rock | SMB referral programs | Multi-incentive, campaign builder |
| Friendbuy | E-commerce and SaaS | A/B testing, double-sided reward flows |

PartnerStack or Rewardful cover most B2B SaaS cases. Choose Rewardful for
Stripe-native billing simplicity; choose PartnerStack when managing both
customer referrals and partner/reseller programs in a single platform.

### Phase 5: Launch Sequence

1. **Soft launch (weeks 1-2):** Recruit 10-20 high-NPS customers manually.
Message: "You've seen results with [product]. Would you refer peers?"
Do not rely on email automation alone — personal outreach doubles response rate.
2. **Program announcement (week 3):** Email to full customer base with clear
incentive and one-click link generation.
3. **In-app activation (week 3):** Place referral CTA at key activation milestone.
4. **Monthly leaderboard (ongoing):** Email top referrers their rank; surface
Gold-tier progress to Silver referrers. Gamification increases participation
without increasing cash spend.
5. **Quarterly review:** Audit referral cohort quality vs non-referral cohort
on retention and expansion. Adjust incentive tier thresholds based on data.

### Phase 6: Measurement

Benchmark your program against published SaaS referral data. Full source table
in references/framework-notes.md.

| Metric | Benchmark (B2B SaaS) | Red Flag |
|---|---|---|
| Referral share of new customers | 20-40% | < 5% = no program traction |
| Participation rate (active users) | 5-15% | < 3% = friction or wrong incentive |
| Invitation acceptance rate | 25-40% | < 10% = wrong target segment or weak offer |
| Referral CAC vs blended CAC | 40-60% lower | Above blended = fraud or high gift/cash cost |
| Referred customer LTV vs non-referred | +16-25% | Negative = wrong segment being referred |
| Referred customer churn vs non-referred | ~20% lower | Parity = program not selecting best-fit customers |
| Referred leads conversion rate vs paid | 3-5x higher | < 1.5x = referral quality issue |

**Where it fails**

- One-sided incentives.
- Paying on sign-up, not collection.
- No referral dashboard for referrers.
- Asking at the wrong moment.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[customer-marketing]]
- [[partner-programs]]
- [[cs-playbooks]]
- [[growth-hacking-tactics]]
- [[expansion-selling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[customer-marketing]]
- [[partner-programs]]
- [[cs-playbooks]]
- [[growth-hacking-tactics]]
- [[expansion-selling]]

### In

- [[Method Index]]
- [[customer-marketing]]
- [[growth-hacking-tactics]]
