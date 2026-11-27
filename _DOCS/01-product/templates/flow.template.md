---
id: flow-<slug>
type: flow
title: <Human readable name of the visitor flow>
status: draft            # draft | review | approved | deprecated
version: 0.1.0
updated: <YYYY-MM-DD>
owners: []               # e.g. [owner]
scope: <site | page | feature>
actors: []               # e.g. [prospective-client, crawler]
entry: <what triggers this flow>
success: <what "done" means>
related:
  screens: []            # e.g. [screen-home]
  states: []             # e.g. [state-contact-form]
  sequences: []          # e.g. [seq-contact-form-submission]
  code: []               # e.g. [themes/clean-blog/templates/homepage.html]
---

# <Title>

## Purpose

<!-- 1-3 sentences. What visitor goal does this flow serve, and why does it exist?
     Write it so an agent reading only this section knows whether to keep reading. -->

## Actors and systems

| Actor / system | Role in this flow |
| --- | --- |
| <prospective-client> | <browses, decides, submits> |
| <github-pages> | <serves the pre-built HTML> |
| <formspree> | <receives contact submissions> |

## Diagram

<!-- Node IDs MUST match the Node dictionary below. Keep labels short; details go in the table. -->

```mermaid
flowchart TD
    IN(["Entry - visitor lands on a page"]) --> F1["Step one"]
    F1 --> D1{"Condition met?"}
    D1 -- yes --> F2["Step two"]
    D1 -- no --> F3["Alternative"]
    F2 --> OUT(["Exit - success"])
    F2 -. error .-> ERR(["Exit - failure"])
```

## Node dictionary

<!-- The machine-readable contract. One row per node ID in the diagram. -->

| ID | Kind | Label | What happens | Surface (route / template) |
| --- | --- | --- | --- | --- |
| IN | entry | Entry - visitor lands on a page | <trigger condition> | <route / template> |
| F1 | step | Step one | <action> | <route / template> |
| D1 | decision | Condition met? | <rule evaluated> | <where evaluated> |
| F2 | step | Step two | <action> | <route / template> |
| F3 | step | Alternative | <recovery / alternate action> | <route / template> |
| OUT | exit | Exit - success | <post-state> | — |
| ERR | exit | Exit - failure | <post-state> | — |

Kinds: `entry`, `step`, `decision`, `exit`, `subflow`.

## Decision rules

| Decision | Branch | Condition (explicit) |
| --- | --- | --- |
| D1 | yes | <precise, testable condition> |
| D1 | no | <precise, testable condition> |

## Failure paths and edge cases

- **<Case>** — <what the visitor sees, what the system does, where the flow resumes.>

## Open questions

- [ ] <Unresolved decision that blocks implementation.>

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| <YYYY-MM-DD> | 0.1.0 | Initial draft. |
