---
tags:
  - gtm-engineering
  - skill
status: seed
company: LeadMagic
date: 2026-12-14
---

`Vault/Playbooks/Skills/leadmagic-bulk-enrichment.md`

# leadmagic-bulk-enrichment

CSV intake, batch size, validation, export.

**Library:** [[LeadMagic gtm-skills]]

## How it does it

Bulk enrichment breaks when teams upload messy CSVs, ignore status fields, and push every result into outbound. The right workflow separates input preparation, enrichment, validation status handling, CRM export, and suppression decisions.

This method uses LeadMagic as a blackbox enrichment tool: it describes what to do with the tool's outputs, not how the tool works internally.

### Phase 1: Prepare Input File

| Check | Rule |
|---|---|
| Deduplication | Deduplicate by email, LinkedIn URL, then domain + name |
| Required fields | Need enough identity/company data for lookup |
| Suppression | Remove customers, competitors, opted-out contacts |
| Segmentation | Add ICP tier or campaign label before enrichment |
| Source | Include list source for attribution |

### Phase 2: Configure Batch Size

| List Size | Batch Size | Notes |
|---|---|---|
| <1,000 | 100-250 | Simple upload/export |
| 1,000-10,000 | 250-500 | Use status tracking |
| 10,000+ | 500-1,000 | Use callbacks, retries, and batch ledger |

The operating principle: a failed batch should be easy to rerun without duplicating downstream actions.

### Phase 3: Process Results by Status

| Status | Action |
|---|---|
| Valid / verified | Eligible for CRM update and sequencing |
| Risky / catch-all | Segment separately; use lower-volume sending and monitoring |
| Invalid | Do not send; update CRM status if relevant |
| Unknown / no result | Keep for alternate research or manual review |
| Error | Retry or inspect before classifying |

### Phase 4: Export to CRM or Sequencer

Upsert by CRM ID if present; otherwise match by email, LinkedIn URL, or domain + name. Write source/timestamp fields. Do not overwrite owner, lifecycle stage, or deal data. Export only eligible statuses into sequencers.

### Phase 5: Monitor Batch Quality

Track coverage rate, valid rate, risky rate, invalid rate, error rate, cost per usable record, and downstream bounce rate.

**Where it fails**

- Uploading a dirty CSV.
- Treating unknown as invalid.
- Exporting every found record.
- No source fields.
- Blind overwrite.
- No batch ledger.

## Links

- [[Home]]
- [[Skill Catalog]]
- [[LeadMagic gtm-skills]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[LeadMagic]]
- [[leadmagic-cli]]
- [[leadmagic-integrations]]
- [[api-enrichment]]
- [[waterfall-enrichment]]

## Connected Nodes

### Out

- [[LeadMagic gtm-skills]]
- [[Home]]
- [[Skill Catalog]]
- [[GTM Engineering Pipeline]]
- [[Enrichment Waterfall]]
- [[LeadMagic]]
- [[leadmagic-cli]]
- [[leadmagic-integrations]]
- [[api-enrichment]]
- [[waterfall-enrichment]]

### In

- [[Method Index]]
- [[Skill Catalog]]
- [[leadmagic-toolkit]]
