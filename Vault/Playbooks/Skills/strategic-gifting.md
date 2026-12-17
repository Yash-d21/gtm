---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/strategic-gifting.md`

# strategic-gifting

"Send a mug, call it ABM" wastes budget and annoys buyers. **Strategic gifting**

**Library:** [[LeadMagic gtm-skills]]

## How it does it

"Send a mug, call it ABM" wastes budget and annoys buyers. **Strategic gifting**
is a **relationship signal** — proof you researched the person, respect their
policy, and timed the touch to the deal journey. **John Ruhlin's Giftology**
teaches go-deep-not-wide: one remarkable gift beats 100 logo pens. **Sendoso**
(and peers Alyce, Reachdesk, Postal.io) operationalize logistics — address
verification, warehouse, CRM triggers — but **cannot replace** Giftology
personalization.

Gifting is **not** bribery, review incentives (see `review-platforms` ToS), or
a substitute for solving business pain. Use inside ABM programs (`abm-strategy`)
with tier budgets and compliance gates.

### Phase 1 — Gift vs No Gift Decision

| Send gift when | Do NOT send |
|---|---|
| Tier 1/2 ABM account with research done | Cold outbound with no relationship |
| Post-discovery — reference their words | Active price negotiation |
| Post-close thank-you | Trying to "unstick" stalled deal (bribery) |
| Champion appreciation mid-cycle | Exceeds known company gift cap |
| Event no-show recovery (personal) | Generic holiday blast to list |

**Stalled deal?** Load `buyer-indecision` (JOLT) — not bigger gifts.

### Phase 2 — Giftology Principles (Ruhlin)

Load `references/giftology-ruhlin.md`.

1. **Go deep, not wide** — budget into fewer remarkable gifts
2. **3-gift system** — recipient / family / team
3. **Personalization > price** — hobby, alma mater, conversation callback
4. **Story is the gift** — object delivers the narrative
5. **No logo** — swag is advertising, not gifting
6. **Handwritten note** — 3 sentences, references specific conversation

### Phase 3 — Platform Selection

Load `references/gifting-platforms.md`.

| Platform | Best for |
|---|---|
| **Sendoso** | Salesforce/HubSpot teams, mixed eGift + physical, SDR/AE self-serve |
| **Alyce** | Enterprise compliance, recipient choice ("pick your gift") |
| **Reachdesk** | Global ABM, warehouse + marketplace |
| **Postal.io** | Direct mail + handwritten at scale |
| **Manual / local** | Tier 1 ultra-custom (Ruhlin-style concierge) |

**Integrations:** CRM task on send, attribution field `gift_sent_date`, amount,
story note. One-direction log — never automate gift without AE approval on Tier 1.

### Phase 4 — Budget by ABM Tier

Load `references/gifting-by-tier.md`.

| Tier | Accounts | $/account/year | Gift types |
|---|---:|---:|---|
| 1 (1-to-1) | 5–15 | $500–2,000 | Custom physical, team experiences |
| 2 (1-to-few) | 15–50 | $150–500 | Cluster mailer + modest personal |
| 3 (1-to-many) | 50–200+ | $25–75 | eGift, book, useful tool — no junk swag |

Track **cost per meeting held** and **cost per opp created** — not sends.

### Phase 5 — Gifting Sequence Timeline

Load `references/gifting-sequence.md`.

| Moment | Gift? | Example |
|---|---|---|
| Pre-first meeting | No | — |
| Post-discovery (D3–5) | Small personal | Reference call detail |
| Mid-evaluation W3–4 | Team gift | Catered lunch, team asset |
| Negotiation / legal | No | — |
| Post-close D1 | Family / thank you | Ruhlin Gift 2 |
| 90d post-close | Check-in gift | Retention bowtie |

Coordinate with email: mail arrives **before** email references it (abm-1-to-few Week 2 pattern).

### Phase 6 — Compliance & Buyer Policies

Load `references/gift-compliance.md`. Gifting spend on Ramp → `gtm-spend-management`
(GTM-GIFT card, monthly cap per tier).

- Ask champion: "What's your gift policy limit?"
- Federal / industry rules (gov, healthcare, finance) — often **zero**
- Never exceed disclosed cap; document in CRM
- Finance may require gift disclosure on vendor forms — `vendor-contracts`
- **Anti-bribery:** gift must be defensible as relationship marketing, not quid pro quo

### Phase 7 — Sendoso Campaign Build

Load `references/sendoso-playbook.md` + `templates/sendoso-campaign.md`.

1. Create **Touch** aligned to ABM play (not standalone blast)
2. Enable address confirmation for physical
3. Manager approval workflow for >$X
4. Personalization fields: `first_name`, `account`, `note` from AE
5. Trigger: manual (Tier 1) or CRM workflow (Tier 3 eGift)
6. SLA: SDR contacts within 24h of delivery scan

### Phase 8 — Multi-Stakeholder Gifting

For buying committees (`multi-thread-orchestration`):

| Role | Gift approach |
|---|---|
| Champion | Personal Giftology (Gift 1) |
| Economic buyer | Conservative; often eGift or book — check policy |
| Blocker | Usually no gift — solve concern |
| End users | Team gift (Gift 3) after pilot success |

Never gift only champion while ignoring EB on enterprise deals.

### Phase 9 — Measurement

| Metric | Target (directional) |
|---|---|
| Delivery → meeting booked | Track per tier |
| Gift-assisted opp creation | CRM field required |
| Cost per meeting | <1/10 expected ACV |
| Policy violations | Zero |

**Where it fails**

- Sendoso without strategy.
- Logo swag.
- Gift to unstick deal.
- Ignore gift cap.
- No follow-up.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[abm-strategy]]
- [[abm-1-to-1]]
- [[abm-1-to-few]]
- [[multi-thread-orchestration]]
- [[account-selection]]
- [[pipeline-management]]
- [[cold-email-strategy]]
- [[event-driven-outreach]]
- [[gtm-spend-management]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[abm-strategy]]
- [[abm-1-to-1]]
- [[abm-1-to-few]]
- [[multi-thread-orchestration]]
- [[account-selection]]
- [[pipeline-management]]
- [[cold-email-strategy]]
- [[event-driven-outreach]]
- [[gtm-spend-management]]

### In

- [[Method Index]]
- [[gtm-spend-management]]
