---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/icp-targeting-tiers.md`

# icp-targeting-tiers

Separate the ICP for SMB, mid-market, and enterprise.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

"Small business," "mid-market," and "enterprise" are not just labels —
they're fundamentally different businesses with different buying processes,
different decision-makers, different budgets, and different expectations.
A GTM motion that works for one tier will fail at another. This method
defines the targeting differences and builds tier-specific plays.

### Phase 1: Tier Assignment

Score each account on the tier definition. Use firmographic data:
- **Employee count:** Primary signal. <50 = SMB, 50-500 = MM, 500+ = ENT.
- **Revenue:** Secondary signal. <$5M = SMB, $5M-$100M = MM, $100M+ = ENT.
- **Industry:** Regulated industries (finance, healthcare, government) behave
like enterprise even at smaller sizes due to compliance requirements.
- **Tech stack:** Enterprise tools (Salesforce, Workday, SAP) signal enterprise
buying behavior even at mid-market employee counts.

### Phase 2: Motion Assignment

Based on ACV, not company size:
- **<$5K ACV:** Transactional. Self-serve or low-touch sales. Automate everything.
- **$5K-$25K ACV:** Consultative. Sales assist with product-led entry. AE
handles evaluation and close.
- **$25K-$100K ACV:** Enterprise-lite. Dedicated AE. Custom demo. Procurement
support. Security review package.
- **$100K+ ACV:** Strategic. Full enterprise motion. Executive sponsor.
Multi-threaded. Custom POC. Legal and procurement support.

### Phase 3: Messaging by Tier

| Element | SMB | Mid-Market | Enterprise |
|---|---|---|---|
| Hero headline | "Get started in 5 minutes" | "The [category] trusted by [N] teams" | "[Industry]'s most secure [category]" |
| Social proof | Star ratings, review count | Case studies, team-level ROI | Named logos, security certifications |
| CTA | "Start free trial" | "See how it works" | "Talk to sales" |
| Pricing page | Transparent, self-serve tiers | "Contact us" for top tier | No pricing page — custom only |
| Objection focus | "Too expensive for what it does" | "Will my team adopt it?" | "Is this enterprise-grade?" |

### Phase 4: Sales Process by Tier

| Stage | SMB | Mid-Market | Enterprise |
|---|---|---|---|
| Lead source | Self-serve signup | Inbound demo request | Outbound + referrals |
| Qualification | Product usage signals | BANT/MEDDIC (light) | Full MEDDICC |
| Evaluation | In-product trial | Guided POC (2 weeks) | Custom POC (4-8 weeks) |
| Decision-maker | 1 person | 2-4 people | 5-10 people (committee) |
| Close | Credit card | Annual contract | Multi-year MSA |
| Onboarding | Self-serve | Guided (CSM-lite) | White-glove (dedicated CSM) |

### Phase 5: When Tiers Collide

Common failure modes when mixing tiers:
1. **SMB pricing with enterprise expectations.** Enterprise buyer at SMB
price expects enterprise support. They'll churn or demand unsustainable
service levels.
2. **Enterprise motion for SMB deals.** 6-week sales cycle for a $2K deal.
You'll lose money on every sale. Automate or don't sell to them.
3. **Mid-market stuck in between.** Not big enough for enterprise motion,
not small enough for self-serve. This is the hardest tier to get right.
The answer: product-led entry + sales assist. Let the product qualify;
let the AE close.

**Where it fails**

- Segmenting by employee count only.
- One motion for all tiers.
- Enterprise features for SMB customers.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[icp-scoring]]
- [[gtm-context]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[icp-scoring]]
- [[gtm-context]]

### In

- [[Method Index]]
- [[Skill Catalog]]
