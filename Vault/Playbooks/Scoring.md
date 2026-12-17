---
tags:
  - gtm-engineering
  - playbook
  - scoring
status: seed
company:
date: 2026-12-14
---

`Vault/Playbooks/Scoring.md`

[[Home]]

# Scoring

Two scores. They answer different questions. Mixing them is how a hot logo with no fit, or a perfect fit with no reason to call, both get the same email.

## Fit score

[[icp-scoring]]. Could they buy, and would we want them if they did?

Starting weights, before your own win/loss data replaces them:

- Firmographic 40%. Industry, size, revenue, geography, funding stage.
- Technographic 30%. Must-have tools, disqualifying tools, stack maturity.
- Behavioral 20%. Hiring, growth, funding recency, content, events.
- Intent inside the fit model 10%. Category search, reviews, a job change, a site change.

ICP Score = (Firmographic × 0.40) + (Technographic × 0.30) + (Behavioral × 0.20) + (Intent × 0.10)

A negative persona sets the score to zero before the formula. Tiers: A 80–100, B 60–79, C 40–59, D below 40. D is not pursued.

Calibrate with coverage times win-rate lift. Weight what predicts a win in your deals, not what sounds like a good ICP in a workshop.

## Signal score

[[signal-scoring]]. Should we talk this week?

Also 0–100, with its own tiers and its own clock. Hot is 80–100 and goes out within 24 hours. The full buckets are on [[Signals]].

Only the single most relevant signal counts as the reason for the email.

## How to use both

1. Fit first. Drop D, and drop any negative persona, before you spend a credit. That is the same gate as [[Enrichment Waterfall]].
2. Among the accounts that fit, sort by signal score.
3. The email lead is the one signal, not the fit attributes. "You are a 200-person SaaS company" is not a reason to write today.

[[Clay GTM]] is the business version of step 1. They narrowed until the non-ICP customers were gone, then earned the right to widen.

## Links

- [[icp-scoring]]
- [[signal-scoring]]
- [[ICP]]
- [[Signals]]
- [[Enrichment Waterfall]]
- [[Clay GTM]]

## Connected Nodes

### Out

- [[Home]]
- [[icp-scoring]]
- [[signal-scoring]]
- [[Signals]]
- [[Enrichment Waterfall]]
- [[Clay GTM]]
- [[ICP]]

### In

- [[Home]]
- [[The Qualified Sales Leader]]
- [[Clay GTM]]
- [[Trigger Outbound]]
- [[John McMahon]]
- [[ABM Tiers]]
- [[ICP]]
- [[Outbound Economics]]
- [[Pain Qualified Segments]]
- [[Qualification]]
- [[Signals]]
- [[MEDDPICC on camera]]
