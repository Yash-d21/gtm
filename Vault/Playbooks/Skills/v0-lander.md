---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/v0-lander.md`

# v0-lander

v0 by Vercel is the fastest way to build a production-quality landing page.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

v0 by Vercel is the fastest way to build a production-quality landing page.
You describe the page in natural language. v0 generates React/Next.js/Tailwind
code. You iterate conversationally. You export and deploy. What used to take
a designer + developer 1-2 weeks now takes a founder or marketer 2-4 hours.
This method is a step-by-step playbook for building every type of GTM landing
page with v0.

### Phase 1: Preparation (Before You Open v0)

**Define 5 things before your first prompt:**

1. **The page type:** Landing page, pricing page, waitlist page, event page,
feature announcement, or microsite?
2. **The audience:** Who are they? What matters to them?
3. **The action:** What ONE thing do you want them to do? (Start trial,
book demo, join waitlist, buy now)
4. **The brand:** Colors (primary/secondary/neutrals), font (Inter is safe),
tone (professional, playful, technical, premium)
5. **The reference:** What existing site should this feel like? "Clean like
Stripe" or "Technical like Vercel" or "Bold like Linear"

**Brand context document (paste into your first v0 prompt):**

### Phase 2: Generate the Page (Prompt Engineering)

**The master prompt template:**

**Why this prompt works:**
- It specifies every section in order (v0 builds top-to-bottom)
- It includes visual styling (colors, typography, spacing)
- It includes technical requirements (responsive, accessible)
- It gives concrete examples ("Start free trial" not "CTA here")

### Phase 3: Iterate Section by Section

**Don't fix everything in one prompt. Iterate section by section:**

### Phase 4: Generate Individual Components

**When the full page is good but one section needs more work:**

v0 will regenerate just that component. Replace the existing section with
the improved version.

### Phase 5: Polish for Production

**Before deploying, iterate on:**

1. **Copy:** Replace all lorem ipsum with real copy. "v0 will generate
placeholder text — you MUST replace it." Write real headlines, real
value props, real testimonials.

2. **Images:** Replace placeholders with real images:
- Hero: product screenshot (Cmd+Shift+4, upload to v0)
- Customer logos: actual customer logos (upload)
- Testimonial headshots: actual customer photos

3. **Links:** Connect all buttons and links:
- "Start free trial" → signup URL
- "Book demo" → Calendly link
- "See pricing" → pricing section anchor

### Phase 6: Export and Deploy

**Option A: Deploy directly from v0 (fastest)**
1. Click "Deploy" in v0
2. Connect your Vercel account
3. Add custom domain in Vercel settings
4. Done — live in under 5 minutes

**Option B: Export to Next.js project (more control)**
1. `npx shadcn@latest add [component-url]` — adds v0 component to your
existing Next.js project
2. Or: Copy the code manually from v0 → paste into your project
3. `git push` → Vercel auto-deploys on push

**Option C: Export as static HTML (simplest)**
1. Copy the generated HTML/CSS

### Phase 7: Post-Launch Iteration

**After launch, iterate based on data:**

**Where it fails**

- One-shot prompting.
- Generic output without brand context.
- Placeholder content shipped to production.
- Not iterating on mobile.
- No form connection.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[vibe-coding]]
- [[vibe-marketing]]
- [[landing-pages]]
- [[design-system-gtm]]
- [[ui-ux-gtm]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]
- [[vibe-coding]]
- [[vibe-marketing]]
- [[landing-pages]]
- [[design-system-gtm]]
- [[ui-ux-gtm]]

### In

- [[Method Index]]
- [[landing-page-copy]]
- [[vibe-coding]]
