---
id: state-contact-form
type: state
title: Contact modal
status: approved
version: 0.1.0
updated: 2026-11-27
owners: [owner]
subject: modal
persisted_in: in-memory (browser)
initial: Closed
terminal: [Submitted, Closed]
related:
  flows: [flow-contact-request, flow-visitor-journey]
  sequences: [seq-contact-form-submission]
  code:
    - themes/clean-blog/templates/base_homepage.html
    - themes/clean-blog/templates/components/base_modal.html
---

# Contact modal — states

## Purpose

Governs the visibility and submission lifecycle of the two contact modals. The
modal is purely client-side; submission is a native form POST, so the last state
is a page navigation owned by Formspree.

## Diagram

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: open
    Open --> Closed: close
    Open --> Submitting: submit
    Submitting --> Submitted: formspree_accepts
    Submitting --> Open: back_from_error
    Submitted --> [*]
```

## State dictionary

| State | Meaning | Invariants (always true here) | Visible to visitor as | Terminal |
| --- | --- | --- | --- | --- |
| Closed | The modal is not rendered into view | Body has no `has-modal`; no `.modal-container.open` | Hidden | yes |
| Open | The modal is visible and editable | Email and message fields are editable | Modal overlay | no |
| Submitting | The browser is submitting the native form | Browser is leaving the page | Navigation in progress | no |
| Submitted | Formspree accepted and forwarded the submission | The request has left this origin | Formspree response page | yes |

## Transition table

| From | Event | Guard (must be true) | To | Side effects |
| --- | --- | --- | --- | --- |
| Closed | open | A CTA calls `openModal(id)` | Open | Add `has-modal` to body; add `open` to the container |
| Open | close | Close icon or overlay clicked | Closed | Remove `has-modal`; remove `open` |
| Open | submit | Email + message valid | Submitting | Native POST to Formspree |
| Submitting | formspree_accepts | Formspree replies 2xx | Submitted | Email forwarded to the agency |
| Submitting | back_from_error | Formspree rejects / no response | Open | Visitor can retry or close |

## Illegal transitions

- `Closed -> Submitting` — a form that is not visible cannot be submitted.
- `Submitted -> *` — terminal; the origin no longer controls the page.
- `Open -> Open` without an event — there is no reason to re-open an open modal.

## Timeouts and automatic transitions

| From | Trigger | After | To |
| --- | --- | --- | --- |
| Submitting | no response | browser/network timeout | Open (back from error) |

## Open questions

- [ ] Should the site prevent double-submission (disable the button while
  submitting) now that submission is a native navigation? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft, derived from `openModal`/`closeModal`. |
