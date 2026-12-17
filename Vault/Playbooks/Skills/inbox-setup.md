---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/inbox-setup.md`

# inbox-setup

Google or Microsoft inboxes for cold email.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Cold email infrastructure is the foundation underneath every outbound motion.
Get it wrong and your copy, targeting, and offer don't matter — you're in spam.
This method covers DIY inbox provisioning across Google Workspace, Microsoft 365,
and Azure/Entra, plus DNS authentication, warmup, and infrastructure scaling.

### Phase 1: Domain Acquisition

Buy 3-5 secondary domains for cold outreach. Never use your primary business domain.

**Rules:**
- .com or .co preferred — avoid unusual TLDs that trigger spam filters
- Domain should be a variation that could be a real company (e.g., tryacme.com,
getacme.io, acmehq.com)
- Redirect the domain to your main site or a simple landing page
- Set up SSL certificate (Let's Encrypt, free)

**Cost:** ~$10-15/domain/year. Budget 3-5 domains = $30-75/year.

### Phase 2: Mailbox Provider Selection

| Provider | Cost/Mailbox | Mailboxes/Domain | Sends/Day/Mailbox | Best For |
|---|---|---|---|---|
| **Google Workspace** | $6-15/mo | 2-3 | 25-30 | Highest deliverability, preferred by Google recipients |
| **Microsoft 365** | $4-6/mo | 25 | 10 | High deliverability to Outlook, best mailbox-to-domain ratio |
| **Azure/Entra (via Hypertide)** | $50/order (100 inboxes) | 50 | 2 (after warmup) | Maximum scale, lowest cost per inbox |
| **SMTP (via ScaledMail)** | $3.50-4/mo | 4 | 10 | Budget option, works with any sequencer |

**Eric Nowoslawski Strategy:** 2 inboxes per domain, 30 sends/day/inbox, 3-week
warmup minimum. Keep 50% spare capacity warming at all times.

**Scaling math:** To send 1,000 emails/day:
- Google: 1,000 ÷ 25 = 40 inboxes, 20 domains, ~$240-600/mo
- Microsoft: 1,000 ÷ 10 = 100 inboxes, 4 domains, ~$400-600/mo
- Hypertide Entra: 1,000 ÷ 2 = 500 inboxes, 10 orders, ~$500/mo + setup

### Phase 3: DNS Authentication (Non-Negotiable)

For every sending domain, configure all three:

**SPF:** `v=spf1 include:_spf.google.com ~all` (Google) or
`v=spf1 include:spf.protection.outlook.com ~all` (Microsoft)

**DKIM:** Generate in admin console (Google: Apps > Gmail > Authenticate email.
Microsoft: Security > DKIM). Add the generated TXT record to DNS.

**DMARC:** Start with `v=DMARC1; p=none; rua=mailto:person@example.com`.
After monitoring for 2-4 weeks, tighten to `p=quarantine`, eventually `p=reject`.

**Verification:** Use MXToolbox or Google Admin Toolbox to verify all records
resolve correctly. A single misconfigured record = spam placement.

### Phase 4: Warmup (2-4 Weeks Minimum)

- Week 1: 5-10 emails/day to known-engaging addresses
- Week 2: 15-25 emails/day, mix warm and cold
- Week 3: 30-40 emails/day
- Week 4: 40-50 emails/day, full cold sending

Use a dedicated warmup tool (Instantly Warmup, Smartlead Warmup, or
Hypertide's built-in warmup). Monitor inbox placement weekly.

**Eric Nowoslawski note:** "We used to be able to launch low volume without
waiting 3 weeks. These days, inboxes may not be ready even after a full 3
weeks." Plan conservatively.

### Phase 5: Infrastructure Players

| Provider | What They Do | Best For |
|---|---|---|
| **ScaledMail** | Done-for-you inbox provisioning. Google, M365, SMTP. 230K+ inboxes managed. | Teams that want hands-off setup |
| **Hypertide** | Automated Azure/Entra inboxes in 4-6 hours. Tenant isolation. $50/mo per 100 inboxes. | High-volume agencies, max scale |
| **Mailforge** | Full DNS monitoring, custom warmup, inbox health reports | Teams that want control + visibility |
| **Maildoso** | Pre-configured inboxes + domains + DNS. Master inboxes. | Budget-conscious teams |

**DIY vs Done-For-You:** DIY costs less per mailbox but requires 4-8 hours of
setup plus ongoing maintenance. Done-for-you (ScaledMail, Hypertide) costs
more per mailbox but ships in hours to days. The breakeven: if your time is
worth >$100/hr, done-for-you wins at any scale.

**Where it fails**

- Sending from primary domain.
- Too many inboxes per domain.
- Skipping warmup.
- Sending unverified emails.
- No spare capacity.
- DNS misconfiguration.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[email-deliverability]]
- [[domain-infrastructure]]
- [[sending-platforms]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[email-deliverability]]
- [[domain-infrastructure]]
- [[sending-platforms]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[sequencing-toolkit]]
