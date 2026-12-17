---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/tracking-plan.md`

# tracking-plan

Most companies have tracking — they just don't have a plan. Events fire into

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most companies have tracking — they just don't have a plan. Events fire into
the void. Pixels fire twice (or never). Marketing attributes credit to the
wrong channel. Product doesn't know what marketing tracks. Nobody trusts the
data. The mistake: adding tracking ad-hoc without a unified plan. This method
covers the complete analytics tracking architecture for PLG and B2B SaaS:
event taxonomy, pixel strategy, attribution architecture, CDP implementation,
and the analytics stack that makes it all work together.

### Phase 1: The Tracking Plan Document

**What it is:** A single source of truth for every event, property, and
destination in your analytics infrastructure. Every developer, marketer,
and analyst references the same document.

**The Tracking Plan template (Google Sheets / Notion / Avo):**

### Phase 2: Event Taxonomy for PLG and SaaS

Build the event taxonomy in `references/event-taxonomy.md` when the task needs the full PLG/SaaS event library. In SKILL.md, capture only the chosen event groups, naming rules, owners, and QA gates.

### Phase 3: Pixel Strategy (1P and 3P Tagging)

**The progressive pixel architecture:**

**Pixel implementation hierarchy:**

**Pixel audit checklist:**

### Phase 4: Attribution Architecture

**Multi-touch attribution model:**

**Attribution data flow:**

### Phase 5: CDP Implementation

Use `references/cdp-implementation.md` for the full Segment/RudderStack/mParticle/warehouse routing patterns. In the main response, summarize chosen destination routing, identity policy, suppression rules, and QA checks.

### Phase 6: PLG-Specific Analytics

**The PLG funnel (measure every transition):**

**Key PLG metrics:**

| Metric | Formula | Target |
|---|---|---|
| PQL (Product-Qualified Lead) Rate | PQLs / Total Signups | 10-20% |
| Time to Value (TTV) | Days from signup to activation | < 7 days |
| Free-to-Paid Conversion | Paid accounts / Trial starts | 3-8% |
| DAU/MAU | Daily Active / Monthly Active | > 20% (sticky) |
| Feature Adoption Rate | Users using feature / Total users | > 30% (per core feature) |
| Viral Coefficient | Invites per user × acceptance rate | > 0.5 (viral if > 1.0) |
| Expansion MRR Rate | Expansion MRR / Starting MRR | > 3% monthly |

**PLG analytics stack:**

### Phase 7: The Analytics Governance Playbook

**Tracking plan governance:**
1. **Document first, implement second.** Every event goes into the tracking
plan BEFORE a developer writes code.
2. **Event dictionary is law.** No untracked events. No undocumented properties.
If it's not in the dictionary, it doesn't exist.
3. **Breaking changes are forbidden.** Properties can be added. Never removed.
Events can be deprecated (stop sending). Never deleted.
4. **Review cadence:** Monthly with product + marketing + data. Quarterly full
audit. Remove unused events. Consolidate near-duplicates.

**Testing and validation:**
- Segment: Source Debugger (real-time event stream)
- Amplitude: Event Explorer (verify events arriving)

**Where it fails**

- Tracking without a plan.
- Client-side only.
- Duplicate events.
- Marketing and product tracking disconnected.
- No attribution on signup.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[event-analytics]]
- [[gtm-metrics]]
- [[campaign-analytics]]
- [[1p-tagging-pixels]]
- [[attribution]]
- [[a-b-testing]]
- [[cs-analytics-dashboards]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[event-analytics]]
- [[gtm-metrics]]
- [[campaign-analytics]]
- [[1p-tagging-pixels]]
- [[attribution]]
- [[a-b-testing]]
- [[cs-analytics-dashboards]]

### In

- [[Method Index]]
- [[analytics-toolkit]]
- [[technical-seo-audit]]
