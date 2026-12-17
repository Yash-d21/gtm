---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/rb2b-outbound-triggers.md`

# rb2b-outbound-triggers

RB2B identifies website visitors at the **person level** — not just the company. Every identified visitor has a LinkedIn profile, job title, and company. This method converts that signal into outbound action: routing the right visitors to SDRs, enriching their contact data, and la

**Library:** [[LeadMagic gtm-skills]]

## How it does it

RB2B identifies website visitors at the **person level** — not just the company. Every identified visitor has a LinkedIn profile, job title, and company. This method converts that signal into outbound action: routing the right visitors to SDRs, enriching their contact data, and launching time-sensitive sequences that convert intent into meetings.

The core principle: **a visitor who identified themselves on your site is warmer than any cold list contact.** The window closes fast — within 48 hours, the buying intent signal decays by 50%. This method builds the pipeline that captures that window.

### 1. Visitor Routing Logic

Classify every RB2B-identified visitor before any outreach:

| Tier                 | Criteria                                                                                | Action                                                      | SLA              |
| -------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ---------------- |
| **Tier 1 — Hot**     | ICP fit score ≥80 + title is decision-maker/influencer + visited pricing/docs/demo page | Immediate SDR Slack alert + auto-enroll in 7-touch sequence | <15 min response |
| **Tier 2 — Warm**    | ICP fit score 50-79 OR title matches but low engagement                                 | Enrich contact → add to nurture sequence                    | <4 hours         |
| **Tier 3 — Monitor** | ICP fit <50 OR title is junior/irrelevant                                               | Log in CRM, no outbound                                     | None             |
| **Tier 4 — Exclude** | Competitor, vendor, existing customer, partner                                          | Suppress from outbound                                      | N/A              |

### 2. Contact Enrichment Pipeline

RB2B gives you name + LinkedIn + company. It does NOT give you verified email or phone. Build a waterfall:

1. **RB2B payload** → name, title, company, LinkedIn URL, pages visited, session duration
2. **Clay enrichment** → company firmographics (headcount, revenue, industry, tech stack)
3. **Email finding** → waterfall through LeadMagic, Apollo, Hunter, Datagma
4. **Email verification** → verify before sending (never send to unverified)
5. **Phone finding** → optional, for Tier 1 only (Lusha, ZoomInfo, LeadMagic)
6. **ICP scoring** → score against your ICP definition (firmographic + technographic + intent)

### 3. Trigger-Based Sequence Design

Build distinct cadences for each tier:

**Tier 1 — Hot Visitor Sequence (7 touches, 10 business days):**

| Touch | Day | Channel  | Trigger                                       | Goal                 |
| ----- | --- | -------- | --------------------------------------------- | -------------------- |
| 1     | 0   | LinkedIn | Connection request referencing their visit    | Acknowledge interest |
| 2     | 0   | Email    | Personalized — "saw you checking [page]"      | Start conversation   |
| 3     | 2   | Email    | Value drop — relevant case study or resource  | Provide value        |
| 4     | 4   | LinkedIn | Engage with their recent post/comment         | Build familiarity    |
| 5     | 6   | Email    | Specific question tied to their role/industry | Elicit response      |
| 6     | 8   | Phone    | Cold call referencing the visit + emails      | Direct contact       |
| 7     | 10  | Email    | Breakup email — "closing the loop"            | Last attempt         |

**Tier 2 — Warm Visitor Sequence (5 touches, 14 business days):**

### 4. Slack-to-SDR Handoff

Configure RB2B → Slack alert with structured payload:

### 5. Clay Automation Pipeline

Build the Clay workflow that connects RB2B to your sequencer:

1. **Trigger:** RB2B webhook fires on visitor identification
2. **Filter:** ICP fit score ≥50 (skip Tier 3/4)
3. **Enrich:** Waterfall email finding (LeadMagic → Apollo → Hunter)
4. **Verify:** Email verification (never skip)
5. **Score:** Update ICP score with firmographic enrichment data
6. **Route:** Assign to SDR via round-robin
7. **Enroll:** Push to sequencer (Smartlead/Instantly/Outreach) with correct cadence
8. **Log:** Create CRM record with source = "RB2B Visitor"

### 6. Measurement Framework

| Metric                         | Target                    | Why                            |
| ------------------------------ | ------------------------- | ------------------------------ |
| Visitors identified / week     | Baseline-dependent        | RB2B volume = top of funnel    |
| ICP fit rate (Tier 1+2)        | 30-50% of identified      | Not all visitors are buyers    |
| Enrichment success rate        | ≥70% verified email       | Waterfall effectiveness        |
| SDR response rate (within SLA) | ≥80%                      | Speed matters                  |
| Meeting booked rate (Tier 1)   | 5-10% of Tier 1 contacted | Conversion benchmark           |
| Meeting booked rate (Tier 2)   | 2-5% of Tier 2 contacted  | Lower intent, lower conversion |
| Pipeline sourced from RB2B     | Track monthly             | Attribution to RB2B channel    |

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[multi-channel-outreach]]
- [[website-visitor-identification]]
- [[lead-enrichment]]
- [[email-finding]]
- [[icp-scoring]]
- [[signal-scoring]]
- [[clay-automation]]
- [[reply-handling]]
- [[sending-platforms]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[multi-channel-outreach]]
- [[website-visitor-identification]]
- [[lead-enrichment]]
- [[email-finding]]
- [[icp-scoring]]
- [[signal-scoring]]
- [[clay-automation]]
- [[reply-handling]]
- [[sending-platforms]]

### In

- [[Method Index]]
