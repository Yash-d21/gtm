---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/contact-verification.md`

# contact-verification

Block bad emails before a sequence.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Verification is the gate between finding emails and sending to them. Skipping it
is the single most expensive mistake in outbound — a 5% bounce rate triggers
automated spam filtering at every major inbox provider. Recovery takes months.

The rule: every email address entering a sequence must pass verification first.
No exceptions. Verify when you find, re-verify every 90 days, and always verify
before a new campaign launches.

### Phase 1: Intake

Ask the user:
1. How many emails need verification? (single vs batch)
2. When were these emails last verified? (if never, flag as high-risk)
3. What's the sending volume and cadence? (higher volume = stricter verification)
4. Are these going to cold outreach or warm nurture? (cold = stricter)

### Phase 2: Run Verification

Submit each email to the verification service. Services return a status:

| Status | Meaning | Action for Cold Outbound | Action for Warm/Nurture |
|---|---|---|---|
| **valid** | Mailbox exists and accepts mail | Safe to send | Safe to send |
| **invalid** | Mailbox doesn't exist or is deactivated | Do not send — remove from list | Do not send |
| **risky / catch-all** | Domain accepts all mail, can't confirm individual mailbox | Skip at volume. Send selectively (max 5% of volume) with extra monitoring | Send, monitor bounces closely |
| **unknown** | Could not determine status | Skip. Re-verify in 7 days or discard | Send if high-value, monitor |
| **disposable** | Temporary/throwaway address | Never send | Never send |

### Phase 3: Segment and Route

1. **Valid** → Route to the sendable list. Mark with verification date.
2. **Invalid** → Remove from all sequences. Log the bounce reason if available.
3. **Risky/Catch-All** → Separate list. For cold outbound at volume: skip entirely.
For high-value enterprise accounts: send at reduced volume (<5% of total),
monitor bounce rates daily.
4. **Unknown** → Hold for re-verification. If critical contact, attempt after 7 days.
Otherwise, discard.

### Phase 4: Record Keeping

Every verified contact should have:
- `verification_status`: valid | invalid | risky | unknown
- `verification_date`: ISO date of last verification
- `verification_source`: which service was used

CRM systems should filter sequences to only include `verification_status = valid`
AND `verification_date` within last 90 days.

**Where it fails**

- Skipping verification entirely.
- Treating catch-all as safe.
- One-time verification.
- Sending to invalid emails one more time.
- Not updating CRM with verification status.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[Sending Gate]]
- [[email-finding]]
- [[lead-enrichment]]
- [[email-deliverability]]
- [[list-building]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[Sending Gate]]
- [[email-finding]]
- [[lead-enrichment]]
- [[email-deliverability]]
- [[list-building]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[email-finding]]
- [[lead-enrichment]]
- [[leadmagic-waterfall]]
- [[waterfall-enrichment]]
