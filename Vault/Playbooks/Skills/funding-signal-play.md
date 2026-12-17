---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/funding-signal-play.md`

# funding-signal-play

Outbound when an account raises.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

A funding announcement triggers a flood of identical "Congrats on the raise!"
emails — the opener every vendor sends, and the one that makes the fastest
path to the trash folder. The plays that convert start differently: they
connect the round's stated use-of-funds to a concrete operational problem
before the ask, they detect the signal before the press announcement using
SEC Form D filings and VC network feeds, and they stack the funding signal
with a corroborating indicator (hiring spike on the relevant team, exec hire
in your category) to cut false positives roughly in half. This method applies
the UserGems Buying Signals Benchmark and Amplemarket's signal-based selling
research to execute a 14-day, 5-touch sequence that hits the 48-hour contact
bar and measures performance against the 2–4x reply rate lift that timing-
relevant outreach produces over cold baseline.

### Phase 1: Signal Detection and Stacking (Day 0)

Set up monitoring across all four source layers — earliest detection wins:

| Source | Signal Type | Lead Time vs. Press |
|---|---|---|
| SEC Form D (EDGAR) | US private raises | Weeks earlier |
| Crunchbase alerts | Confirmed rounds | Same day or +1 |
| VC/founder LinkedIn + X | Announcement posts | Same day |
| TechCrunch / newsletter RSS | Feature coverage | Same day to +3 days |

After detection, stack the funding signal before acting. A single funding
event is noisy. Per Getcleed's signal stacking research, require at least one
of these corroborating signals before proceeding to Phase 2:

- **Hiring spike:** 3+ open roles on the team your product serves, posted
within 30 days of the funding announcement.
- **Relevant exec hire:** A new VP or Director in your buyer's function,
announced within 60 days.

### Phase 2: Rapid Account Research (Day 0–1)

Within 24 hours of confirmed signal stack:

- Round size, lead investor, and stated use of funds from press or Form D.
- Current team size and open roles (LinkedIn Jobs, Greenhouse, Lever).
- Tech stack in your category (BuiltWith, G2, job descriptions).
- Founder/CEO or target exec LinkedIn: recent posts, self-described priorities.
- Map use-of-funds to your product's value: identify the one or two stated
spending areas where your product is operationally relevant. This becomes
the opening line of every touch — not a congratulations.

### Phase 3: 5-Touch 14-Day Sequence

Prime outreach window: days 2–14 (Amplemarket), with first touch inside 48
hours (UserGems conversion bar).

**Day 1 — Email Touch 1 (Use-of-Funds Alignment):**

Subject: `[Company]'s [Series X] → [stated use area] question`

Body: Skip the generic congratulations. Open with the use-of-funds connection:
> "Saw [Company] closed [Series X] to [stated use — e.g., expand your sales
> team]. The teams I work with post-[Series] typically hit [specific friction
> at their stage] within the first 60 days of that build-out. How are you
> approaching [specific domain]?"

**Day 2 — LinkedIn Connection:**

Connect with the CRO, VP Sales, RevOps lead, or the exec who just received
the budget. Reference their post about the raise, not a congratulations opener.
Personalize using their stated priorities from their own posts.

**Day 4 — Email Touch 2 (Stage-Matched Proof Point):**

### Phase 4: Multi-Thread Expansion

If no reply from primary contact after Touch 2, expand within the organization:

- **VP Engineering** if the use-of-funds includes a product build (product-
led fit).
- **Head of Growth / Demand Gen** if the funds are allocated to pipeline
generation.
- **The lead VC investor**: a warm introduction request through your network
is often faster than cold threading into a funded company.

Do not contact multiple threads simultaneously with identical content —
route each persona to the use-of-funds area that maps to their function.

### Phase 5: Measurement

Track per funding event and compare against your non-trigger baseline:

| Metric | Target | Benchmark Source |
|---|---|---|
| Time from signal to first touch | ≤48 hours | UserGems Benchmark |
| Reply rate (signal-triggered) | 8–15% | Amplemarket Guide |
| Reply rate lift vs. cold baseline | 2–4x | Amplemarket Guide |
| Opportunity creation rate | Track per quarter | UserGems Benchmark |
| Vendor selection window | Close within 90 days of raise | UserGems (71% stat) |
| Signal stack score at entry | ≥2 signals | Getcleed stacking guide |

Review monthly. If reply rate falls below 2x lift, inspect: are signals
being acted on within 48 hours? Is the opening line connected to use-of-funds
or reverting to generic congratulations?

**Where it fails**

- Opening with "Congrats on the raise!" This is what every other vendor
- Monitoring only TechCrunch and Crunchbase.
- Acting on funding alone without signal stacking.
- Contacting the account more than two weeks after the announcement.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[signal-scoring]]
- [[list-building]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[signal-scoring]]
- [[list-building]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[clay-loops-toolkit]]
