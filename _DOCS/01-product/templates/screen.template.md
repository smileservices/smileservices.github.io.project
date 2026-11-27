---
id: screen-<slug>
type: screen
title: <Name of the screen/page>
status: draft            # draft | review | approved | deprecated
version: 0.1.0
updated: <YYYY-MM-DD>
owners: []
route: <url path>
area: <public | blog | showcase>            # which area hosts it
template: <themes/clean-blog/templates/...>
related:
  flows: []              # e.g. [flow-visitor-journey]
  states: []
  sequences: []
  code: []
---

# <Title> — screen

## Purpose

<!-- 1-3 sentences. Which flow step(s) render this screen and what the visitor
achieves here. -->

## Layout

<!-- The screen's regions, keyed to the flow node labels that produce them
(e.g. "hero", "showcase cards", "primary CTA", "footer"). -->

## Copy

<!-- Screen copy is specified as STRUCTURE with placeholders, not final
microcopy. Placeholders: {agency} (display name), {project} (project name),
{n} (count). Strings marked Pinned are load-bearing (legal/UX guarantees); they
must not change without a spec change. -->

| Element | Copy (placeholder form) | Pinned |
| --- | --- | --- |
| <region/element> | <string with placeholders> | no / yes |

## Actions

<!-- Every visitor action on the screen. -->

| Action | Trigger | Result |
| --- | --- | --- |
| <label> | <gesture> | <what happens> |

## Validation

<!-- Client-side constraints, and where the authoritative behaviour lives. -->

## Navigation outcomes

<!-- Where the visitor can go from this screen and what makes each path happen. -->

| Outcome | Trigger | Next screen / exit |
| --- | --- | --- |
| <name> | <event> | <screen id or exit> |

## Edge cases

- <Unusual state and how the screen handles it.>

## Open questions

- [ ] <Unresolved decision.>

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| <YYYY-MM-DD> | 0.1.0 | Initial draft. |
