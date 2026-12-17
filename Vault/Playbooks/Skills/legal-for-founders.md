---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/legal-for-founders.md`

# legal-for-founders

Legal mistakes are the most expensive mistakes in startups — because you don't

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Legal mistakes are the most expensive mistakes in startups — because you don't
discover them until years later, during fundraising, acquisition, or a lawsuit.
The mistake: "we'll fix the legal stuff later." A missing IP assignment can
kill a $100M acquisition. A handshake co-founder deal becomes a lawsuit at
$10M ARR. A copied Terms of Service gets you sued under GDPR. This method
covers every legal foundation a SaaS founder needs: incorporation, IP,
contracts, privacy, and fundraising legal — with resources to do it right
without spending $50K on lawyers.

### Phase 1: Incorporation

**Delaware C-Corp (the startup standard):**

WHY Delaware C-Corp:
- Every VC requires it (SAFEs convert to C-Corp preferred stock)
- Best-developed corporate law in the US (predictable outcomes)
- Standard for 409A valuations and option plans
- Simple to convert to public company (IPO)

ALTERNATIVE: LLC (rare for VC-backed startups):
- OK for bootstrapped, lifestyle businesses
- Can convert to C-Corp later ($5-10K cost, 4-6 weeks)
- Tax-efficient for profit distributions (pass-through)
- NOT OK for VC funding — investors won't invest in LLCs

**Incorporation checklist (use Clerky, Stripe Atlas, or Firstbase.io):**

### Phase 2: IP Assignment

**The most important legal docs you'll sign:**

1. **Founder IP Assignment:** Every founder assigns ALL IP they create for the
company to the company. Without this, the founder owns the IP personally
and can walk away with it.

2. **Proprietary Information and Inventions Assignment Agreement (PIIA):**
Every employee and contractor signs this. It says: "Everything you create
for the company belongs to the company."

3. **Prior Inventions Disclosure:** If a founder or employee has prior IP (side
projects, open source work), it must be listed on Schedule A. Everything NOT
listed is assigned to the company.

**The "side project" problem:**
- If you don't disclose your side projects, the company can claim them

### Phase 3: Terms of Service (ToS)

**Don't copy-paste from another startup. Their ToS was written for THEIR
product, risk profile, and jurisdiction. Yours needs to match YOUR business.**

**Essential ToS clauses for SaaS:**

| Clause | What It Does |
|---|---|
| **Acceptance** | How users agree (click-through, browse-wrap) |
| **Service Description** | What you provide, SLAs if any |
| **User Obligations** | What users can't do (reverse engineer, resell, spam) |
| **Payment Terms** | Pricing, billing, refunds, cancellations |
| **Intellectual Property** | Who owns what — you own the platform, they own their data |
| **Data & Privacy** | Reference to Privacy Policy. Data handling, DPA availability |
| **Limitation of Liability** | Cap your exposure (typically fees paid in last 12 months) |

### Phase 4: Privacy Policy

**Legally required in almost every jurisdiction.** GDPR, CCPA, CalOPPA all
require a published privacy policy.

**Essential Privacy Policy sections:**

1. **What data you collect:** Email, name, company, payment info, usage data,
cookies, IP address — be specific, not vague.

2. **How you use it:** Provide service, improve product, communicate, billing.
Don't say "and other purposes" — that's a GDPR violation.

3. **Who you share it with:** Sub-processors (AWS, Stripe, Intercom — name
them), analytics, legal requirements.

4. **Cookies and tracking:** What cookies you use, what they do, how to opt
out. Required under ePrivacy Directive in EU.

5. **Data retention:** How long you keep data. "As long as account is active"

### Phase 5: NDAs and Consulting Agreements

**NDA (Non-Disclosure Agreement) — when to use:**
- Sharing proprietary information with a potential partner or contractor
- M&A discussions (your lawyer will handle this)
- Employee/contractor onboarding (but the PIIA covers this already)

**NDA — when NOT to use:**
- Pitching VCs (they won't sign — and you don't need them to)
- Talking to customers about their problems (they'll walk away)
- Standard sales conversations (it's weird — don't do it)

**Template:** YC has a free mutual NDA template. Use it.

**Consulting/Contractor Agreement — essentials:**
1. Scope of work (specific deliverables, timeline)
2. Payment terms (rate, invoicing, payment schedule)

### Phase 6: Fundraising Legal

**SAFE (Simple Agreement for Future Equity):**
- YC standard SAFE — use the template. Don't modify it unless your lawyer
has a VERY good reason.
- 4 flavors: Cap, No Cap, Discount, MFN (Cap is most common)
- No board seat, no governance rights, no maturity date, no interest
- Converts at next priced round (with Cap or Discount)
- Post-money SAFE (since 2018): dilution is clear at time of signing
- YC SAFE docs: free at ycombinator.com/documents

**Series Seed / Series A:**
- Hire a lawyer. This is not DIY territory.
- Key documents: Stock Purchase Agreement, Amended Certificate of Incorporation,
Investor Rights Agreement, Right of First Refusal, Voting Agreement

**Where it fails**

- Missing 83(b) election.
- No IP assignment.
- Copy-pasted Privacy Policy.
- Shaking hands on equity splits.
- Using the wrong SAFE.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[soc2-compliance]]
- [[data-privacy-compliance]]
- [[equity-management]]
- [[vendor-contracts]]
- [[employment-compliance]]
- [[business-insurance]]
- [[co-founder-dynamics]]
- [[fundraising-strategy]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[soc2-compliance]]
- [[data-privacy-compliance]]
- [[equity-management]]
- [[vendor-contracts]]
- [[employment-compliance]]
- [[business-insurance]]
- [[co-founder-dynamics]]
- [[fundraising-strategy]]

### In

- [[Method Index]]
- [[business-insurance]]
- [[data-privacy-compliance]]
- [[employment-compliance]]
- [[equity-management]]
- [[security-assessments]]
- [[vendor-contracts]]
