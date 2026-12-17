---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/email-deliverability.md`

# email-deliverability

SPF, DKIM, DMARC, placement, complaint control.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Deliverability is the foundation on which all outbound email rests. Without it,
the best copy, the most sophisticated sequence, and the highest-quality list
produce zero pipeline — because the email never reaches the inbox. The inbox
placement rate is the single most important metric in cold email, and it is
entirely a function of technical configuration plus ongoing reputation
management.

This method produces a deliverability setup and monitoring plan: DNS
authentication configuration (SPF, DKIM, DMARC), a 4-week warmup schedule
with per-week volume targets, reputation monitoring protocols, bounce and
complaint handling procedures, and a deliverability health dashboard
definition. It covers the full lifecycle from initial setup through ongoing
maintenance.

The non-obvious rule: most deliverability problems are not technical. They are
behavioral. Sending too many emails too fast, sending to unverified addresses,
sending from a primary domain, or ignoring bounce spikes will defeat even
perfect DNS configuration. Deliverability is 30% setup and 70% discipline.

CRITICAL: Never describe validation internals. Email validation is a blackbox
subject — this method covers the strategy of validation (when to validate,
how to handle results) but NEVER describes how validation algorithms work.

### Phase 1: Intake

Gather the following from the user. Ask all questions at once:

1. **Sending domains:** List all domains being used for cold email. Confirm
these are SECONDARY domains — never the primary business domain.

2. **Mailbox details:** For each domain, how many mailboxes? Which provider
(Google Workspace, M365, Zoho, other)? Are they already sending or new?

3. **Current volume:** How many emails per day per mailbox currently? If
already sending, what's the current bounce rate, spam complaint rate,
open rate, reply rate?

4. **DNS access:** Who controls DNS? Do they have access to add SPF, DKIM,
DMARC records? Which DNS provider?

5. **Current authentication status:** Are SPF, DKIM, DMARC already configured?
If yes, what are the current records? If not, this is step one.

6. **Sending platform:** Which platform (Smartlead, Instantly, Salesforge,
Apollo, other)? Different platforms have different warmup capabilities

### Phase 2: Research

Before configuring, audit the current state:

1. **DNS audit:** Check current SPF, DKIM, DMARC records for all sending
domains. Use `dig TXT [domain]` for SPF, `dig TXT [selector]._domainkey.[domain]`
for DKIM, `dig TXT _dmarc.[domain]` for DMARC. Document what exists
and what's missing.

2. **Blacklist check:** Run all sending IPs and domains through MXToolbox,
Spamhaus, Barracuda, and SURBL blacklists. If any domain or IP is listed,
that's the first priority to address before sending resumes.

3. **Reputation check:** If domains have been sending, check Google
Postmaster Tools for domain reputation, spam rate, and feedback loop.
Check Microsoft SNDS for IP reputation. Check Sender Score (Validity)
for overall score. Document the baseline.

4. **Bounce analysis:** If currently sending, pull bounce data for the last
30 days. Categorize bounces: hard bounce (invalid address), soft bounce

### Phase 3: Execution

#### Step 1: Configure SPF

SPF (Sender Policy Framework) tells receiving servers which IP addresses and
hostnames are authorized to send mail on behalf of your domain.

Create/update the TXT record at the domain root:

For dedicated sending IPs (recommended for high volume):

For sending platforms with shared IPs (most SMB outbound):

Common platform SPF includes:
- Google Workspace: `include:_spf.google.com`
- M365: `include:spf.protection.outlook.com`
- Smartlead: `include:_spf.smartlead.ai`
- Instantly: `include:_spf.instantly.ai`
- Salesforge: `include:spf.salesforge.ai`

Rules:
- Use `-all` (hard fail) for cold sending domains, not `~all` (soft fail).

### Phase 4: Delivery

Deliver a complete deliverability setup and monitoring plan:

1. **DNS Configuration Spec:** Exact SPF, DKIM, DMARC records to add,
formatted for copy-paste into the DNS console.

2. **Warmup Calendar:** Week-by-week volume targets, recipient composition,
monitoring checkpoints. Formatted as a calendar with daily targets.

3. **Monitoring Dashboard Spec:** What to track, where, how often, and
what thresholds trigger action.

4. **Incident Response Plan:** For bounce spikes, complaint spikes,
blacklisting, and domain reputation drops. What to do in the first
hour, first day, first week.

5. **Quarterly Audit Checklist:** Deliverability degrades over time.
A quarterly audit prevents silent decay.

**Where it fails**

- Sending cold email from the primary business domain.
- Skipping warmup.
- Soft DMARC (`p=none`) forever.
- Ignoring bounce rate creep.
- No email verification before sending.
- Warmup-only via platform networks.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[domain-infrastructure]]
- [[sending-platforms]]
- [[cold-email-strategy]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[domain-infrastructure]]
- [[sending-platforms]]
- [[cold-email-strategy]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[cold-email-strategy]]
- [[contact-verification]]
- [[domain-infrastructure]]
- [[inbox-setup]]
- [[sending-platforms]]
- [[sequencing-toolkit]]
