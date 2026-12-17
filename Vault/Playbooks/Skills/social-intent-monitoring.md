---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/social-intent-monitoring.md`

# social-intent-monitoring

Most outbound programs are volume-gated rather than timing-gated. Reps build

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Most outbound programs are volume-gated rather than timing-gated. Reps build
lists and send sequences regardless of whether anything has actually happened.
Social intent monitoring replaces that model: an AI agent watches public
social conversations continuously, and an email or DM only fires when a
qualifying event occurs in real time.

The mistake this method prevents: treating social platforms as broadcast
channels rather than signal feeds. Every competitor-mention comment, every
"does anyone have a recommendation for X" post, every founder publicly
describing a problem you solve — these are live intent signals that expire
within 24-72 hours. Catching them and acting fast beats the best cold copy
by a wide margin.

This method builds the full monitoring architecture: what to watch, how to
qualify signals, how to route them to enrichment and outreach tools, and
how to measure signal quality over time.

### Phase 1: Define Your Signal Taxonomy

Decide which social signals are worth acting on for your business. Not all
conversations are buying signals. The highest-value signals:

| Signal Type | Description | Urgency | Outreach Angle |
|---|---|---|---|
| **Competitor engagement** | Prospect comments on, likes, or shares competitor content | High — 24-48hr window | Offer comparison, address common pain with that competitor |
| **Problem statement post** | Founder or operator publicly describes a problem you solve | High — act within 12 hrs | Reference their exact words; offer a specific solution |
| **Recommendation request** | "Does anyone have a recommendation for X?" | Very High — act within 2 hrs | Direct reply + personal DM |
| **Hiring for GTM role** | Post about hiring SDR, RevOps, VP Sales — roles your product supports | Medium — 3-5 day window | Tie outreach to the hiring intent; new hires evaluate tools |
| **Funding reaction post** | Company or founder posts about closing a round | Medium — 1 week window | Congratulate + connect to common post-funding challenges |
| **Pain-point comment** | Target prospect comments on someone else's post about a problem | High — act within 48 hrs | Reference the comment thread; show understanding |
| **Content engagement pattern** | Prospect consistently engages with content in your category | Low/Medium — warm long-play | Nurture track; add to account monitoring |

Mitchum's rule: only act on signals where you can write a specific, non-generic

### Phase 2: Configure Social Listening

**Using Trigify (full agentic workflow):**
1. Create social listening searches for your target topics, competitors,
and keywords across LinkedIn, X, Reddit, and other configured sources.
2. Configure Signal types in the Signals tab — buying intent, hiring signals,
competitor mentions, product complaints, leadership changes.
3. Set score/severity thresholds to filter noise; only fire workflows above
your minimum signal confidence bar.
4. Set date windows — only act on signals from the past 24-72 hours; stale
signals lose their timing advantage.

**Keyword search strategy:**
- Competitor names + pain phrases ("Competitor X is too expensive", "left
Competitor X")

### Phase 3: Build the Enrichment and Qualification Layer

When a signal fires, the workflow must answer three questions before any
outreach is initiated:

1. **Is this person in ICP?** (job title, company size, industry, geography)
2. **Is this company on our target account list?** (or does it match ICP
firmographic criteria if not pre-listed?)
3. **Is there a reachable email?** (run through email enrichment with
deliverability verification before pushing to sequencer)

Typical workflow node sequence:

Use Trigify's built-in AI qualification agents to assess whether a post or
mention is genuinely relevant before enrichment credits are consumed.

### Phase 4: Craft Signal-Anchored Outreach

The outreach message must reference the specific signal. Generic openers
destroy the value of the signal layer.

**Fake personalisation (signal wasted):**
> "Hi Sarah, I noticed you're scaling your GTM team. Curious if you'd be
> open to a quick call about how we help companies like yours..."

**Signal-anchored message (Mitchum framework applied):**
> "Hi Sarah, Saw your comment on Chris's post about the SDR ramp problem —
> specifically your point about the first 60 days. We helped three teams
> at similar stages cut ramp from 90 to 45 days. Worth a conversation?"

Rules for signal-anchored messages:
- The first line must be traceable to the exact signal event
- Do not ask for a meeting in the first message; offer context or a question

### Phase 5: Route and Alert

Qualified signals with verified emails enter the sequencer. Uncontacted
high-value signals (CEO, VP-level with no email found) get a Slack alert
to the rep with the signal context included — enough for a manual LinkedIn
outreach.

Signal routing tiers:
| Account Tier | Signal Strength | Action |
|---|---|---|
| Named target account | Any qualifying signal | Immediate Slack alert + email enroll |
| ICP-match not on named list | High signal (recommendation request, problem post) | Email enroll + add to CRM |
| ICP-match not on named list | Medium signal (competitor engagement, hiring post) | CRM add + nurture track |
| Non-ICP | Any signal | Discard |

### Phase 6: Measure Signal Quality

Track signal performance separately from overall outreach metrics. The signal
layer needs its own feedback loop:

- **Reply rate by signal type** — which signal types generate the highest
reply rates? Reallocate monitoring budget to the highest-performers.
- **Signal-to-meeting rate** — of all signals that triggered outreach, what
percentage booked a meeting?
- **Signal freshness distribution** — what percentage of signals fired within
24 hours vs. 24-72 hours vs. older? Older signals should be deprioritized.
- **False positive rate** — signals that triggered enrichment and outreach
but were not actually relevant. Review and tighten keyword search or ICP
filter criteria.

Review signal performance weekly during ramp; monthly once stable.

**Where it fails**

- Acting on stale signals.
- Generic outreach from signal data.
- Enriching before filtering.
- Keyword search too broad.
- No feedback loop on signal quality.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[signal-scoring]]
- [[lead-enrichment]]
- [[hiring-signal-play]]
- [[multi-channel-outreach]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[signal-scoring]]
- [[lead-enrichment]]
- [[hiring-signal-play]]
- [[multi-channel-outreach]]

### In

- [[Method Index]]
