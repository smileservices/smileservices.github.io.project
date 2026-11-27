# Stakeholders and actors

| Actor | Type | Needs | Interacts with |
|---|---|---|---|
| Prospective client | human | Understand services, trust the team, make contact | Home, showcases, contact modal |
| Returning visitor / developer | human | Read blog articles and technical write-ups | Blog, articles |
| Search/social crawler | machine | Readable HTML, meta tags, OpenGraph | All pages, article head |
| Content author | human | Add/edit pages and blog posts without touching code | `content/`, `content/blog` submodule |
| Maintainer / developer | human | Change templates, theme, styling; build and deploy | `themes/clean-blog`, `src/scss`, `Makefile` |
| Formspree | third party | Accept form submissions and forward them by email | Contact forms |
| GitHub Pages | hosting | Serve the built `output/` from the `gh-pages` branch | Published site |
| SC Smile Services SRL | legal entity | Be represented accurately; own legal/compliance obligations | Footer, contact modal |

## Ownership

- **Content (pages)** — the repository owner edits `content/pages/`.
- **Blog articles** — authored in the `content/blog` submodule repository
  (`dev_blogpposts`), pinned by the parent repo.
- **Theme and styling** — the maintainer owns `themes/clean-blog` and
  `src/scss`.
- **Deployment** — the maintainer runs `make github` from a checkout with the
  `output` submodule.
- **Form submissions** — handled by Formspree and delivered to the agency
  inbox; no submission data is stored in this repository.
