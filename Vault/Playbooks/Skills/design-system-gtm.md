---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/design-system-gtm.md`

# design-system-gtm

When AI agents generate sales collateral, pitch decks, one-pagers, social

**Library:** [[LeadMagic gtm-skills]]

## How it does it

When AI agents generate sales collateral, pitch decks, one-pagers, social
graphics, and emails, they need a brand system to reference. Without it,
every output has different colors, different fonts, different voice — and
your brand erodes across every customer touchpoint. This method defines a
complete AI-consumable design system with visual identity, voice/tone,
templates, and guardrails. Designed to be read by both humans and AI agents.

### Phase 1: Visual Identity System

**Color Palette — must include hex, RGB, and HSL:**

**CSS Variable Output (for agents generating HTML/CSS):**

**Typography System:**

**Spacing Scale (8px base):**
4, 8, 12, 16, 24, 32, 48, 64, 96, 128

**Border Radius:**
- Buttons, inputs: 8px
- Cards: 12px
- Modals: 16px

**Shadows:**
- Card: 0 1px 3px rgba(0,0,0,0.08)
- Elevated: 0 4px 12px rgba(0,0,0,0.1)

### Phase 2: Voice and Tone Guide

**Brand Voice Attributes (5 — be specific, not vague):**
1. **Direct** — no hedging, no "we believe," no "it could be argued." Say the thing.
2. **Data-backed** — every claim has a number or source. "Most teams" → "73% of teams."
3. **Opinionated** — take positions. "We recommend X, not Y" not "There are several approaches."
4. **Concrete** — "47% reply rate" not "industry-leading engagement."
5. **Confident but not arrogant** — "Here's what works" not "We're revolutionizing."

**Tone by Context:**
| Context | Tone | Example |
|---|---|---|
| Sales deck | Confident, data-heavy | "Teams using our platform see 47% reply rates within 30 days." |
| Case study | Narrative, specific | "Acme Corp was losing $2.3M/year to churn. Here's how they fixed it." |
| Email nurture | Helpful, low-pressure | "I noticed you downloaded our ROI calculator. Here are 3 ways customers use it." |

### Phase 3: Asset Templates

**Slide Master Template:**
- 16:9 aspect ratio
- Header: Inter 36px, primary color, left-aligned
- Body: Inter 18px, ink color
- Footer: company logo (bottom-right), slide number (bottom-left), 12px muted
- Data slides: charts in primary + accent palette, no decorative elements

**One-Pager Template:**
- A4/US Letter
- Header: logo + product name
- Hero: value prop (H2), one-line description, hero image
- Body: 3-column feature grid
- Social proof: 3 customer logos + 1 testimonial

### Phase 4: Brand Guardrails

**Always Acceptable (AI can generate without review):**
- Social graphics using brand colors, typography, and voice
- Email copy following tone guidelines
- Blog post drafts (human reviews before publishing)
- Data visualizations in brand style
- Landing page sections following template

**Requires Human Review:**
- Customer-facing decks (check data accuracy)
- Pricing pages (legal/commercial review)
- Press releases (legal review)
- Customer quotes/testimonials (customer approval)
- Any content referencing specific customers

### Integration with Claude Code Design

When using Claude Code to generate branded assets, load this method alongside
`claude-design` and `popular-web-designs`:

The agent should output CSS variables matching this design system's tokens
and follow the voice/tone guidelines for any copy it generates.

**Where it fails**

- Vague voice guidelines.
- RGB without hex.
- No CSS variable output.
- Ignoring dark mode.
- No guardrails.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[ui-ux-gtm]]
- [[landing-pages]]
- [[brand-kit]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[ui-ux-gtm]]
- [[landing-pages]]
- [[brand-kit]]

### In

- [[Method Index]]
- [[brand-kit]]
- [[landing-page-copy]]
- [[ui-ux-gtm]]
- [[v0-lander]]
- [[vibe-coding]]
