---
id: seq-<slug>
type: sequence
title: <Name of the interaction being traced>
status: draft            # draft | review | approved | deprecated
version: 0.1.0
updated: <YYYY-MM-DD>
owners: []
trigger: <what starts this exchange>
participants: []         # e.g. [visitor, browser, formspree]
sync: <sync | async | mixed>
idempotent: <yes | no>
related:
  flows: []
  states: []
  screens: []
  code: []
---

# <Title> — sequence

## Purpose

<!-- 1-3 sentences. Which step of which flow this expands, and what contract it pins down. -->

## Diagram

<!-- Participant aliases MUST match the Participants table. Keep `autonumber` so steps are citable. -->

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant B as Browser
    participant F as Formspree
    participant I as Agency Inbox

    V->>B: submits form
    B->>F: POST /<form-id>
    F->>F: validate + spam-check
    alt accepted
        F->>I: forward email
        F-->>B: 200 OK
        B-->>V: confirmation
    else rejected
        F-->>B: 422 / error
        B-->>V: error state
    end
```

## Participants

| Alias | Name | Kind | Responsibility |
| --- | --- | --- | --- |
| V | Visitor | actor | <provides input> |
| B | Browser | client | <renders form, submits> |
| F | Formspree | third-party service | <validates, forwards, spam-checks> |
| I | Agency Inbox | receiver | <receives submission email> |

## Step contract

<!-- The machine-readable contract. Numbers match `autonumber` in the diagram. -->

| # | From → To | Message | Payload / shape | Notes |
| --- | --- | --- | --- | --- |
| 1 | V → B | submits form | <fields> | <required fields> |
| 2 | B → F | POST /<form-id> | <form-encoded body> | <no auth; public endpoint> |
| 3 | F → F | validate + spam-check | — | <Formspree rules> |
| 4 | F → I | forward email | <email> | — |
| 5 | F → B | 200 OK | <response> | — |
| 6 | B → V | confirmation | — | <what the visitor sees> |

## Failure modes

| Step | Failure | Response | Retry / recovery |
| --- | --- | --- | --- |
| 2 | <network timeout> | <browser error> | <visitor retries> |
| 3 | <spam / missing field> | <error from Formspree> | <visitor corrects> |

## Non-functional notes

- **Timeouts** — <per-hop budget.>
- **Retries** — <policy, and whether the operation is safe to repeat.>
- **Auth** — <what is checked, where. This site has no auth.>
- **Privacy** — <what personal data is sent and where it goes.>

## Open questions

- [ ] <Unresolved decision.>

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| <YYYY-MM-DD> | 0.1.0 | Initial draft. |
