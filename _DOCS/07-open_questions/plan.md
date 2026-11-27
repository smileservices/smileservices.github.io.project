# Open Questions — Resolution Plan

How the project addresses the open questions tracked in [`index.md`](index.md).

Process: pick a workstream → resolve the questions in the **source docs**
(decision, `[x]` flip, changelog, version bump per `../AGENTS.md`) → sync
`index.md` in the same change → commit. A question is resolved when its source
doc no longer lists it **and** the index no longer lists it.

Priorities: **blockers first**, then non-blockers grouped by milestone.

## Workstream 1 — Build & toolchain

- **Migrate off `node-sass`** (`02-architecture/services/scss-pipeline.md`) —
  resolve SPIKE SP-01; adopt Dart `sass` or a current bundler.
- **Pinned Python environment** (`02-architecture/services/pelican-build.md`,
  `03-runtime/local-dev.md`) — a reproducible build that works on current Python.

## Workstream 2 — Release

- **Deploy path** (`02-architecture/services/hosting.md`,
  `05-operations/deployment/README.md`) — resolve SPIKE SP-02; record the chosen
  path as an ADR.
- **Protections** (`02-architecture/infrastructure/hosting.md`) — `gh-pages`
  branch protection and CI build check (also `05-operations/plans/queue.md`
  OPS-1).

## Workstream 3 — Contact & compliance

- **Formspree ownership** (`.../sequences/contact-form-submission.sequence.md`)
  — identify owner, destination inbox, spam policy.
- **Privacy policy + retention** (`06-compliance/*`) — publish/link a policy,
  define retention, confirm DPAs.
- **Google Fonts** (`.../threat-model.md`, `06-compliance/*`) — keep or
  self-host; record the privacy decision.

## Workstream 4 — Content, SEO & design hygiene

- **Blog lifecycle** — confirm the blog is maintained and document the submodule
  init step.
- **`SITEURL`/canonical URLs** — verify `publishconf.py` for
  `https://smileservices.dev`.
- **Dead/placeholder UI** — `MENUITEMS` `secondary page`, commented
  "Production Workflow" link, pinned `2020` copyright.
- **Design catalogue** — decide whether to extract tokens/components into a
  `_DESIGN`-style reference.

## Definition of done

- Every `[ ]`/deferred/TBD item in the index is either resolved (source doc +
  index updated) or explicitly carried into `04-development/plan/queue.md` as a
  milestone item.
- The index's blocker count is zero, or every remaining blocker is a legal/ops
  action tracked outside the docs.
- No source doc and index disagreement: any doc change touching an open question
  updates both in one commit.
