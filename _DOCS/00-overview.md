# SmileServices.dev — Overview

<!--
  The overview is the front door. Keep it short: thesis, why it matters,
  terminology, and the reading order. Details belong in the numbered folders.
-->

## Thesis

**SmileServices.dev** is the public marketing and blog site of SC Smile
Services SRL, a software agency that builds web applications and automation.
It is a **fully static site**: [Pelican](https://getpelican.com/) turns Markdown
pages and a blog into HTML that is published to **GitHub Pages** and served at
`https://smileservices.dev`. There is no server, database, or application
runtime to operate — the contract is the generated HTML/CSS/JS and the
deployment pipeline that puts it at the origin.

Core terms: **page** is a Markdown file under `content/pages/` rendered by a
Jinja2 template; **article** is a blog post under `content/blog/` (git
submodule); **theme** is `themes/clean-blog` (Jinja2 templates + compiled CSS);
**published output** is the `output/` git submodule pushed to the `gh-pages`
branch. The site is a static publishing pipeline, not a service-oriented
backend — see
[`02-architecture/decisions/0001-pelican-static-site.md`](02-architecture/decisions/0001-pelican-static-site.md).

## Why it matters

- **The site is the sales surface.** Visitors decide whether to contact the
  agency from the homepage, the TrustNet showcase, and the blog. The contact
  modal is the only conversion path. See
  [`01-product/core/features.md`](01-product/core/features.md).
- **It is deployed as a repository artifact, not a running server.** `make
  publish` builds with `publishconf.py`, and `make github` pushes the result to
  the `gh-pages` branch via `ghp-import`. See
  [`05-operations/deployment/`](05-operations/deployment/).
- **Contact data leaves the origin through a third party.** Both forms POST to
  Formspree (`formspree.io/mnqgorpj`); we never store submissions. See
  [`06-compliance/data-inventory.md`](06-compliance/data-inventory.md).
- **Known critical risk** — the toolchain is pinned to 2020-era versions
  (Pelican 4.2, node-sass 5) that do not run on current Node. The compiled CSS
  is committed so the site still builds with `make html`; the SCSS step is the
  fragile part. See
  [`02-architecture/spikes.md`](02-architecture/spikes.md).

## Reading order

| Section | What's in it |
|---|---|
| [01-product/](01-product/) | Use cases, actors, site model, flows, screens, states, sequences |
| [02-architecture/](02-architecture/) | Build pipeline, theme, SCSS, content sources, hosting, ADRs, spikes, threat model |
| [03-runtime/](03-runtime/) | Environments, local dev, secrets |
| [04-development/](04-development/) | **Approved plan** (`plan/queue.md`) · **build status** (`log.md`) · standards · guards |
| [05-operations/](05-operations/) | GitHub Pages deployment and operations |
| [06-compliance/](06-compliance/) | Privacy/GDPR mapping, data inventory, processors |
| [07-open_questions/](07-open_questions/) | Every unresolved question in one inventory |

## Repository map

```text
.
├── content/            # Markdown pages + blog (blog is a git submodule)
├── themes/clean-blog/  # Jinja2 templates, static assets, compiled CSS
├── src/scss/           # SCSS source compiled into the theme
├── output/             # published site (git submodule → smileservices.github.io)
├── pelicanconf.py      # development settings
├── publishconf.py      # production settings
├── Makefile            # html / serve / publish / github targets
├── tasks.py            # Invoke tasks (alternative to the Makefile)
└── _DOCS/              # this documentation tree
```

## How to use this documentation

1. Read [`AGENTS.md`](AGENTS.md) before changing anything user-facing.
2. Draw or update the product flow before the screen, and the screen before the
   template.
3. Record a decision as an ADR before implementing it.
4. Keep [`04-development/log.md`](04-development/log.md) honest: landed,
   verified, deliberately not done.
