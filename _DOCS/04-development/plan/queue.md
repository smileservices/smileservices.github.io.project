# Implementation plan

This is the main queue of plans. As a section gets in focus, a more detailed
plan is created in [`wip.md`](wip.md) or a focused plan file. When a section is
completed, its plan is archived in [`done.md`](done.md) and removed from here.

The plan is refined with and approved by the project owner **before**
implementation starts — see the workflow in [`../../AGENTS.md`](../../AGENTS.md).
Progress and outcomes are recorded per part in [`../log.md`](../log.md); this
file holds intent, `log.md` holds what actually happened.

Milestones are sequential; parts within a milestone are the confirmation
checkpoints — after each part is implemented and logged, work pauses for the
owner's confirmation.

Status legend: `[ ]` planned · `[~]` in progress / awaiting confirmation ·
`[x]` done (logged) · `[!]` blocked / dropped.

---

## Milestone M1 — Documentation baseline `[x]`

- [x] **M1.1 — `_DOCS` tree adapted to the Pelican project.** Landed 2026-11-27;
  see [`../log.md`](../log.md).

---

## Milestone M2 — Reliable local build `[ ]`

- [ ] **M2.1 — Resolve SPIKE SP-01: SCSS toolchain on current Node.**
  Replace/greenlight `node-sass` so `npm run css` works on Node 24. Exit:
  `npm run css` produces `themes/clean-blog/static/css/main.css` with no error.
- [ ] **M2.2 — Reproducible Python build.** Pin a working environment for
  Pelican (virtualenv or upgraded compatible pin) and document it in
  `03-runtime/local-dev.md`. Exit: a fresh machine follows the README and gets a
  site.

---

## Milestone M3 — Reliable release `[ ]`

- [ ] **M3.1 — Resolve SPIKE SP-02: deploy path.** Decide manual `make github`
  vs CI publish; record as an ADR. Exit: documented, repeatable release.
- [ ] **M3.2 — Add a CI build check.** On push/PR, run `make publish` so a
  broken build cannot merge. Exit: CI job green/red on build success.

---

## Milestone M4 — Content & SEO hygiene `[ ]`

- [ ] **M4.1 — Blog submodule lifecycle.** Document/automate
  `git submodule update --init --recursive`; confirm blog is maintained.
- [ ] **M4.2 — SEO/metadata review.** Confirm absolute `SITEURL`, sitemap/robots,
  canonical URLs, and OpenGraph fallbacks.

---

## Open change requests

_None._

---

## Deferred / carried forward

- **Analytics decision** — templates support Google Analytics/Gauges/Piwik but
  none is configured; deferred pending a privacy decision
  (`../07-open_questions/index.md`).

---

## Cross-cutting / standing items

- **Logging discipline** — every landed part records what was verified vs merely
  written.
- **Docs stay in sync** — a change that alters a route, deploy step, or
  third-party dependency updates the matching doc in the same change.
- **Guards executed** — a guard that is never checked decays; bake build/check
  steps into CI (M3.2).

---

## Completed

All completed work is archived in [`done.md`](done.md) with detail in
[`../log.md`](../log.md). Do not re-plan it here.
