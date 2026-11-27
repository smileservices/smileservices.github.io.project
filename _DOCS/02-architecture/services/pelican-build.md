# Pelican build

## Responsibility

Reads `content/` (pages + blog), applies the `themes/clean-blog` theme, and
writes the complete static site into `output/`. It is driven by
`pelicanconf.py` (development) or `publishconf.py` (production).

## Owns

- Route generation: `ARTICLE_URL`, `INDEX_SAVE_AS`, page `Save_as`, page
  `Template` selection.
- Site settings: site name, author, timezone, language, menu, pagination,
  feeds, links/social.
- Production differences in `publishconf.py` (relative URLs, feeds, output
  deletion).

## Does NOT own

- HTML structure/visuals — the theme owns those (`theme.md`).
- CSS source — the SCSS pipeline owns it (`scss-pipeline.md`); Pelican only
  copies the compiled CSS as a static asset.
- Content authoring — `content-sources.md` owns it.
- Publishing to `gh-pages` — hosting/deployment owns it (`hosting.md`,
  `../../05-operations/deployment/`).

## Interfaces

| Interface | Direction | Contract |
|---|---|---|
| `content/` | in | Markdown + metadata (`Title`, `Save_as`, `Template`) |
| `themes/clean-blog/` | in | Jinja2 templates + static assets |
| `pelicanconf.py` / `publishconf.py` | in | Settings |
| `Makefile` / `tasks.py` | in | Build entry points |
| `output/` | out | Generated static site |

## Commands

| Command | Settings | Output |
|---|---|---|
| `make html` | `pelicanconf.py` | `output/` |
| `make serve` | `pelicanconf.py` | serve at `localhost:8000` |
| `make devserver` | `pelicanconf.py` | serve + regenerate |
| `make publish` | `publishconf.py` | `output/` (production) |

## Failure and scaling notes

- **No runtime** — the build runs locally/CI; there is nothing to scale. GitHub
  Pages serves the result.
- **Toolchain drift** — pinned Pelican 4.2 / Python 2-style shims may fail on
  modern Python. The build is the main fragility. See
  [`../spikes.md`](../spikes.md).
- **Submodule absence** — if `content/blog` is not initialized, the blog index
  renders empty rather than failing.

## Open questions

- [ ] Should the build move to a pinned Python virtualenv and a CI job rather
  than a developer machine? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft. |
