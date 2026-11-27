# Site model and terminology

The content model is small and is defined by Pelican plus the theme.

## Terms

- **Page** — a Markdown file under `content/pages/` with Pelican metadata
  (`Title`, `Save_as`, `Template`). Rendered to a fixed path, e.g. `home.md`
  with `Save_as: index.html`.
- **Article** — a Markdown blog post under `content/blog/` (a git submodule).
  Rendered to `/blog/<date>-<slug>.html`.
- **Template** — a Jinja2 file under `themes/clean-blog/templates/`. Pages
  select one via the `Template:` metadata; articles use `article.html`; the
  blog index uses `index.html`.
- **Component** — a reusable Jinja2 partial under
  `themes/clean-blog/templates/components/` (navigation, footer, modals,
  homepage sections).
- **Theme** — `themes/clean-blog`: templates + static assets + compiled CSS.
- **Published output** — the `output/` directory, itself a git submodule that
  points at the deployment repository (`smileservices.github.io`); `ghp-import`
  pushes it to the `gh-pages` branch.
- **Showcase** — a page presenting a real project. Only TrustNet is
  currently published (`/trustnet.html`).

## Content metadata (pages)

```text
Title: Home
Save_as: index.html
Template: homepage
```

- `Title` — used by the document title and navigation metadata.
- `Save_as` — the output path relative to the site root.
- `Template` — the Jinja2 template that renders the page.

## Site map (current)

| Path | Source | Template |
|---|---|---|
| `/` | `content/pages/home.md` | `homepage.html` |
| `/trustnet.html` | `content/pages/trustnet.md` | `showcases/trustnet.html` |
| `/blog` | `content/blog/` articles | `index.html` (index save-as) |
| `/blog/<date>-<slug>.html` | article Markdown | `article.html` |

## Open questions

- [ ] `MENUITEMS` in `pelicanconf.py` still points at a `secondary page`
  (`/pages/secondary-page`) that has no content source. Is it intentionally
  hidden (`DISPLAY_PAGES_ON_MENU = False`)? (non-blocker)

Mirror every open question in
[`../../07-open_questions/index.md`](../../07-open_questions/index.md).
