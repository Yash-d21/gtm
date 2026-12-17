---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/hubspot-sequences.md`

# hubspot-sequences

HubSpot Sequences power the SDR and AE outbound motion inside Sales Hub.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

HubSpot Sequences power the SDR and AE outbound motion inside Sales Hub.
Done right, they automate touches while maintaining personalization. Done wrong,
they're spam cannons that burn your domain reputation.

### Phase 1: Sequence Architecture

Design sequences by persona and trigger:
- **Inbound follow-up:** Auto-enroll on form fill, 3-touch, 7-day window
- **Outbound cold:** Manual enroll after list build, 6-touch, 21-day window
- **Re-engagement:** Enroll on CRM status change, 3-touch, 14-day window
- **Event follow-up:** Enroll on event attendance, 2-touch, 5-day window

### Phase 2: Step Configuration

Per step: channel, timing, template, task creation rules.
- Email steps: plain text, from first name, no tracking pixel if cold
- Call steps: auto-create task with call notes template
- LinkedIn steps: manual task (HubSpot can't automate LinkedIn)
- Delay steps: minimum 2 business days between touches

### Phase 3: Enrollment Rules

- Suppression: don't enroll if already in another sequence
- Unenrollment: auto-unenroll on reply, meeting booked, or bounce
- Queue limits: max 50 contacts per sender per sequence
- Business hours: only send Mon-Thu 6am-8pm prospect timezone

### Phase 4: A/B Testing

Test one variable at a time with 2-week minimum run time:
- Subject lines (2-3 variants)
- Opening lines (different hooks)
- CTA phrasing (soft vs direct)
- Send time (morning vs afternoon)

### Phase 5: Analytics

Track: enrollment rate, completion rate, reply rate, meeting rate.
Kill sequences with <1% reply rate after 50+ enrollments.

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

- [[Method Index]]
