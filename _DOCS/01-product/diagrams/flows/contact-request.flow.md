---
id: flow-contact-request
type: flow
title: Contact request
status: approved
version: 0.1.0
updated: 2026-11-27
owners: [owner]
scope: contact modal
actors: [prospective-client, formspree]
entry: The visitor clicks a Contact CTA, or "Tell Us About Your Project"
success: Formspree accepts the submission and forwards it to the agency inbox
related:
  screens: [screen-home]
  states: [state-contact-form]
  sequences: [seq-contact-form-submission]
  code:
    - themes/clean-blog/templates/components/modal_contact.html
    - themes/clean-blog/templates/components/modal_whats_your_project.html
    - themes/clean-blog/templates/components/cta_button.html
    - themes/clean-blog/templates/base_homepage.html
---

# Contact request

## Purpose

The only conversion path on the site. Two modals share the same mechanics
(`modal-contact` from the nav/footer, `modal-project` from the home CTA); this
flow covers both.

## Actors and systems

| Actor / system | Role in this flow |
| --- | --- |
| Prospective client | Opens the modal, enters email + message, submits |
| Browser | Opens/closes the modal, submits the native form |
| Formspree | Validates, spam-checks, forwards the email |

## Diagram

```mermaid
flowchart TD
    IN(["Entry - contact CTA clicked"]) --> F1["Open modal"]
    F1 --> F2["Enter email + message"]
    F2 --> D1{"Fields valid?"}
    D1 -- no --> F3["Browser blocks submit"]
    F3 --> F2
    D1 -- yes --> F4["POST to Formspree"]
    F4 --> D2{"Formspree accepts?"}
    D2 -- yes --> OUT(["Exit - forwarded to inbox"])
    D2 -- no --> ERR(["Exit - error shown"])
    F1 -. close .-> CANCEL(["Exit - cancelled"])
```

## Node dictionary

| ID | Kind | Label | What happens | Surface (route / template) |
| --- | --- | --- | --- | --- |
| IN | entry | Contact CTA clicked | `openModal(id)` adds the `open` class | nav / footer / home CTA |
| F1 | step | Open modal | `.modal-container.open`, body `has-modal` | `base_modal.html` |
| F2 | step | Enter email + message | `_replyto` and `message` fields | `modal_contact.html` / `modal_whats_your_project.html` |
| D1 | decision | Fields valid? | `required` and `type=email` checks | browser |
| F3 | step | Browser blocks submit | Native constraint validation | browser |
| F4 | step | POST to Formspree | Native form POST to `formspree.io/mnqgorpj` | form `action` |
| D2 | decision | Formspree accepts? | Remote validation / spam check | Formspree |
| OUT | exit | Forwarded to inbox | Formspree emails the agency | Formspree |
| ERR | exit | Error shown | Formspree or browser error page | Formspree / browser |
| CANCEL | exit | Cancelled | `closeModal()` removes `open` | `base_homepage.html` |

Kinds: `entry`, `step`, `decision`, `exit`, `subflow`.

## Decision rules

| Decision | Branch | Condition (explicit) |
| --- | --- | --- |
| D1 | no | Email is empty/malformed, or message is empty |
| D1 | yes | Both fields are present and the email has a valid shape |
| D2 | yes | Formspree responds `2xx` |
| D2 | no | Formspree responds with an error or is unreachable |

## Failure paths and edge cases

- **Modal opened from the footer CTA** — same `modal-project` form; behaviour is
  identical.
- **Which CTA opens which modal** — nav/footer "Contact" opens
  `modal-contact` (includes company legal info); the home "Tell Us About Your
  Project" CTA opens `modal-project`.
- **Native submission navigates away** — there is no in-page success state; the
  browser follows Formspree's response.

## Open questions

- [ ] Should submissions be confirmed in-page instead of navigating to
  Formspree? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft, derived from current modals. |
