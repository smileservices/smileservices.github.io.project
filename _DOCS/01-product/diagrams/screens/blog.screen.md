---
id: screen-blog
type: screen
title: Blog index
status: approved
version: 0.1.0
updated: 2026-11-27
owners: [owner]
route: /blog
area: blog
template: themes/clean-blog/templates/index.html
related:
  flows: [flow-visitor-journey]
  code:
    - themes/clean-blog/templates/index.html
    - themes/clean-blog/templates/article.html
    - themes/clean-blog/templates/pagination.html
---

# Blog index — screen

## Purpose

Lists published articles so visitors can assess the agency's expertise and
writing. Articles are generated from the `content/blog` submodule.

## Layout

1. **Global navigation**
2. **Blog header** — "Blog" + three sub-points
3. **Article list** — title, summary, posted date per article
4. **Pagination** — older/newer when more than one page
5. **Footer CTA + footer / modals**

Article pages use `article.html`: title, subheading, author/date, body, tags,
sharing block, and meta/OpenGraph tags.

## Copy

| Element | Copy (placeholder form) | Pinned |
| --- | --- | --- |
| Header | `Blog` | yes |
| Sub-points | `Cost effective solutions` · `Productive meetings with fast deliveries` · `24/7 support with sameday response` | yes |
| Meta | `Posted on {date}` | no |
| Pagination | `Older Posts →` / `← Newest Posts` | no |

## Actions

| Action | Trigger | Result |
| --- | --- | --- |
| Open article | Click article title | `/blog/<date>-<slug>.html` |
| Page | Click older/newer | Next/previous page |
| Contact | Contact / CTA | Open contact modal |

## Validation

None.

## Navigation outcomes

| Outcome | Trigger | Next screen / exit |
| --- | --- | --- |
| Article | Article title | article template |
| Home | Logo | `screen-home` |
| Contact | Contact | `state-contact-form` |

## Edge cases

- **No articles** — a fresh clone without the initialized `content/blog`
  submodule renders an empty list (no error).
- **Article images/meta** — OpenGraph/Twitter images fall back to
  `images/post-bg.jpg` when no `header_cover`/`og_image` metadata is set.

## Open questions

- [ ] Should the blog be actively maintained? (see `../../core/README.md`)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft from current templates. |
