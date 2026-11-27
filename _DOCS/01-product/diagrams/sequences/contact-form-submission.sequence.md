---
id: seq-contact-form-submission
type: sequence
title: Contact form submission
status: approved
version: 0.1.0
updated: 2026-11-27
owners: [owner]
trigger: Visitor submits the contact modal form
participants: [visitor, browser, formspree, inbox]
sync: sync
idempotent: no
related:
  flows: [flow-contact-request]
  states: [state-contact-form]
  code:
    - themes/clean-blog/templates/components/modal_contact.html
    - themes/clean-blog/templates/components/modal_whats_your_project.html
---

# Contact form submission — sequence

## Purpose

Pins the only network exchange the site performs: a native form POST to
Formspree. There is no JavaScript fetch and no API of our own.

## Diagram

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant B as Browser
    participant F as Formspree
    participant I as Agency Inbox

    V->>B: submits modal form
    B->>B: validate required email + message
    alt valid
        B->>F: POST formspree.io/mnqgorpj
        F->>F: validate + spam-check
        F->>I: forward email
        F-->>B: 200 OK (thank-you page)
        B-->>V: Formspree response
    else invalid
        B-->>V: constraint error, stays on page
    end
```

## Participants

| Alias | Name | Kind | Responsibility |
| --- | --- | --- | --- |
| V | Visitor | actor | Provides email and message |
| B | Browser | client | Validates locally, submits the form, follows the response |
| F | Formspree | third-party service | Validates, spam-checks, forwards |
| I | Agency Inbox | receiver | Receives the forwarded submission |

## Step contract

| # | From → To | Message | Payload / shape | Notes |
| --- | --- | --- | --- | --- |
| 1 | V → B | submits form | — | Button click inside the modal |
| 2 | B → B | validate | `_replyto`, `message` | HTML `required`, `type=email` |
| 3 | B → F | POST /mnqgorpj | `application/x-www-form-urlencoded` | Fields: `_replyto`, `message` |
| 4 | F → F | validate + spam-check | — | Formspree-owned rules |
| 5 | F → I | forward email | — | Configured in the Formspree account |
| 6 | F → B | 200 OK | Formspree thank-you page | No custom in-page confirmation |
| 7 | B → V | response | — | Visitor sees Formspree's page |

## Failure modes

| Step | Failure | Response | Retry / recovery |
| --- | --- | --- | --- |
| 2 | Missing/invalid field | Browser blocks submit | Visitor corrects the field |
| 3 | Network timeout | Browser error | Visitor retries |
| 4 | Spam / rejected payload | Formspree error | Visitor retries with real content |

## Non-functional notes

- **Timeouts** — browser/network default; no custom timeout.
- **Retries** — none automatic. The operation is not idempotent, so a retry can
  produce a duplicate email.
- **Auth** — none. The Formspree endpoint is public by design.
- **Privacy** — Email and message are personal data sent to Formspree (a
  processor). See [`../../../06-compliance/data-inventory.md`](../../../06-compliance/data-inventory.md).

## Open questions

- [ ] Who owns the Formspree account for form id `mnqgorpj`, and what is the
  notification email and spam policy? (blocker for contact reliability)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft, derived from the form markup. |
