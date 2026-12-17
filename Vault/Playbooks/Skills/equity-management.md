---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/equity-management.md`

# equity-management

Equity is the hardest-working tool in a startup's compensation arsenal — it

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Equity is the hardest-working tool in a startup's compensation arsenal — it
aligns incentives across founders, employees, advisors, and investors. The
mistake: treating equity as an afterthought, granting shares on napkins, and
discovering during Series A that your cap table is a disaster. This method
covers the complete equity stack: cap tables, 409A valuations, option types,
grant guidelines by role and stage, dilution modeling, and the tools that
keep it all clean.

### Phase 1: Equity Types

| Type | Who Gets It | Tax Treatment | Key Rules |
|---|---|---|---|
| **ISO (Incentive Stock Option)** | Employees only | No tax at exercise (AMT may apply). Capital gains if held 1yr+ after exercise, 2yr+ after grant. | $100K vest limit/yr. Must exercise within 90 days of leaving. |
| **NSO (Non-Qualified Stock Option)** | Advisors, contractors, anyone | Taxed at exercise (ordinary income on spread). | More flexible. No $100K limit. |
| **RSU (Restricted Stock Unit)** | Later-stage employees | Taxed at vest (ordinary income on FMV). No exercise cost. | Common post-Series B. Not great for early stage (taxed at vest even if illiquid). |
| **Restricted Stock** | Founders, very early employees | Taxed at grant (can be $0 if 83(b) filed). Capital gains on sale. | Founders should file 83(b) immediately. |

**Rule of thumb:** Early stage → ISOs for employees, NSOs for advisors.
Later stage → RSUs become more common.

### Phase 2: 409A Valuation

**What it is:** An independent appraisal of your common stock's fair market
value (FMV). Required by IRS to set the strike price for stock options.

**When to get one:**
- Before granting your first stock options (required by law)
- After every priced fundraising round
- Every 12 months (or when a material event occurs)
- Before an acquisition (the acquirer will require a recent 409A)

**Cost:** $1,000-3,000. Providers: Carta, Pulley, Aranca, Scalar.

**The 409A discount:** Common stock (what employees get) is valued at a
discount to preferred stock (what investors buy). Typical discounts: 10-30%
for early stage, narrowing at later stages.

**Why 409A matters:** If you grant options below FMV, both you and the

### Phase 3: Option Pool Planning

**Option pool sizing:**

| Stage | Pool Size | Who's in the Pool |
|---|---|---|
| Seed | 10-15% | Future employees, advisors |
| Series A | 15-20% | Expanding team — AEs, engineers, CS |
| Series B | 15-20% (refreshed) | Scaling all functions |
| Growth+ | 10-15% (ongoing) | Refreshes, executive hires |

**Key insight:** The option pool is created from pre-money shares at Series A.
This means the dilution from the pool comes ENTIRELY from founders and
existing shareholders, not from new investors. Negotiate for the SMALLEST
pool your hiring plan requires.

**Option pool calculator:**

### Phase 4: Equity Grant Guidelines

**By role and stage (approximate, adjust for your situation):**

| Hire # | Role | Grant Range |
|---|---|---|
| Founder | CEO/CTO | 25-50% each (with vesting) |
| 1st | Founding Engineer | 1-3% |
| 2-5 | Early Engineers | 0.5-1.5% |
| 1st | VP Engineering | 1-2% |
| 1st | VP Sales / CRO | 1-3% |
| 1-3 | AEs | 0.1-0.3% |
| 1st | Head of Marketing | 0.5-1.0% |
| 1st | Head of CS | 0.5-1.0% |
| 1st | Head of Product | 0.5-1.5% |

### Phase 5: Cap Table Management

**Your cap table must ALWAYS be current.** A messy cap table kills
fundraising and can kill an acquisition.

**Cap table best practices:**
1. Use cap table software (Carta, Pulley, AngelList Equity). NOT Excel.
2. Update immediately after every grant, exercise, or transfer.
3. Keep it clean: no "we'll figure out the details later" entries.
4. Model dilution before fundraising. Know exactly who owns what.
5. Get 409As on schedule. Don't let them lapse.

**Cap table software comparison:**
| Tool | Best For | Cost |
|---|---|---|
| **Carta** | Funded startups, Series A+ | $100-500/mo+ |

### Phase 6: Secondary Sales and Liquidity

**Can employees sell their shares?**
- Early stage: typically no (shares are illiquid)
- Series C+: sometimes. Company may run a tender offer.
- IPO: yes (but lockup periods apply)

**Founder secondary:** Some founders sell 5-10% of their shares in later
rounds to take money off the table. This is becoming more accepted. It
reduces pressure to exit prematurely.

**Where it fails**

- Cap table in Excel.
- No 409A valuation.
- Nowhere near enough equity for key hires.
- Forgotten option pool at fundraising.
- Missing 83(b) for founders.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[co-founder-dynamics]]
- [[fundraising-strategy]]
- [[first-hires-playbook]]
- [[legal-for-founders]]
- [[financial-modeling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[co-founder-dynamics]]
- [[fundraising-strategy]]
- [[first-hires-playbook]]
- [[legal-for-founders]]
- [[financial-modeling]]

### In

- [[Method Index]]
- [[employment-compliance]]
- [[executive-compensation]]
- [[exiting-company]]
- [[founder-comp-playbook]]
- [[fundraising-strategy]]
- [[legal-for-founders]]
- [[saas-outcomes]]
