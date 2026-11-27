# Roadmap

The path from current state to the next release. The roadmap is a summary; the
authoritative queue is [`queue.md`](queue.md).

## Where the project stands

The site is live at `https://smileservices.dev` and is fully static. The
homepage, Noodles.dev showcase, blog index, and contact modals exist. There are
no automated tests, no CI build check, and the SCSS toolchain (node-sass 5) does
not build on current Node. The deploy path is manual (`make github`).

## Milestones

| Milestone | Goal | Exit criteria | Status |
|---|---|---|---|
| `M1` | Documentation baseline | `_DOCS` present and adapted | `[x]` |
| `M2` | Reliable local build | `make html` + `npm run css` work on current Node/Python | `[ ]` |
| `M3` | Reliable release | documented deploy path + CI build check | `[ ]` |
| `M4` | Content & SEO hygiene | blog lifecycle + metadata reviewed | `[ ]` |

## Deployment gates

1. **Build gate** — `make publish` must succeed. *(not enforced yet; M3.2)*
2. **Content gate** — legal/company details in the footer/contact modal reviewed.
3. **Privacy gate** — any new third-party script/processor documented in
   `06-compliance/`.

## Open work

- Bugs: [`bugs.md`](../bugs.md) — none.
- Changes: [`changes.md`](../changes.md) — none.
- Questions: [`07-open_questions/index.md`](../../07-open_questions/index.md).

## Bottom line

The content surface is complete; the risk is in the **build/release machinery**
(old toolchain, manual deploy). Stabilising M2 and M3 is what stands between the
current state and a dependable release process.
