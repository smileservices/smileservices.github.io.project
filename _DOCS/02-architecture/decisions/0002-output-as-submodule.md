# 0002 — Publish via the `output` submodule

- Status: accepted
- Date: 2026-11-27 (recorded; decision predates this ADR)

## Context

The built site must live in a separate GitHub repository (`smileservices.github.io`)
so GitHub Pages can serve it from `gh-pages`. The source repo also wants to keep
`output/` available locally so builds and deploys are reproducible.

## Decision

Track the published repository as the **`output/` git submodule**, and deploy
with `make github`, which runs `make publish` and then `ghp-import` to push
`output/` to the `gh-pages` branch.

## Consequences

- **Easier** — the deployed tree is version-pinned alongside the source; one
  command publishes.
- **Harder** — two repositories must be kept in sync; a fresh clone needs
  `git submodule update --init`; `output/` is also listed in `.gitignore`, which
  can confuse contributors about what is tracked.
- **Enforce** — producers must update the `output` submodule pointer deliberately
  when deploying; source changes alone do not reach the origin.
