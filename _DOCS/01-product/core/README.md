# core — product definition

The product-level definition of SmileServices.dev: who it serves, what job it
does, and the canonical use cases the flows implement.

## Contents

| File | Purpose |
|---|---|
| `features.md` | Feature/use-case catalogue (UC1…) with scope and status |
| `stakeholders.md` | Actors, roles, and what each needs |
| `site-model.md` | The core content model and terminology (pages, articles, theme) |

## Rules

- Every feature maps to at least one flow diagram in `../diagrams/flows/`.
- Every term used here is defined once and reused everywhere.
- Scope changes are recorded with a date and an owner decision, not edited
  silently.

## Open questions

- [ ] Is the blog still maintained? `content/blog` is a git submodule that is
  empty in a fresh clone until `git submodule update --init` runs, and the
  latest posts were not present in this checkout. (non-blocker)

Mirror every open question in
[`../../07-open_questions/index.md`](../../07-open_questions/index.md).
