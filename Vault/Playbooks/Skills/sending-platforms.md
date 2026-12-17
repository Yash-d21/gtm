---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/sending-platforms.md`

# sending-platforms

Pick and configure the sequencer.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Choosing a cold email sending platform is not a feature-comparison exercise.
It is a business decision that determines your deliverability ceiling, your
workflow efficiency, and your ability to scale. The wrong platform choice
costs you thousands of emails that never reach the inbox — and you won't know
it until open rates collapse.

This method compares the four major cold email sending platforms — Smartlead,
Instantly, Salesforge, and Apollo — across the dimensions that matter: pricing,
warmup quality, API access, CRM integration, sequence capabilities, analytics,
and deliverability infrastructure. It also covers setup guidance for each
platform and a decision matrix for different use cases (solo founder, SDR team,
enterprise outbound).

The non-obvious rule: the platform with the most features is not the best
platform. The best platform is the one with the most reliable inbox placement
for YOUR specific sending profile (volume, industry, email provider mix). A
platform with excellent Gmail deliverability but poor Outlook deliverability
is the wrong choice if 60% of your targets use Outlook.

### Phase 1: Intake

Gather the following from the user. Ask all questions at once:

1. **Daily sending volume:** How many emails per day total? Per mailbox?
2. **Number of mailboxes:** How many sending mailboxes are currently set up
or planned?
3. **Monthly budget per seat:** What's the acceptable cost per user/SDR?
4. **CRM:** Which CRM do you use (Salesforce, HubSpot, Attio, Pipedrive, none)?
5. **SDR team structure:** How many SDRs? Will they use the sending platform
directly or will sequences be managed centrally?
6. **Technical capability:** Is there someone who can handle API integrations
and DNS configuration, or do you need an all-in-one, low-config solution?
7. **AI needs:** Do you need AI-powered copywriting, personalization, or reply
handling? Or will a human write everything?
8. **Data needs:** Do you need a built-in prospect database (like Apollo) or
do you bring your own lists?

### Phase 2: Research

Before making a recommendation, verify current state:

1. **Check current pricing:** Platform pricing changes frequently. Verify
current pricing on each platform's website before making a recommendation.
Smartlead, Instantly, and Salesforge typically offer monthly and annual
plans. Apollo has a free tier with limits.

2. **Check integration status:** Verify that the user's CRM is still supported
by the candidate platforms. CRM integrations change as platforms add or
deprecate connectors.

3. **Check deliverability benchmarks:** Review recent (within 3 months)
independent deliverability tests comparing the platforms. ColdIQ and
other testing labs publish periodic head-to-head comparisons.

4. **Audit current platform (if migrating):** If the user is on a platform
and wants to switch, audit what's broken:
- Deliverability issues? (may not be the platform's fault)

### Phase 3: Execution

#### Step 1: Platform Comparison

Use `references/platform-comparison.md` for the full platform comparison matrix. In the main output, summarize only the top 2-3 candidate platforms and the decision logic.

#### Step 2: Decision Matrix

Apply the decision matrix based on user's specific needs:

| Scenario | Recommended Platform | Rationale |
|----------|---------------------|-----------|
| Solo founder, <100 emails/day, budget-conscious | Apollo (free tier) | Free, includes prospecting database |
| Solo founder, 100-300 emails/day, deliverability priority | Instantly | Best warmup, good deliverability for small setups |
| 2-5 SDR team, reply automation priority | Smartlead | Best reply categorization and automation |
| 2-5 SDR team, AI personalization priority | Salesforge | Unique AI copywriting and personalization features |
| Agency managing multiple clients | Instantly | Best workspace management and client separation |
| Enterprise, 10+ mailboxes, API-driven | Smartlead | Best API, webhooks, customization |
| International multi-language outreach | Salesforge | 30+ language AI copywriting |
| All-in-one (DB + outreach), fewer tools | Apollo | Built-in B2B database |

### Phase 4: Delivery

Deliver a platform recommendation with setup plan:

1. **Recommendation:** Which platform, which plan, why.
2. **Comparison summary:** Key differentiators for the user's specific needs.
3. **Setup checklist:** Platform-specific step-by-step setup guide.
4. **Integration plan:** CRM connection, API/webhook configuration, data flow.
5. **Migration plan (if applicable):** Step-by-step migration from current
platform.
6. **Cost projection:** Monthly and annual cost at the user's scale.
7. **Risk factors:** What could go wrong with this platform choice and how
to mitigate.

**Where it fails**

- Choosing based on features, not deliverability.
- Underestimating switching costs.
- Choosing Apollo for the database, not the sending.
- Ignoring CRM integration depth.
- Scaling linearly with per-sender pricing.
- Not testing deliverability before migrating.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[Instantly]]
- [[Smartlead]]
- [[cold-email-strategy]]
- [[email-deliverability]]
- [[domain-infrastructure]]
- [[reply-handling]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[Instantly]]
- [[Smartlead]]
- [[cold-email-strategy]]
- [[email-deliverability]]
- [[domain-infrastructure]]
- [[reply-handling]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[cold-email-strategy]]
- [[deliverability-monitoring]]
- [[domain-infrastructure]]
- [[email-deliverability]]
- [[inbox-setup]]
- [[rb2b-outbound-triggers]]
- [[reply-handling]]
