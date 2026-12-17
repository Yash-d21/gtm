---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/domain-infrastructure.md`

# domain-infrastructure

Sending domains and mailboxes.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Cold email deliverability depends entirely on infrastructure decisions made
before the first email is sent. The domain names, mailbox providers, DNS
configuration, and rotation strategy form the foundation on which all
outbound rests. A poor infrastructure setup will produce poor deliverability
regardless of copy quality or targeting precision.

This method produces a complete domain infrastructure plan: which secondary
domains to register, how to provision mailboxes across providers (Google
Workspace, Microsoft 365, Zoho), DNS authentication configuration for each
domain, inbox rotation schedules, and a monitoring framework to detect
degradation before it impacts campaigns.

The non-obvious rule: never send cold email from your primary business domain.
Your primary domain carries your transactional email (password resets,
invoices, customer notifications, support tickets) and your corporate email
(sales, support, executives). A reputation hit on the primary domain from
cold email complaints or bounces takes down ALL of those functions
simultaneously. Cold email must operate on entirely separate, isolated
infrastructure.

### Phase 1: Intake

Gather the following from the user. Ask all questions at once:

1. **Primary business domain:** What is the domain used for corporate email,
website, and transactional email? This will be left untouched — we only
configure secondary domains.

2. **Target sending volume:** How many total emails per day do you need to
send? This determines how many mailboxes and domains are needed.

3. **Budget:** What's the monthly budget for domains and mailboxes? This
determines provider choice and scale.

4. **Current setup:** Any existing secondary domains or mailboxes already
in use? If yes, how old are they, what's their sending history?

5. **Preferred providers:** Any existing relationship with Google Workspace,
M365, or Zoho? Do you prefer one over the others?

6. **Domain registrar:** Which registrar do you use? Do you use Cloudflare
for DNS? These affect how DNS records are managed.

### Phase 2: Research

Before provisioning, research the domain landscape:

1. **Primary domain reputation check:** Verify the primary domain has a clean
reputation. Even though we won't send cold from it, a damaged primary
domain reputation can affect secondary domains if they're too closely
connected (same WHOIS, same IP, same brand name in domain). Check:
- Google Postmaster Tools for the primary domain
- MXToolbox blacklist check for the primary domain
- Any existing SPF/DKIM/DMARC configuration

2. **Domain naming strategy:** Research available domain names. The domain
name DOES matter for deliverability. Avoid:
- Exact match of primary brand name (too obvious, links to primary domain)
- Hyphenated domains (associated with spam)
- Very long domains (over 20 characters)
- ccTLDs for non-geographic targeting (.co, .io are fine; .tk, .ml are not)

### Phase 3: Execution

#### Step 1: Calculate Capacity Requirements

Determine how many domains and mailboxes are needed:

Base formula: `mailboxes_needed = ceil(daily_target_volume / 40)`

Explanation: 40 emails/day per mailbox is the recommended safe volume for
sustained sending. You can push to 50 but it leaves no headroom. Using 40
allows for reply handling and minor volume spikes without crossing the limit.

Domain allocation:
- 3-5 sending domains recommended for redundancy
- 2-3 mailboxes per domain maximum
- No domain should carry more than 3 mailboxes — if one mailbox triggers a
spam complaint, the domain reputation affects all mailboxes on that domain.
Limiting to 2-3 per domain contains the blast radius.

Examples:
- 80 emails/day: 2 mailboxes, 1-2 domains

### Phase 4: Delivery

Deliver a complete infrastructure plan:

1. **Domain Inventory:** All registered domains with registration dates,
registrars, DNS providers, and renewal dates.

2. **Mailbox Inventory:** Every mailbox with email address, provider, plan,
sending limit, and integration status.

3. **DNS Configuration Map:** Per-domain DNS records (SPF, DKIM, DMARC, MX,
tracking CNAME) in copy-paste format for the DNS console.

4. **Rotation Schedule:** Daily sending allocation per mailbox with time
zone assignments.

5. **Scaling Plan:** How to add more capacity when needed (additional
mailboxes within existing domains vs new domains).

6. **Cost Projection:** Monthly and annual cost breakdown by provider.

**Where it fails**

- Sending from the primary domain.
- Too few domains.
- Too many mailboxes per domain.
- Spammy mailbox names.
- No WHOIS privacy.
- Sending from brand-new domains.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[email-deliverability]]
- [[sending-platforms]]
- [[cold-email-strategy]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Sending Gate]]
- [[email-deliverability]]
- [[sending-platforms]]
- [[cold-email-strategy]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[cold-email-strategy]]
- [[deliverability-monitoring]]
- [[email-deliverability]]
- [[inbox-setup]]
- [[sending-platforms]]
- [[sequencing-toolkit]]
