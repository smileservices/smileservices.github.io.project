---
id: flow-visitor-journey
type: flow
title: Visitor journey to contact
status: approved
version: 0.1.1
updated: 2026-11-27
owners: [owner]
scope: site
actors: [prospective-client, crawler]
entry: A visitor opens any page on smileservices.dev
success: The visitor submits a contact form (or leaves having read the proof)
related:
  screens: [screen-home, screen-showcases-trustnet, screen-blog]
  states: [state-contact-form]
  sequences: [seq-contact-form-submission]
  code:
    - themes/clean-blog/templates/homepage.html
    - themes/clean-blog/templates/components/navigation.html
    - themes/clean-blog/templates/components/footer.html
---

# Visitor journey to contact

## Purpose

The site exists to move a prospective client from "who is this agency?" to
"let's talk". This flow describes the intended path and the alternate proof
paths (showcase, blog) that support the decision.

## Actors and systems

| Actor / system | Role in this flow |
| --- | --- |
| Prospective client | Browses pages, evaluates proof, submits a form |
| GitHub Pages | Serves the pre-built HTML for every route |
| Formspree | Receives the contact submission |

## Diagram

```mermaid
flowchart TD
    IN(["Entry - visitor opens any page"]) --> F1["Read hero + services"]
    F1 --> D1{"Needs proof?"}
    D1 -- yes --> F2["Open Showcases / TrustNet"]
    D1 -- no --> F3["Read work process"]
    F2 --> D2{"Convinced?"}
    D2 -- yes --> F4["Open contact modal"]
    D2 -- no --> F3
    F3 --> D3{"Convinced?"}
    D3 -- yes --> F4
    D3 -- no --> F5["Read blog"]
    F5 --> F4
    F4 --> F6["Fill email + message"]
    F6 --> OUT(["Exit - submission sent via Formspree"])
    F6 -. invalid or cancelled .-> ERR(["Exit - no submission"])
```

## Node dictionary

| ID | Kind | Label | What happens | Surface (route / template) |
| --- | --- | --- | --- | --- |
| IN | entry | Visitor opens any page | Landing on `/`, `/trustnet.html`, `/blog`, or an article | global navigation |
| F1 | step | Read hero + services | Hero value proposition and the three quality blocks | `/` — `homepage.html` |
| D1 | decision | Needs proof? | Visitor wants evidence of real work | — |
| F2 | step | Open Showcases / TrustNet | Navigates to the TrustNet case study | `/trustnet.html` — `showcases/trustnet.html` |
| F3 | step | Read work process | Understand / Planning / Development / Delivery | `/` — `#process` |
| D2 | decision | Convinced? | Visitor decides whether to make contact | — |
| F4 | step | Open contact modal | Modal opens over the current page | global — `modal_contact.html` / `modal_whats_your_project.html` |
| F5 | step | Read blog | Browse articles for expertise/voice | `/blog` — `index.html` |
| F6 | step | Fill email + message | Required email and message fields | modal form |
| OUT | exit | Submission sent | Formspree accepts the POST and forwards it | — |
| ERR | exit | No submission | Modal closed, invalid input, or network failure | — |

Kinds: `entry`, `step`, `decision`, `exit`, `subflow`.

## Decision rules

| Decision | Branch | Condition (explicit) |
| --- | --- | --- |
| D1 | yes | The visitor wants technical proof before contacting |
| D1 | no | The visitor is satisfied by the homepage value proposition |
| D2 | yes | The visitor chooses the contact CTA |
| D2 | no | The visitor goes back to the process or the blog |
| D3 | yes | The visitor chooses the contact CTA |
| D3 | no | The visitor leaves or reads the blog |

## Failure paths and edge cases

- **Formspree unreachable** — the browser shows a network error; the visitor can
  retry. No submission is stored locally.
- **Invalid email/message** — HTML `required` and `type="email"` block empty or
  malformed input before submission; Formspree re-validates.
- **Contact CTA on mobile** — the nav collapses into a toggle; the contact item
  is still reachable.

## Open questions

- [ ] Should the homepage also link to the blog as a primary proof path, or is
  the current nav-only entry sufficient? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.1 | Showcase renamed from TrustNet to TrustNet. |
| 2026-11-27 | 0.1.0 | Initial draft, derived from current templates. |
