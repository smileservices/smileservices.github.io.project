# Development log

Running record of where the build actually is: what landed, what it cost, what
is deliberately not done yet. Newest first.

This is the **status** file. Intent lives in [`plan/queue.md`](plan/queue.md);
decisions belong in [ADRs](../02-architecture/decisions/); open go/no-go
questions in [`spikes.md`](../02-architecture/spikes.md). This file records the
sequence and what actually happened.

---

## 2026-11-27 — Replace Noodles.dev showcase with TrustNet

**State:** `landed`.

- **What changed.** Deleted `content/pages/noodles.md` and added
  `content/pages/trustnet.md` (`/trustnet.html`); renamed the showcase templates
  to `trustnet.html`, `trustnet_header.html`, `trustnet_accordion.html`; rewrote
  the header and nine accordion sections as a TrustNet case study; captured
  `static/images/trustnet.png` from trustnet.app with Playwright; added SVG logos
  for Ory, Go, Vault, PostgreSQL, RabbitMQ, Redis, React, Caddy, Cloudflare;
  removed `noodles.png`; updated the homepage showcase and nav link.
- **Docs.** Renamed the showcase screen doc, updated the registry, home screen,
  visitor journey, site model, features, overview, theme, content sources,
  standards, roadmap, and deploy runbooks; resolved the unused-showcase open
  question.
- **Verified.** `pelican content -o output -s pelicanconf.py` exits 0 (2 pages);
  Playwright: all showcase images load, `/trustnet.html` renders desktop and
  mobile, accordion toggles, and no `noodles` links remain in the generated home
  or showcase pages. Stale `output/noodles.html` removed.
- **Not done.** Blog/tag pages were not regenerated because the `content/blog`
  submodule is not initialized; nothing was published or committed.

## 2026-11-27 — Documentation baseline

**State:** `landed`.

- **What changed.** Created the `_DOCS/` tree from `~/dev/APP_TEMPLATE` and
  adapted it to this project (Pelican static site on GitHub Pages): overview,
  product flows/screens/states/sequences, architecture (build, theme, SCSS,
  content sources, hosting), ADRs 0001–0002, spikes, threat model, runtime,
  development plan/log/guards/standards, operations, compliance, and the open
  questions index. Referenced the real repo layout (`content/`, `themes/`,
  `src/scss`, `output/`, `Makefile`) instead of the template's `_DEV/_DESIGN/
  _TEST`.
- **Tooling.** Installed/upgraded `graft` to 0.30.1 and `@google/stitch` 0.13.0
  globally.
- **Verified.** Tree created with the expected folders; docs reference existing
  files. No site build was run (no content/code changed).
- **Surprises / cost.** The template assumes `_DEV`, `_DESIGN`, `_TEST`, and a
  root `CLAUDE.md`; this project has none. References were rewritten to point at
  the actual build dirs and to `_DOCS/AGENTS.md` as the binding workflow.
- **Not done.** No application/theme/content code changes. No CI added.
- **Deviations from the plan.** n/a (this entry records the initial doc setup).

---
