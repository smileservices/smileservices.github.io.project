# Hosting

## Responsibility

Serves the built static site at `https://smileservices.dev` via GitHub Pages,
using the `output/` git submodule and the `gh-pages` branch produced by
`make github`.

## Owns

- The published origin and domain (`output/CNAME` → `smileservices.dev`).
- The `gh-pages` branch content (generated HTML/CSS/JS).
- TLS termination and edge delivery (GitHub Pages).

## Does NOT own

- Building the site — `pelican-build.md`.
- The source content or theme.
- Form processing — Formspree (see `../../06-compliance/processor-dpas.md`).

## Interfaces

| Interface | Direction | Contract |
|---|---|---|
| `output/` submodule | in | Generated site tree to publish |
| `ghp-import` | in | Pushes `output/` to `gh-pages` |
| `CNAME` | in | Custom domain `smileservices.dev` |
| Public HTTP(S) | out | Serves the site |

## Failure and scaling notes

- **Static scaling** — GitHub Pages + its CDN handle traffic; no capacity work.
- **Stale deploy** — if `make github` is not run, the origin keeps the previous
  build; source changes are invisible until deployed.
- **Submodule coupling** — `output/` is a separate repo; deployment can diverge
  from this repo's source if the submodule is not updated.

## Open questions

- [ ] Confirm the canonical deploy path (`make github` from a dev machine vs a
  CI job) and whether `output/` should stay a submodule. (blocker for a reliable
  release process)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft. |
