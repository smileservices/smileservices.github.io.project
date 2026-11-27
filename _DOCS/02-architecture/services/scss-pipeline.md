# SCSS pipeline

## Responsibility

Compiles the SCSS sources in `src/scss/` into a single compressed CSS file at
`themes/clean-blog/static/css/main.css`, which the theme then serves.

## Owns

- Stylesheet source of truth: `src/scss/*.scss` (partials + `main.scss`
  entry point with tokens and imports).
- The compiled artifact: `themes/clean-blog/static/css/main.css`.
- Design tokens: font sizes, colors, spacing, radii, breakpoints (top of
  `main.scss`).

## Does NOT own

- HTML structure — `theme.md`.
- Build/deploy — `pelican-build.md`, `../../05-operations/deployment/`.

## Interfaces

| Interface | Direction | Contract |
|---|---|---|
| `src/scss/main.scss` | in | Entry point + tokens + `@import` list |
| `npm run css` | in | `node-sass --output-style compressed src/scss/ -o themes/clean-blog/static/css/` |
| `themes/clean-blog/static/css/main.css` | out | Consumed by the theme |

## Workflow

```sh
npm install        # installs node-sass (pinned ^5.0.0)
npm run css        # recompile SCSS → main.css
make html          # rebuild the site so output/ picks up the new CSS
```

`reload_css.sh` chains the three commands for quick iteration.

## Failure and scaling notes

- **Toolchain risk** — `node-sass@^5` predates modern Node (this checkout runs
  Node 24) and will not compile as-is. The compiled `main.css` is committed, so
  `make html` still produces a styled site without running the CSS step. See
  [`../spikes.md`](../spikes.md) `SP-01`.
- **Single bundle** — one CSS file is intentional (small bytes, one request).
  Splitting is a performance decision that needs an ADR.

## Open questions

- [ ] Migrate from the unmaintained `node-sass` to `sass` (Dart Sass) or a
  current build tool? (blocker for SCSS changes on current Node)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft. |
