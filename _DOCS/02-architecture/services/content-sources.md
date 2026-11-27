# Content sources

## Responsibility

Owns the Markdown that becomes pages and articles: `content/pages/` in this
repository and `content/blog/` as a git submodule.

## Owns

- `content/pages/` — hand-authored pages:
  - `home.md` → `/` with `Template: homepage`
  - `trustnet.md` → `/trustnet.html` with `Template: showcases/trustnet`
- `content/blog/` — blog Markdown, sourced from the `dev_blogpposts`
  repository and pinned by this repo's submodule commit.

## Does NOT own

- Rendering/routes — `pelican-build.md`.
- Whether a page appears in nav — `pelicanconf.py` `MENUITEMS`.
- Article metadata semantics beyond Pelican's standard fields.

## Interfaces

| Interface | Direction | Contract |
|---|---|---|
| `content/pages/*.md` | in | Pelican page metadata + body |
| `content/blog/` (submodule) | in | Pelican article files |
| `.gitmodules` | in | Submodule URLs |

## Submodules

| Path | URL | Purpose |
|---|---|---|
| `content/blog` | `smileservices/dev_blogpposts` | Blog posts |
| `output` | `smileservices/smileservices.github.io` | Published site |
| `output/uikit` | `smileservices/uikit.serve` | Showcase asset |

A fresh clone must run `git submodule update --init --recursive` to populate
`content/blog`.

## Failure and scaling notes

- **Empty blog** — if the submodule is not initialized, `/blog` renders with no
  articles; the build still succeeds.
- **Content edits are cheap** — pages are plain Markdown; no code change needed.

## Open questions

- [x] Resolved 2026-11-27: the showcase page is `trustnet.md` and is in use; no
  unused showcase page remains.
- [ ] Is the `secondary page` in `MENUITEMS` dead? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.1 | Showcase page renamed to `trustnet.md`; unused-page question resolved. |
| 2026-11-27 | 0.1.0 | Initial draft. |
