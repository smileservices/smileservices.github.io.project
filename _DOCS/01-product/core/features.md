# Features and use cases

Catalogue of what the site does, by visitor-facing use case. Status:
`[x]` shipped · `[~]` partial · `[ ]` planned.

| ID | Use case | Actor | Surface | Status |
|---|---|---|---|---|
| UC1 | Understand what the agency does and its value proposition | Prospective client | Home `/` | `[x]` |
| UC2 | Review proof of technical work | Prospective client | Home (Showcasing) → `/trustnet.html` | `[x]` |
| UC3 | Learn the working process | Prospective client | Home `#process` | `[x]` |
| UC4 | Read the agency blog | Visitor / developer | `/blog`, `/blog/<article>` | `[~]` — content lives in the `content/blog` submodule |
| UC5 | Contact the agency | Prospective client | Contact modal on every page | `[x]` |
| UC6 | Tell the agency about a project | Prospective client | "Tell Us About Your Project" modal (home CTA) | `[x]` |
| UC7 | Read company/legal identity | Any visitor | Contact modal footer | `[x]` |
| UC8 | Generate meta/OpenGraph data for sharing | Crawlers / social | Article templates | `[x]` |

## Non-functional intent

- **Static and fast** — no server-side rendering or database; pages are
  pre-built HTML.
- **Responsive** — supports all screen sizes (see screen docs).
- **Maintainable** — content edits do not require touching templates; styling
  changes go through SCSS.

## Open questions

- [ ] Is UC4 (blog) actively maintained? See `README.md` in this folder.
- [ ] Should there be an analytics use case (the templates support Google
  Analytics/Gauges/Piwik, but none is configured)? (non-blocker)

Mirror every open question in
[`../../07-open_questions/index.md`](../../07-open_questions/index.md).
