---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/reply-handling.md`

# reply-handling

Classify replies and decide the next action.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

A positive reply to a cold email is worth nothing if it goes unanswered for
three days. Reply handling is where pipeline is won or lost — not in the
outbound send, but in the speed and quality of the response. Most teams
invest heavily in outbound copy and sequences but treat reply handling as
an afterthought, losing 30-50% of positive replies to slow response times
or poorly handled objections.

This method produces a complete reply handling framework: an 8-category
classification taxonomy for inbound replies, auto-reply templates for
common scenarios, human escalation rules with SLA-based routing, and
objection handling playbooks mapped to Force Management's Command of the
Message framework. It covers both automated handling (sending platform
auto-responders) and human-handoff workflows (SDR → AE routing).

The non-obvious rule: every reply falls into one of exactly 8 categories.
If your reply handling system tries to handle 20+ nuanced scenarios, it
breaks. If it only handles 3-4 (interested, not interested, out of office),
it leaks pipeline. Eight categories is the research-backed sweet spot that
balances coverage with operational simplicity.

### Phase 1: Intake

Gather the following from the user. Ask all questions at once:

1. **Sending platform:** Smartlead, Instantly, Salesforge, Apollo, other?
This determines what reply automation capabilities are available.

2. **CRM:** Salesforce, HubSpot, Attio, Pipedrive, other? This determines
how replies are tracked and routed.

3. **SDR team structure:** Who handles replies? SDR first, then AE escalation?
AE handles everything? Single founder doing it all? This determines
routing rules.

4. **SLA targets:** What's the speed-to-lead target for positive replies?
15 minutes is best practice. What's the target for objection replies?
Same day.

5. **Meeting booking process:** How are meetings booked? Calendar link
auto-sent? SDR manually schedules? This determines the "positive reply"
auto-response format.

### Phase 2: Research

Before building the reply framework, research current state:

1. **Audit current reply handling:** If already sending email, pull the last
30-90 days of replies. Categorize every reply manually into the 8 categories
(see Phase 3). Calculate: what percentage falls into each category? What's
the median response time per category? What's the conversion rate from
positive reply → meeting booked?

2. **Identify leak points:** Where are replies being lost?
- Replies that went unanswered for >24 hours?
- Positive replies that didn't convert to meetings?
- Objection replies that could have been salvaged?
- Automatic replies (out of office) that caused unnecessary sequence pauses?

3. **Map current objection patterns:** From the reply audit, catalog every
unique objection and its frequency. Map each objection to the Force
Management CoM framework: which CoM element does it challenge?

### Phase 3: Execution

#### Step 1: Define the 8-Category Taxonomy

Use `references/reply-taxonomy.md` for the full classification table. In the main output, show the selected categories, routing owner, SLA, automation status, and escalation threshold.

#### Step 2: Write Auto-Reply Templates

For each category that gets an auto-reply, write the template.

Template rules:
- Sound human. Auto-replies that sound auto-generated damage credibility.
- Use the prospect's first name from the reply.
- Match the prospect's tone (formal if they're formal, casual if casual).
- Include a clear next step or closure.
- No marketing language. No "we're excited to..." or "our solution..."
- Signature: first name only.

**Category 1 template (Meeting Interest):**
"[First name] — great to hear from you. Here's my calendar — grab a time
that works and I'll confirm: [link]

### Phase 4: Delivery

Deliver a complete reply handling playbook:

1. **8-Category Taxonomy:** Full definitions, examples, and routing for each category.
2. **Auto-Reply Templates:** Complete templates for each auto-handled category with platform-specific formatting.
3. **Escalation Matrix:** SLAs, triggers, and routing rules with time targets.
4. **Objection Response Frameworks:** CoM-mapped responses for the top 5-10 objections.
5. **Platform Configuration Guide:** Step-by-step setup for the user's platform.
6. **Monitoring and QA:** How to audit reply handling weekly, what metrics to track.

**Where it fails**

- Auto-responding to everything.
- Slow response to positive replies.
- Arguing with "not interested." When someone says they're not
- Treating all objections the same.
- Missing the referral opportunity in Category 5.
- Not pausing on OOO properly.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[sending-platforms]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[cold-email-strategy]]
- [[cold-email-copywriting]]
- [[sending-platforms]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[What we are missing]]
- [[ai-prompts-toolkit]]
- [[ai-sdr-setup]]
- [[cold-email-copywriting]]
- [[multi-channel-outreach]]
- [[n8n-toolkit]]
- [[rb2b-outbound-triggers]]
- [[sending-platforms]]
