# Design workflow

This project has no separate `_DESIGN` laboratory. The **rendered local build is
the visual specification**, and the sources of truth are:

- **Behaviour/UX intent** — `_DOCS/01-product/` (flows, screens, states).
- **Visual composition** — `themes/clean-blog/templates/` (structure) and
  `src/scss/` (tokens + rules).

## Order of work (design-related changes)

1. **Brief** — capture the requested change and the screen it affects.
2. **Spec** — update the matching `_DOCS` screen/flow doc (regions, copy,
   actions, outcomes).
3. **Design in source** — update the Jinja2 template and/or SCSS tokens/rules.
4. **Preview** — `make serve`, review locally, iterate.
5. **Implement/verify** — recompile CSS if needed, rebuild, and confirm the
   screen matches the spec.
6. **Log** — record the change in `../log.md` and archive the plan when done.

## Rules

- `_DOCS` is the source of truth for behaviour; templates + SCSS are the source
  of truth for visuals.
- **Tokens first** — change the token/rule in `main.scss`, not individual rules
  scattered across partials.
- When a screen doc changes, update the corresponding template in the same
  change (and vice versa).
- Never edit the compiled `themes/clean-blog/static/css/main.css` by hand; it is
  generated from `src/scss/`.
- A visual decision that is hard to reverse (new font, new layout system) goes in
  an ADR under `02-architecture/decisions/`.

## Open design questions

- [ ] Should the design system be extracted into documented tokens/components
  (a `_DESIGN`-style catalogue) now that the theme has diverged from upstream
  Clean Blog? (non-blocker)
