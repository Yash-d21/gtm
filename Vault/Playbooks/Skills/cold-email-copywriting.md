---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/cold-email-copywriting.md`

# cold-email-copywriting

Write the emails that fill that architecture.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Cold email copy that converts is not about being clever. It is about being
relevant. The prospect asks two questions in the first two seconds: "Do I
know this person?" and "Is this relevant to me?" If the answer to either is
no, the email is deleted — regardless of how well the rest is written.

This method applies proven copywriting frameworks — PAS, BAB, AIDA, SPARK,
and the 3-line cold email framework — to produce emails that pass the
two-second test. It covers subject line construction, personalization tiers,
persona-specific voice variants, and the psychological triggers that drive
replies. It draws from Cialdini's principles of influence, Schwartz's
awareness levels, Ogilvy's advertising discipline, and Josh Braun's
problem-first approach.

The skill produces: complete email copy for each touch in a sequence, with
subject lines, body text, and CTAs. Includes variants by persona seniority
(VP, Director, Manager, IC) and by personalization tier (T1 merge, T2 segment,
T3 per-lead). When given a sequence map from `cold-email-strategy`, it writes
the copy for every touch. When given a single touch, it writes a single email.

The non-obvious rule: the best cold email is one that would work if you sent
it to a colleague. It sounds human, it references something specific, it asks
a low-friction question, and it never opens with "My name is X and I work at Y."

### Phase 1: Intake

Gather the following from the user. Ask all questions at once:

1. **What are we writing?** Full sequence (all touches) or single email?
If single, which touch number and goal?

2. **Target persona:** Title, industry, company stage/size, known pain points.

3. **Sequence map:** From `cold-email-strategy`. Need at minimum: touch goals,
word count limits, emotional targets per touch.

4. **Personalization tier:** T1 (merge fields only), T2 (segment-specific
templates), or T3 (deep per-lead, signal-anchored opening)? This determines
how we write the opening line.

5. **Trigger signal (if T3):** What specific signal are we anchoring to?
"Noticed you recently [funding round, job change, hiring surge, product
launch, conference talk, article, podcast]."

6. **Voice guidelines:** Does the company have a brand voice? If not: casual
and confident is the default. Sharp, thoughtful human — not a sales machine.

### Phase 2: Research

For each touch being written, gather the anchoring context:

1. **Pain point validation:** For this persona in this industry, what are
the 3-5 most acute pain points right now? Use industry reports, G2
reviews, Reddit communities, LinkedIn discussions to confirm. Don't
guess — find real language prospects use.

2. **Proof point sourcing:** What specific, named examples can we use?
"One [industry] company reduced [metric] by [X]% in [timeframe]."
If possible, name the company. If not, use enough specificity to be
credible: "A Series B fintech company with ~200 employees..."

3. **Objection mining:** What are the top 3 objections this persona has?
Source from: competitor G2 reviews (what do they complain about?),
LinkedIn comments on industry posts, Reddit, sales call recordings.
These become the material for Touch 5 (objection pre-handle).

4. **Competitor copy audit:** What are 3-5 competitors sending to this same

### Phase 3: Execution

Write the copy for each touch in the sequence. Follow these rules for every
touch, then apply the touch-specific framework.

#### Universal Rules (Apply to Every Touch)

1. **Subject line:** 2-4 words, lowercase, no punctuation. Looks like it
came from a colleague. Examples: "reply rates," "hiring ops," "Q2
forecast," "pipeline question," "your [role] stack," "[company] + [topic]."
Never: emojis, prospect's first name (signals automation), "Re:" or
"Fwd:" (dishonest), product names, urgency words.

2. **Opening line:** Never "My name is X and I work at Y." Never "I hope
this email finds you well." The opening line must earn the next sentence.
For T3: anchor to a specific signal. For T2: anchor to a shared context.
For T1: anchor to a universal pain point.

3. **Body:** Plain text only. No HTML, no images, no bold, no italics. Single-line breaks between sentences. Touch 1 stays under 80 words. One proof point beats a feature list.

4. **Voice:** "You/your" should outnumber "I/we" by about 3:1. Contractions. If it sounds like a brochure when read aloud, rewrite it.

5. **CTA:** Touch 1–2 is a question, not a meeting ask. A 30-minute call is not the first ask. Later touches can ask for something small, then a 15-minute call.

6. **Signature:** First name only.

**Personalisation tiers**

- T1: merge fields only. The opening is a pain the whole segment shares.
- T2: one template per segment. The opening is shared context for that segment.
- T3: one lead. The opening is one dated signal. Funding, job change, hiring, launch, or a talk. Not a college or a generic compliment.

**Shapes the skill names**

- 3-line: observation, why it matters, one ask. Under 80 words.
- SPARK, for a trigger: signal, problem, answer, result, the point.
- Hook, line, sinker: a narrow problem question, the pattern plus proof, then a small offer and a micro-commitment. The hook has to come from verified data.

### Phase 4: Delivery

Deliver the copy in the sequence order with clear labeling:

1. **Full sequence:** Every touch with complete subject line + body + signature.
2. **Persona variants (if requested):** At least one variant at a different
seniority level.
3. **A/B test candidates (if requested):** 2-3 subject line variants per touch,
2-3 opening line variants per touch.
4. **Copy audit (if requested):** Marked-up version of user's original email
with specific feedback and rewrite.

**Where it fails**

- "My name is X" opening.
- Too long.
- Feature dumps.
- Fake familiarity.
- Wrong awareness level.
- No CTA.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[cold-email-strategy]]
- [[reply-handling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[cold-email-strategy]]
- [[reply-handling]]

### In

- [[Home]]
- [[Obviously Awesome]]
- [[Becc Holland]]
- [[Awareness]]
- [[Method Index]]
- [[Pain Qualified Segments]]
- [[Personalisation]]
- [[Skill Catalog]]
- [[Stellar Cold Email]]
- [[Quotes]]
- [[a-b-testing]]
- [[ai-prompts-toolkit]]
- [[cold-email-strategy]]
- [[event-driven-outreach]]
- [[funding-signal-play]]
- [[multi-channel-outreach]]
- [[objection-handling]]
- [[rb2b-outbound-triggers]]
- [[reply-handling]]
