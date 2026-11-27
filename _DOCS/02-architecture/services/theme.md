# Theme (templates + static assets)

## Responsibility

`themes/clean-blog` owns the rendered HTML structure and the static assets that
are copied to the site (images, fonts, icon set, JS, compiled CSS).

## Owns

- Jinja2 templates: `base_homepage.html`, `homepage.html`, `index.html`,
  `article.html`, `page.html`, `showcases/*`, `components/*`.
- Modal open/close behaviour (inline `openModal`/`closeModal` in
  `base_homepage.html`).
- Static assets: `static/images`, `static/fonts`, `static/icons`,
  `static/js/particles.*`, `static/css/main.css` (compiled, see
  `scss-pipeline.md`).

## Does NOT own

- Build settings/routes — `pelican-build.md`.
- SCSS source — `scss-pipeline.md`. The theme only receives the compiled CSS.
- Content text — `content-sources.md`.
- Third-party form processing — Formspree (`infrastructure/hosting.md`).

## Interfaces

| Interface | Direction | Contract |
|---|---|---|
| Pelican template context | in | `SITEURL`, `THEME_STATIC_DIR`, `articles_page`, `article`, `page`, `SOCIAL`, … |
| `components/*` includes | internal | Reusable partials |
| `static/**` | out | Copied into `output/theme/` |

## Template map

| Template | Used by |
|---|---|
| `base_homepage.html` | Layout + modals + inline modal JS |
| `homepage.html` | `/` |
| `index.html` | `/blog` index |
| `article.html` | each blog article |
| `page.html` | generic pages |
| `showcases/trustnet.html` | `/trustnet.html` |
| `components/navigation.html` | global nav |
| `components/footer.html` | footer + CTA |
| `components/modal_contact.html` | nav/footer contact modal |
| `components/modal_whats_your_project.html` | home CTA modal |

## Failure and scaling notes

- **Template errors fail the whole build** (Jinja2). There is no partial
  fallback.
- **Static-only** — no scaling concerns; GitHub Pages handles delivery.
- **External fonts** — `base_homepage.html` loads Google Fonts; a blocked font
  request degrades typography but not content.

## Open questions

- [ ] The theme began as the third-party "Clean Blog" theme and has diverged;
  should it be renamed to reflect ownership? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.1 | Showcase template and route renamed to TrustNet. |
| 2026-11-27 | 0.1.0 | Initial draft. |
