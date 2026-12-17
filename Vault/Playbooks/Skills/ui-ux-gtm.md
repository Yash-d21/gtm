---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/ui-ux-gtm.md`

# ui-ux-gtm

GTM tools live or die on usability. A landing page with beautiful design that

**Library:** [[LeadMagic gtm-skills]]

## How it does it

GTM tools live or die on usability. A landing page with beautiful design that
converts at 1% loses to an ugly page converting at 4%. The mistake: designing
for aesthetics over conversion, or for desktop over mobile, or for perfect
vision over real-world accessibility. This method covers UI/UX patterns for
every GTM surface — landing pages, forms, signup flows, dashboards, and
onboarding — with a ruthless focus on conversion, accessibility, and mobile
performance.

### Phase 1: Landing Page Architecture

**Conversion-first landing page structure (top to bottom):**

1. **Hero (above fold — 3 seconds to communicate value):**
- Headline: The outcome, not the feature. "Close more deals" > "CRM software"
- Subhead: One sentence. "Automate prospecting and enrichment so your team
spends time selling, not researching."
- Hero image: Product screenshot (real, not illustration) or demo video
- Primary CTA: "Start free trial" or "Get a demo" — one CTA only
- Secondary link: "See how it works" (for people not ready to commit)

2. **Social proof (immediately after hero):**
- Customer logos (5-8 recognizable names)
- Key stat: "Used by 2,000+ sales teams"
- Testimonial: One quote from a named customer with photo

### Phase 2: Form Design

**The 8 rules of high-converting forms:**

1. **Fewest fields possible.** Every field is a friction point. Start with:
Email only. Add more fields via progressive profiling AFTER signup.

2. **Single column layout.** Multi-column forms confuse users about field
order. Users scan vertically. Single column always.

3. **Top-aligned labels.** Labels above fields (not left-aligned) reduce
completion time by 50% (Google/EYE tracking studies).

4. **Inline validation.** Validate as user types, not after submit.
- Valid: green checkmark
- Invalid: red border + error message below field
- Error message must say: what's wrong + how to fix it

5. **Clear error messages (not vague):**

### Phase 3: Signup and Onboarding Flow

**Signup flow:**

1. Email → Password → "Create account" (3 fields max)
2. Verify email (6-digit code or magic link — NOT "check your email and come
back")
3. Onboarding: "What's your goal?" (1 question, multiple choice)
4. Product tour: 3 steps, skippable, 30 seconds total
5. Empty state: "Here's what you'll see when you have data" + "Get started"
button

**Time-to-value (TTV) targets:**

| Product Type                    | TTV Target  | How                                           |
| ------------------------------- | ----------- | --------------------------------------------- |
| Free tool (calculator, checker) | <30 seconds | Instant result, no signup required            |

### Phase 4: Dashboard Design

**Dashboard layout principles (Nielsen Norman Group):**

1. **Most important metric first** — top-left, largest visual weight
2. **Trend over point** — "Up 12% from last month" > "$52,340"
3. **Red/Yellow/Green thresholds** — contextualize numbers
4. **Filters persist** — don't reset filters when navigating
5. **Exportable data** — "Download CSV" on every data view
6. **Date range presets** — "Last 7 days," "Last 30 days," "This quarter"

**KPI dashboard wireframe:**

### Phase 5: Accessibility (WCAG 2.2 AA)

**11-point accessibility checklist:**

| #   | Requirement                              | How to Test                                   |
| --- | ---------------------------------------- | --------------------------------------------- |
| 1   | Color contrast ≥ 4.5:1 (normal text)     | WebAIM Contrast Checker                       |
| 2   | Color contrast ≥ 3:1 (large text, 18px+) | WebAIM Contrast Checker                       |
| 3   | Don't use color alone to convey info     | Add icons, text, or patterns                  |
| 4   | All images have alt text                 | Screen reader audit                           |
| 5   | Forms have associated labels             | `<label for="id">`                            |
| 6   | Keyboard navigation works                | Tab through entire page                       |
| 7   | Focus indicators visible                 | `:focus-visible { outline: 2px solid blue; }` |
| 8   | Skip navigation link                     | `<a href="#main">Skip to content</a>`         |
| 9   | ARIA labels on interactive elements      | `aria-label="Close dialog"`                   |

**Where it fails**

- Design over conversion.
- Too many fields.
- Inaccessible color choices.
- No mobile testing.
- Vague error messages.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[landing-pages]]
- [[design-system-gtm]]
- [[a-b-testing]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[landing-pages]]
- [[design-system-gtm]]
- [[a-b-testing]]

### In

- [[Method Index]]
- [[brand-kit]]
- [[design-system-gtm]]
- [[landing-page-copy]]
- [[landing-pages]]
- [[v0-lander]]
- [[vibe-coding]]
