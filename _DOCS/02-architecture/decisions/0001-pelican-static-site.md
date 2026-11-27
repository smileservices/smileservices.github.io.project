# 0001 — Pelican static site on GitHub Pages

- Status: accepted
- Date: 2026-11-27 (recorded; decision predates this ADR)

## Context

The agency needs a simple public marketing + blog site. It has no user accounts,
no dynamic data, and no need for server-side rendering. The content changes are
infrequent (pages, blog posts). Operating a server or CMS would add cost and
attack surface for little benefit.

## Decision

Generate the site with **Pelican** (Python static site generator) from Markdown
content and a Jinja2 theme, and publish it as static files to **GitHub Pages** at
`smileservices.dev`.

## Consequences

- **Easier** — no runtime, no database, no patching; free hosting + TLS; content
  is plain Markdown; the whole site is a reviewable artifact.
- **Harder** — all interactivity is client-side; forms need a third party
  (Formspree); builds run on developer/CI machines, so toolchain drift is a
  real risk (see `../spikes.md`).
- **Enforce** — no server-side secrets; no dynamic endpoints; every new
  integration is a third-party dependency that must be recorded in
  `../../06-compliance/`.
