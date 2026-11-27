# 05-operations

How SmileServices.dev is deployed and operated: the release process, the
origin, and runbooks.

## Contents

| Path | Purpose |
|---|---|
| `deployment/` | Deployment topology, environments, release procedure |
| `plans/` | Operations work queue (`queue.md`, `wip.md`, `done.md`) |
| `devops_goal.md` | The measurable target for the ops layer |
| `runbooks/` | Step-by-step procedures (deploy, rollback) |

## Rules

- Every deployment environment has a documented config parity contract with
  local dev; drift is a bug.
- Runbooks are written for a tired human at 03:00: exact commands, expected
  output, and a stop condition.
- Secrets never appear in this folder; reference the secret path only.
- A production incident produces a log entry and, when behaviour must change, a
  bug entry.

## Nature of this system

There is no server to operate. "Operations" is the release pipeline: build with
`make publish`, publish `output/` to `gh-pages`, and verify the origin. GitHub
Pages owns hosting, TLS, and scaling.
