---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/signal-scoring.md`

# signal-scoring

Rank accounts on hiring, funding, tech, and intent.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most prospects aren't ready to buy. Signals separate the ones who are from the
ones who might be someday. A signal-anchored outreach program consistently
outperforms list-blast approaches — triggers beat blasts every time.

This method builds a configurable signal scoring system. You define which signals
matter for your business, assign weights, and produce tiered lead lists that
tell your team exactly who to contact first and why.

### Phase 1: Define Signal Taxonomy

Choose from four categories. Assign weights based on what correlates with
closed-won deals in your sales data:

| Signal Category | Example Signals | Default Weight |
|---|---|---|
| **Hiring** | Job postings for roles your product supports, team expansion, new leadership | 0-25 pts |
| **Funding** | Recent round closed, new investor, funding amount | 0-20 pts |
| **Tech Stack** | Added complementary tool, removed competitor, new technology adoption | 0-25 pts |
| **Intent** | Website visits, content downloads, search behavior, review site activity | 0-30 pts |

Total possible: 100 points. Adjust weights based on your sales data — weight the
signals that correlate with closed-won.

### Phase 2: Configure Signal Detection

For each signal category, set up detection sources:

- **Hiring**: Job board search (LinkedIn, Indeed, Greenhouse). Sales hiring =
highest signal. LeadMagic Jobs Finder for automated detection.
- **Funding**: Crunchbase, PitchBook, news monitoring.
- **Tech Stack**: BuiltWith, Wappalyzer, Clay technographics. Monthly snapshots
with change detection.
- **Intent**: Bombora, G2, LeadMagic Company Search for firmographic signals.

### Phase 3: Score Each Account

For each target account:
1. Check each signal category
2. Apply the weight for each detected signal
3. Sum to get total signal score (0-100)

Priority rule for multiple signals: score only the single most relevant signal
per account. Recency + specificity determines which signal leads.

### Phase 4: Tier and Route

| Tier | Score Range | Action | SLA |
|---|---|---|---|
| **A — Hot** | 80-100 | Immediate personalized outreach. Multi-thread. | Within 24 hours |
| **B — Warm** | 60-79 | Enroll in sequence. Monitor for new signals. | Within 3 days |
| **C — Cool** | 40-59 | Nurture track. Re-score in 30 days. | Nurture drip |
| **Discard** | <40 | Not yet. Re-evaluate quarterly. | No action |

**Where it fails**

- Acting on too many signals per account.
- Weights not calibrated to your data.
- Stale signals.
- No action on signals.
- Equal-weight scoring.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[icp-scoring]]
- [[lead-enrichment]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[icp-scoring]]
- [[lead-enrichment]]

### In

- [[Home]]
- [[Method Index]]
- [[Personalisation]]
- [[Scoring]]
- [[Signals]]
- [[Skill Catalog]]
- [[ai-prompts-toolkit]]
- [[ai-sdr-setup]]
- [[clay-loops-toolkit]]
- [[cold-calling]]
- [[funding-signal-play]]
- [[icp-scoring]]
- [[inbound-triage]]
- [[lead-finding]]
- [[leadmagic-job-change]]
- [[proactive-alerts]]
- [[rb2b-outbound-triggers]]
- [[social-intent-monitoring]]
