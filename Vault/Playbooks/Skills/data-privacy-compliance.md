---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/data-privacy-compliance.md`

# data-privacy-compliance

Privacy compliance went from "nice to have" to "existential requirement." GDPR

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Privacy compliance went from "nice to have" to "existential requirement." GDPR
fines reach 4% of global annual revenue or €20M (whichever is higher). CCPA
allows private lawsuits. Enterprise customers won't sign without a DPA and
SCCs. The mistake: treating privacy as a legal checkbox instead of an
operational program. This method covers the complete privacy compliance roadmap
for B2B SaaS: GDPR, CCPA, cookie consent, DPAs, SCCs, and building a privacy
program that passes enterprise security reviews.

### Phase 1: Privacy Law Scoping

**Which laws apply to you?**

| Law | Applies If | Key Requirements | Penalty |
|---|---|---|---|
| **GDPR** | You process data of ANY person in the EU/UK (regardless of where your company is) | Lawful basis, consent/legitimate interest, DPA, data subject rights, breach notification (72 hrs), DPO (in some cases) | Up to 4% of global annual revenue or €20M |
| **CCPA/CPRA** | $25M+ revenue OR 100K+ California consumers OR 50%+ revenue from selling data | Right to know/delete/opt-out, privacy notice, data inventory | $2,500 per violation ($7,500 intentional) + private right of action |
| **ePrivacy** | You use cookies or tracking in the EU | Cookie consent before non-essential cookies, clear disclosure | Up to 4% of global revenue |
| **PIPEDA (Canada)** | Processing Canadian personal data | Consent, purpose limitation, safeguards | Up to CAD $100K per violation |
| **LGPD (Brazil)** | Processing Brazilian personal data | Similar to GDPR — consent, rights, breach notification | Up to 2% of Brazilian revenue (capped at R$50M) |
| **State laws (US)** | Virginia, Colorado, Connecticut, Utah, etc. | Similar to CCPA — varies by state | Varies |

**Rule of thumb for B2B SaaS:** If you have ANY customers in the EU, GDPR
applies. If you have ANY users in California and meet thresholds, CCPA applies.
If you have a website, ePrivacy applies to EU visitors. If you don't know your

### Phase 2: GDPR Compliance Roadmap

**Step 1: Data Inventory / Data Mapping**
- Document: what data you collect, where it's stored, who has access, where
it's processed, how long you keep it, and your legal basis for processing
- Tools: spreadsheets work for early stage. OneTrust, DataGrail, or Securiti
for scale

**Step 2: Determine Your Role**
- **Data Controller:** You decide what data to collect and why. Most SaaS
companies are controllers of their customer data.
- **Data Processor:** You process data on behalf of someone else. AWS is
your processor. You are the controller.
- **Sub-Processor:** Your vendors who process data (AWS, Stripe, Intercom,
HubSpot, etc.)

### Phase 3: Cookie Consent

**Required for EU visitors (ePrivacy Directive + GDPR):**

1. **Cookie banner:** Appears on first visit. Must include:
- What cookies you use and why
- Option to accept all, reject all, or customize
- "Accept All" and "Reject All" must be equally prominent
- NO pre-ticked boxes (illegal under GDPR)
- NO "by continuing to browse, you accept" (illegal)

2. **Cookie categories:** Necessary, Preferences, Statistics, Marketing
- Necessary: can't be disabled (session, auth, CSRF)
- All others: must be opt-in

3. **Cookie consent tools:**
- CookieYes (free-$10/mo)

### Phase 4: CCPA/CPRA Compliance

**If you meet CCPA thresholds ($25M+ revenue OR 100K+ CA consumers OR 50%+ revenue from data sales):**

1. Privacy notice at collection
2. "Do Not Sell or Share My Personal Information" link on homepage
3. "Limit the Use of My Sensitive Personal Information" link
4. Respond to requests: know, delete, correct, opt-out within 45 days
5. Data retention schedule
6. Contracts with service providers (similar to DPAs)
7. Risk assessments for processing (CPRA addition)

### Phase 5: Privacy Tech Stack

| Tool | What It Does | Cost |
|---|---|---|
| **Termly** | Privacy Policy, ToS, Cookie Consent | $10-20/mo |
| **Iubenda** | Privacy Policy, Cookie Consent, ToS (multi-language) | $9-29/mo |
| **CookieYes** | Cookie consent banner, scanning | Free-$10/mo |
| **OneTrust** | Full privacy management (enterprise) | Custom |
| **DataGrail** | DSAR automation, data mapping | Custom |
| **Securiti** | Privacy ops, data mapping, DSAR | Custom |

**Where it fails**

- Copy-pasted privacy policy.
- No DPA ready for enterprise.
- Pre-ticked cookie consent.
- No breach notification plan.
- Ignoring CCPA until $25M.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[soc2-compliance]]
- [[legal-for-founders]]
- [[security-assessments]]
- [[vendor-contracts]]
- [[business-insurance]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[soc2-compliance]]
- [[legal-for-founders]]
- [[security-assessments]]
- [[vendor-contracts]]
- [[business-insurance]]

### In

- [[Method Index]]
- [[What we are missing]]
- [[business-insurance]]
- [[customer-onboarding]]
- [[deal-desk]]
- [[legal-for-founders]]
- [[security-assessments]]
- [[vendor-contracts]]
