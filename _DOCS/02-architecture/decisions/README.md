# Architecture Decision Records

Short, numbered, immutable records of non-obvious decisions. One file per
decision: `NNNN-short-title.md`. Never rewrite an accepted ADR — supersede it
with a new one.

## Template

```markdown
# NNNN — Title

- Status: proposed | accepted | superseded by NNNN
- Date: YYYY-MM-DD

## Context
What forces are at play; why a decision is needed.

## Decision
What we chose, stated plainly.

## Consequences
What becomes easier, what becomes harder, what we must now enforce.
```

## Index

| # | Title | Status |
|---|---|---|
| 0001 | [Pelican static site on GitHub Pages](0001-pelican-static-site.md) | **accepted** |
| 0002 | [Publish via the `output` submodule](0002-output-as-submodule.md) | **accepted** |
