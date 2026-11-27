# Open Questions — Index

Every open question in `_DOCS` is tracked here, organized by the file path it
refers to. This is the single source of truth for what is unresolved; the source
docs carry the detail, this file carries the inventory and the
blocker/non-blocker tag.

**Tags:** `blocker` = must be resolved before the referenced doc/flow can be
implemented or promoted, or before a named milestone/launch can proceed.
`non-blocker` = deferred detail, config pinning, or a follow-up that does not
block the referenced surface.

**Scope:** includes Open questions sections, Deferred sections, unresolved
`[ ]` decision items, `TBD`s, and open spikes in `01-product`,
`02-architecture`, `03-runtime`, `05-operations`, and `06-compliance`.
Implementation work items tracked in `04-development/plan/queue.md` are tasks, not
questions, and are excluded by design. Template placeholders (`templates/*.md`)
are excluded.

**Counts:** **12** blockers · **24** non-blockers · **36** total (2026-11-27).

---

## `01-product/core/README.md`

- [non-blocker] **Is the blog still maintained?** — `content/blog` is a submodule that is empty until initialized. Source: *Open questions*.

## `01-product/core/features.md`

- [non-blocker] **Is UC4 (blog) actively maintained?** — depends on the blog submodule lifecycle. Source: *Open questions*.
- [non-blocker] **Should there be an analytics use case?** — templates support GA/Gauges/Piwik but none is configured. Source: *Open questions*.

## `01-product/core/site-model.md`

- [non-blocker] **Is the `MENUITEMS` `secondary page` dead?** — points at `/pages/secondary-page` with no content source. Source: *Open questions*.

## `01-product/diagrams/flows/visitor-journey.flow.md`

- [non-blocker] **Should the homepage link the blog as a primary proof path?** — currently nav-only. Source: *Open questions*.

## `01-product/diagrams/flows/contact-request.flow.md`

- [non-blocker] **Should submissions be confirmed in-page instead of navigating to Formspree?** Source: *Open questions*.

## `01-product/diagrams/states/contact-form.state.md`

- [non-blocker] **Should double-submission be prevented?** — native POST navigates away. Source: *Open questions*.

## `01-product/diagrams/sequences/contact-form-submission.sequence.md`

- [blocker] **Who owns the Formspree account for form id `mnqgorpj`?** — notification email and spam policy unknown; blocks contact reliability. Source: *Open questions*.

## `01-product/diagrams/screens/home.screen.md`

- [non-blocker] **Should the footer copyright stay pinned to `2020`?** Source: *Open questions*.
- [non-blocker] **Is the "Production Workflow In Detail" link wanted?** — currently commented out. Source: *Open questions*.

## `01-product/diagrams/screens/showcases-trustnet.screen.md`

- [non-blocker] **Should the TrustNet architecture claims be reviewed by the owner before each publish?** Source: *Open questions*.

## `01-product/diagrams/screens/blog.screen.md`

- [non-blocker] **Should the blog be actively maintained?** Source: *Open questions*.

## `02-architecture/services/pelican-build.md`

- [non-blocker] **Move the build to a pinned venv + CI?** Source: *Open questions*.

## `02-architecture/services/theme.md`

- [non-blocker] **Rename the theme** now that it has diverged from upstream Clean Blog? Source: *Open questions*.

## `02-architecture/services/scss-pipeline.md`

- [blocker] **Migrate off `node-sass` to Dart Sass or a current tool?** — blocks SCSS changes on Node 24. Source: *Open questions*.

## `02-architecture/services/content-sources.md`

- [non-blocker] **Is the `secondary page` menu entry dead?** Source: *Open questions*.

## `02-architecture/services/hosting.md`

- [blocker] **Confirm the canonical deploy path and whether `output/` stays a submodule.** Source: *Open questions*.

## `02-architecture/infrastructure/hosting.md`

- [non-blocker] **Is the Google Fonts request acceptable, or should fonts be self-hosted?** Source: *Open questions*.
- [non-blocker] **Are `gh-pages` deployment protections configured?** Source: *Open questions*.

## `02-architecture/spikes.md`

- [blocker] **Resolve SP-01** — toolchain build compatibility on current Node/Python. Source: *Register*.
- [blocker] **Resolve SP-02** — deploy path: submodule vs CI. Source: *Register*.

## `02-architecture/threat-model.md`

- [non-blocker] **Do we need a captcha/extra spam control?** Source: *Open questions*.
- [non-blocker] **Should Google Fonts be self-hosted?** Source: *Open questions*.

## `03-runtime/environments.md`

- [blocker] **Confirm `SITEURL`/`RELATIVE_URLS` for production** — current empty `SITEURL` + `RELATIVE_URLS = False` needs verification for absolute/canonical URLs. Source: *Open questions*.

## `03-runtime/local-dev.md`

- [non-blocker] **Provide a pinned venv/requirements that works on current Python.** Source: *Open questions*.

## `04-development/design/plan.md`

- [non-blocker] **Extract a design-system catalogue (`_DESIGN`-style)?** Source: *Open design questions*.

## `05-operations/deployment/README.md`

- [blocker] **Is `make github` from a dev machine the approved release path, or should CI own it?** Source: *Open questions* (see SPIKE SP-02).

## `06-compliance/README.md`

- [blocker] **Is a privacy policy / cookie notice published and linked?** Source: *Open questions*.
- [blocker] **What is the contact-email retention period?** Source: *Open questions*.

## `06-compliance/data-inventory.md`

- [non-blocker] **Fill in the retention period for Formspree and the agency inbox.** Source: *Open questions*.
- [non-blocker] **Decide whether Google Fonts is self-hosted.** Source: *Open questions*.

## `06-compliance/gdpr.md`

- [blocker] **Publish and link a privacy policy / cookie notice.** Source: *Open questions*.
- [blocker] **Define and document the enquiry retention period.** Source: *Open questions*.
- [blocker] **Confirm the DPA status with Formspree and Google.** Source: *Open questions*.

## `06-compliance/processor-dpas.md`

- [non-blocker] **Confirm and record the DPA/terms links and dates** for Formspree and Google Fonts. Source: *Open questions*.
- [non-blocker] **Decide whether Google Fonts stays third-party or is self-hosted.** Source: *Open questions*.

<!--
  Group by source file. When a question is resolved, remove it from its source
  doc AND from this index in the same change, and update the counts.
  A question that is not listed here is not tracked.
-->
