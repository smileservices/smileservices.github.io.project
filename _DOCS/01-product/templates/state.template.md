---
id: state-<slug>
type: state
title: <Name of the UI component whose states these are>
status: draft            # draft | review | approved | deprecated
version: 0.1.0
updated: <YYYY-MM-DD>
owners: []
subject: <modal | form | navigation>   # what holds the state
persisted_in: <in-memory (browser) | none>
initial: <StateName>
terminal: []             # e.g. [Submitted, Closed]
related:
  flows: []              # e.g. [flow-contact-request]
  screens: []
  sequences: []
  code: []
---

# <Title> — states

## Purpose

<!-- 1-3 sentences. Which UI component this machine governs and what invariant it protects. -->

## Diagram

<!-- State names MUST match the State dictionary. Transition labels MUST match the event names. -->

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: open
    Open --> Closed: close
    Open --> Submitting: submit
    Submitting --> Submitted: success
    Submitting --> Open: validation_error
    Submitted --> [*]
```

## State dictionary

| State | Meaning | Invariants (always true here) | Visible to visitor as | Terminal |
| --- | --- | --- | --- | --- |
| Closed | <meaning> | <e.g. not focusable> | <hidden> | yes |
| Open | <meaning> | <form fields editable> | <modal visible> | no |
| Submitting | <meaning> | <inputs disabled> | <pending button> | no |
| Submitted | <meaning> | <no duplicate submit> | <confirmation / redirect> | yes |

## Transition table

<!-- The machine-readable contract. Every arrow in the diagram appears here exactly once. -->

| From | Event | Guard (must be true) | To | Side effects |
| --- | --- | --- | --- | --- |
| Closed | open | <CTA clicked> | Open | <focus the form, lock body scroll> |
| Open | close | <overlay or close clicked> | Closed | <restore body scroll> |
| Open | submit | <required fields present> | Submitting | <POST to endpoint> |
| Submitting | success | <endpoint accepts> | Submitted | <confirmation> |
| Submitting | validation_error | <endpoint rejects> | Open | <field errors> |

## Illegal transitions

<!-- Explicit negatives stop agents from inventing shortcuts. -->

- `Closed -> Submitting` — <why it must not exist.>
- `Submitted -> *` — terminal, no outbound transitions.

## Timeouts and automatic transitions

| From | Trigger | After | To |
| --- | --- | --- | --- |
| <Submitting> | <no response> | <network timeout> | <Open> |

## Open questions

- [ ] <Unresolved decision.>

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| <YYYY-MM-DD> | 0.1.0 | Initial draft. |
