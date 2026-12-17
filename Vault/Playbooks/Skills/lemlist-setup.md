---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/lemlist-setup.md`

# lemlist-setup

Lemlist differentiates on personalization — custom images, videos, and landing

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Lemlist differentiates on personalization — custom images, videos, and landing
page personalization that other platforms don't offer natively. Combined with
lemwarm (automated warmup) and multi-channel capabilities, it's ideal for teams
that want higher per-email engagement at lower volume.

### Phase 1: Lemwarm Setup

Before sending any campaign:
- Add all sending mailboxes to lemwarm
- Start with 2-5 warmup emails/day, auto-escalate over 3-4 weeks
- Monitor reputation score: target >95 before launching real campaigns
- Lemwarm sends auto-replies from warmup pool to build positive reputation

### Phase 2: Campaign Architecture

- **Sequence:** 3-7 steps, email + LinkedIn + custom tasks
- **Personalization:** Custom images (prospect name/logo on image), custom videos
(screencast with prospect website), custom landing pages (dynamic text/image)
- **Conditions:** If opened → different next step. If clicked → different follow-up.
If no engagement → different angle.
- **Sending:** Max 100 emails/day/domain across all campaigns

### Phase 3: Creative Personalization

- **Custom images:** Prospect name on a whiteboard, their logo in your UI, "Hi {first_name}" graphic
- **Custom videos:** Loom-style screencast showing their website + your product integration
- **Custom landing pages:** Dynamic hero image with their company logo, dynamic headline
with their name, dynamic case study from their industry

### Phase 4: Multi-Channel

Layer LinkedIn into sequences:
- Email Touch 1 → LinkedIn profile view 2 days later
- Email Touch 2 → LinkedIn connection request 2 days later
- Email Touch 3 → LinkedIn DM 2 days later
- All tracked in Lemlist timeline

### Phase 5: Analytics

- Campaign health: reply rate, interest rate, meeting rate
- Creative performance: which images/videos drive highest engagement
- A/B test: personalization vs plain text, creative vs standard
- Warmup health: per-mailbox reputation score, spam placement rate

**Where it fails**

- Skipping research.
- Generic output.
- Missing framework citations.

## Links

- [[Home]]
- [[Method Index]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Method Index]]
- [[GTM Engineering Pipeline]]

### In

- [[Guillaume Moubeche]]
- [[Method Index]]
- [[Multichannel Sequence]]
- [[sequencing-toolkit]]
