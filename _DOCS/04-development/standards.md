# Development standards

The project's coding and review conventions. This is a Pelican static site:
"code" is Python build config, Jinja2 templates, SCSS, and Markdown content.

## Code organization

- **Content** lives in `content/pages/`; do not inline content into templates.
- **Templates** live in `themes/clean-blog/templates/`; shared markup goes in
  `components/` and is included, not copy-pasted.
- **Styling** lives in `src/scss/` partials imported by `main.scss`; never edit
  the compiled `themes/clean-blog/static/css/main.css` by hand.
- **Design tokens** (colors, spacing, type scale) are defined once at the top of
  `src/scss/main.scss` and referenced by partials.
- **Build settings** live in `pelicanconf.py` / `publishconf.py`; deployment
  commands live in the `Makefile` and `tasks.py`.

## Review rules

- Any change touching the **contact form**, **external scripts**, **submodules**,
  or the **deploy path** references the relevant doc (flow, threat model,
  security guards) and gets a second look.
- A change that alters a published route, the deploy model, or a third-party
  dependency requires an ADR first.
- Content changes state whether they affect legal/company information (footer,
  contact modal).

## Planning & workflow

- Active development and intent are tracked in `plan/`:
  - `queue.md`: the main milestone queue.
  - `wip.md`: the active detailed plan for the current part.
  - `done.md`: completed plan archives.
- Actual landed outcomes, verification states, and deviations are logged in
  [`log.md`](log.md).
- No code is written without an approved plan.

## Migrations

- There is no database. "Migration" here means a content or structure change
  that alters routes, submodule pointers, or published URLs.
- A route/submodule change documents its redirect/impact in the change entry and
  in `log.md`.

## Testing (baseline)

There is no automated test suite in the repo today. The baseline checks before
declaring work done:

- **Build** — `make html` (and `make publish` before a release) succeeds.
- **Preview** — `make serve` and manually check the affected routes.
- **Content** — the affected page/article renders with correct metadata.
- **Links** — no new broken internal links (`/`, `/trustnet.html`, `/blog`).
- **Contact form** — if touched, verify it still opens and posts to the intended
  Formspree endpoint (do not submit spam).

A CI build check is the planned automated gate; see `plan/queue.md` (M3.2).

## Lint & typecheck

There is no linter or typechecker configured. The build is the primary check:

```sh
make html          # build the site
make publish       # production build (before release)
npm run css        # only if SCSS changed (see SP-01 on Node 24)
```
