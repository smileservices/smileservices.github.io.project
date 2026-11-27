# Completed plans

Reference plan with done points. Newest first.

## Replace Noodles.dev showcase with TrustNet `[x]`

**Done 2026-11-27.**

- **Problem.** The only showcase was the stale Noodles.dev case study.
- **Change.** Renamed the page route/templates to `/trustnet.html`, rewrote the
  header and accordion as a TrustNet case study, captured a TrustNet homepage
  screenshot, added brand logos for the real stack (Ory, Go, Vault, PostgreSQL,
  RabbitMQ, Redis, React, Caddy, Cloudflare), and updated the homepage, nav, and
  `_DOCS` references.
- **Tests.** `pelican content -o output -s pelicanconf.py` exits 0; Playwright
  checks confirmed all showcase images load, no `noodles` links remain in the
  generated home/showcase pages, and the accordion toggles.
- **Verified.** Desktop and mobile showcase renders reviewed; `output/trustnet.html`
  generated; stale `output/noodles.html` removed.
- **Not done.** Blog story pages and tag pages were not regenerated (blog
  submodule not initialized); `output/` was not published. The `cta-noodles`
  SCSS class name was left unchanged.

## Documentation baseline `[x]`

**Done 2026-11-27.**

- **Problem.** The project had no `_DOCS`; product/architecture/runtime intent
  was only implicit in the Pelican config, theme, and Makefile.
- **Change.** Added the full `_DOCS` tree adapted from `~/dev/APP_TEMPLATE`:
  product flows/screens/states/sequences, architecture components + ADRs +
  spikes + threat model, runtime, development plan/log/standards/guards,
  operations, compliance, and the central open-questions index.
- **Tests.** Manual: tree structure and cross-file links reviewed; no site build
  was run (no content/code changed).
- **Verified.** Docs reference real paths (`content/`, `themes/clean-blog`,
  `src/scss`, `output/`, `pelicanconf.py`, `publishconf.py`, `Makefile`).
- **Not done.** No code, theme, content, or CI changes.

<!--
  Keep entries in reverse-chronological order. Each entry should let a future
  agent answer: why does this code exist, what proves it works, and what was
  intentionally left out?
-->
