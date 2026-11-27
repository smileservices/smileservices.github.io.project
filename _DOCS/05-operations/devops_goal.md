# DevOps goal

The measurable target for the operations layer. Keep it concrete: a goal that
cannot be tested is a wish.

## Goal

Make publishing SmileServices.dev a **repeatable, verifiable, reversible** action
that any maintainer can perform from a clean checkout, without relying on tribal
knowledge of the 2020-era toolchain.

## Exit criteria

- [ ] A clean environment builds the site from the documented commands.
- [ ] A release is deployable and rollback-able with documented commands.
- [ ] CI runs `make publish` on push/PR and blocks a broken build.
- [ ] The deployed `gh-pages` is verifiably in sync with the source commit.
- [ ] Config parity (CNAME, Formspree id, submodule commit) is checked per
  release.
- [ ] A runbook exists for deploy failure and rollback (this folder).

## Non-goals (for now)

- A staging environment — the site is static and low-risk; revisit if a
  preview-per-PR workflow is wanted.
- Self-hosted infrastructure — GitHub Pages is sufficient.
- Uptime monitoring — a static origin with no backend; revisit if uptime
  guarantees become a requirement.
