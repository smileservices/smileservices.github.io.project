# 06-compliance

Legal, privacy, and compliance artefacts for SmileServices.dev (operator: **SC
Smile Services SRL**, Romania, VAT RO26286942). Keep the data inventory
authoritative: it is what turns "we handle data responsibly" into a checkable
claim.

## Files

| File | Covers |
|---|---|
| [`gdpr.md`](gdpr.md) | Lawful basis, data inventory summary, subject rights |
| [`data-inventory.md`](data-inventory.md) | Every store/flow with personal data, purpose, retention |
| [`processor-dpas.md`](processor-dpas.md) | Third-party processors and DPA status |

Add `retention-schedule.md`, `ropa.md`, `dpia.md`, `breach-runbook.md`,
`erasure-runbook.md`, `toms.md` here when the posture requires them.

## Rules

- A new personal-data flow requires an inventory entry in the same change
  (guard G8/G10).
- Erasure workflows are audited; the audit record itself is retained.
- Test and fixture data is synthetic (guard G9).
- Company/legal details in the site footer/contact modal are verified with the
  owner (guard G10).

## Scope note

This is a static marketing site. It has **no database and no server-side
storage**. Personal data exists only when a visitor submits a contact form, and
that data is processed by Formspree and delivered by email; it is not retained
in this repository.

## Open questions

- [ ] Is there a published privacy policy / cookie notice linked from the site?
  (not currently linked) (blocker for GDPR transparency)
- [ ] What is the retention period for contact emails in the agency inbox and in
  Formspree? (blocker for the retention schedule)
