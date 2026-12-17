---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/instantly-sequences.md`

# instantly-sequences

Warmup pool, campaign settings, Clay handoff.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Instantly competes with Smartlead in the high-volume cold email space. Key features:
unlimited email accounts, built-in warmup pool, campaign optimization, and a unified
inbox. This method covers setup from infrastructure through optimization.

### Phase 1: Account Infrastructure

- Buy secondary domains (never use primary domain)
- Set up 2-3 Google Workspace or M365 mailboxes per domain
- Configure DNS: SPF, DKIM, DMARC, custom tracking domain
- Connect all mailboxes to Instantly
- Begin warmup: Instantly auto-sends from your mailboxes to its warmup pool
and auto-replies to build reputation. Run 2-3 weeks before launching.

### Phase 2: Campaign Setup

- **Import leads:** CSV upload with mapped fields, verify emails before sending
- **Sequence builder:** Unlimited email steps, delays between 1-7 days
- **A/B testing:** Up to 26 variants per campaign, auto-rotate, declare winner
- **Sending schedule:** Mon-Fri with timezone optimization, max 50 emails/day/account
- **Account rotation:** Auto-rotate across connected accounts, no account sends >50/day

### Phase 3: Campaign Rules

- Auto-pause on X consecutive bounces
- Auto-remove from sequence on unsubscribe request
- Auto-label replies by sentiment (AI categorization)
- Duplicate detection: don't send to the same email across campaigns
- Blocklist management: automatically suppress unsubscribes across all campaigns

### Phase 4: Unified Inbox

- All replies across all accounts in one view
- Reply from any connected account in one interface
- Auto-label: interested, not interested, OOO, wrong person
- Lead status sync: update CRM based on reply categorization

### Phase 5: Optimization

- Campaign analytics: open rate, reply rate, bounce rate, spam rate
- Account analytics: per-account health score, warmup status, reputation
- A/B winner: auto-declare after statistical significance, apply winner
- Sequence optimization: prune low-performing steps, extend high-performing ones

**Where it fails**

- Skipping research.
- Generic output.
- Missing framework citations.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Instantly]]
- [[Sending Gate]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Instantly]]
- [[Sending Gate]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[sequencing-toolkit]]
