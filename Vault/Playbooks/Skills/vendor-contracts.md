---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/vendor-contracts.md`

# vendor-contracts

Contracts are the skeleton of enterprise sales. A clean MSA + Order Form +

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Contracts are the skeleton of enterprise sales. A clean MSA + Order Form +
DPA + SLA package closes deals in weeks. A messy, non-standard contract gets
stuck in legal review for months. The mistake: letting every enterprise
customer dictate terms from scratch. You need standard templates that cover
80% of deals, with red-line boundaries for the remaining 20%. This method
covers the complete contract stack: MSA, Order Form, SLA, DPA — for both
selling to customers (inbound) and buying from vendors (outbound).

### Phase 1: Inbound Contracts (Selling to Customers)

**The standard contract stack:**

**MSA — Key clauses and negotiation positions:**

| Clause | Standard Position | Fallback | Non-Negotiable |
|---|---|---|---|
| **Limitation of Liability** | 12 months of fees paid | 24 months | Never unlimited |
| **Indemnification** | Mutual for IP claims. Customer indemnifies for their data. | Customer indemnifies for their use only | Never indemnify for customer's data misuse |
| **Warranty Disclaimer** | "AS IS" — no warranties beyond what's explicitly stated | Accept limited warranties (performance, security) | Never warranty "error-free" or "uninterrupted" |
| **Termination for Convenience** | 30 days written notice | 60 days | Must include — don't lock into perpetual |
| **Governing Law** | Your state (or Delaware) | Their state | Not international (costly to litigate) |
| **Payment Terms** | Net 30, annual upfront | Net 45, quarterly | Never Net 90+ (cash flow killer) |

**Order Form — standard fields:**
- Company name, address, billing contact

### Phase 2: Contract Negotiation Playbook

**The enterprise legal review gauntlet:**

1. **Week 1:** Customer's procurement team receives your MSA.
2. **Week 2-3:** Their legal team red-lines the MSA (30-50 changes).
3. **Week 4:** Back-and-forth negotiation. Compromise on minor. Hold on major.
4. **Week 5-6:** Final review. Signatures.

**Your goal:** Get from MSA sent → signed in under 4 weeks. Every week of
delay is a week your revenue isn't starting.

**Negotiation rules:**

1. **Protect liability cap at all costs.** "We can be flexible on [X], but
our liability cap of 12 months' fees is standard for SaaS companies at
our stage."
2. **Push back on IP indemnity expansion.** "We'll indemnify for our IP

### Phase 3: Outbound Procurement (Buying from Vendors)

**Vendor evaluation framework:**

1. **Security Review:** DPA signed? SOC2 report obtained? Sub-processors
documented?
2. **Commercial Terms:** Annual vs monthly? Auto-renewal? Price lock?
Termination for convenience?
3. **Data Processing:** What data do they access? Where is it stored? Who
are their sub-processors?
4. **Integration Risk:** How critical is this vendor to your product? What
happens if they go down or sunset the feature?

**Vendor contract red flags (when YOU are the buyer):**
- Auto-renewal with no notice period ("you're locked in for another year")
- Unilateral price increases ("we can raise your price by 20% at any time")

### Phase 4: Contract Management

**Store contracts somewhere you can find them:**

- Contract repository: DocuSign, PandaDoc, Ironclad, or at minimum — a
shared Google Drive folder with naming convention
- Key metadata per contract: counterparty, start date, end date, renewal
terms, contract value, auto-renewal (Y/N), termination notice deadline
- Calendar reminders: 90 days before auto-renewal or expiration

**Contract tools:**
- DocuSign ($10-40/mo): e-signatures, templates, basic management
- PandaDoc ($19-49/mo): proposals, contracts, e-signatures
- Ironclad ($$$): enterprise contract lifecycle management
- Common Paper: open-source standard contracts for B2B SaaS

**Where it fails**

- No standard MSA.
- Unlimited liability.
- Custom contracts for every deal.
- No auto-renewal tracking.
- Ignoring vendor security review.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[legal-for-founders]]
- [[data-privacy-compliance]]
- [[security-assessments]]
- [[soc2-compliance]]
- [[deal-desk]]
- [[business-insurance]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[legal-for-founders]]
- [[data-privacy-compliance]]
- [[security-assessments]]
- [[soc2-compliance]]
- [[deal-desk]]
- [[business-insurance]]

### In

- [[Method Index]]
- [[data-privacy-compliance]]
- [[gtm-spend-management]]
- [[legal-for-founders]]
- [[security-assessments]]
