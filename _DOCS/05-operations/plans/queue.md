# Operations plan queue

Status legend: `[ ]` planned · `[~]` in progress · `[x]` done · `[!]` blocked.

## Open

- [ ] **OPS-1 — Add a CI build check.** Run `make publish` on push/PR so a
  broken build cannot be published. Exit: CI job exists and is green on a good
  build.
- [ ] **OPS-2 — Document/automate submodule init.** Ensure `content/blog` and
  `output` are initialized in build/deploy flows. Exit: a clean checkout deploys
  without manual submodule steps.
- [ ] **OPS-3 — Verify the Formspree form.** Confirm ownership, destination
  inbox, spam policy, and that submissions arrive. Exit: a test submission is
  received (then deleted).

## Deferred

- **Preview deployments per PR** — deferred; no staging environment today.
- **Uptime monitoring** — deferred; static origin, no backend.
