---
id: screen-home
type: screen
title: Home
status: approved
version: 0.1.1
updated: 2026-11-27
owners: [owner]
route: /
area: public
template: themes/clean-blog/templates/homepage.html
related:
  flows: [flow-visitor-journey]
  states: [state-contact-form]
  sequences: [seq-contact-form-submission]
  code:
    - themes/clean-blog/templates/components/homepage/homepage_header.html
    - themes/clean-blog/templates/components/homepage/quality_custom_apps.html
    - themes/clean-blog/templates/components/homepage/projects_section.html
    - themes/clean-blog/templates/components/homepage/showcasing.html
    - themes/clean-blog/templates/components/homepage/work_process.html
---

# Home — screen

## Purpose

The primary sales surface. It states what the agency builds, establishes
quality/reliability, proves it with the TrustNet showcase, explains the work
process, and offers a contact CTA.

## Layout

Regions, top to bottom:

1. **Global navigation** — logo, Showcases, Work Process, Blog, Contact CTA.
2. **Hero** — "Building Web Apps & Automating Things" + three sub-points.
3. **Quality / services** — "Quality Custom Web Apps" + three blocks: Speed
   Matters, We Value Reliability, Maintainable Products.
4. **Projects banner** — NDA statement.
5. **Showcasing** — TrustNet card, technology logos, "See More" → `/trustnet.html`.
6. **Work Process** (`#process`) — Understand, Planning, Development, Delivery.
7. **Footer CTA** — "What's your Project About?" + "Tell Us About Your Project".
8. **Footer** — logo, copyright, links.
9. **Modals** — `modal-contact`, `modal-project`.

## Copy

| Element | Copy (placeholder form) | Pinned |
| --- | --- | --- |
| Hero H1 | `Building Web Apps & Automating Things` | yes |
| Hero sub-points | `Cost effective solutions` · `Productive meetings with fast deliveries` · `24/7 support with sameday response` | yes |
| Services H2 | `Quality Custom <b>Web Apps</b>` | no |
| NDA banner | `All of our projects have NDA clause … a few projects specifically to show off!` | no |
| Showcase link | `See More` → `/trustnet.html` | no |
| Process H2 | `Working <b>Process</b>` | no |
| Footer CTA | `What's your Project About?` / `Tell Us About Your Project` | yes |
| Copyright | `© 2020, smileservices.dev All Rights Reserved.` | yes — update year deliberately |

## Actions

| Action | Trigger | Result |
| --- | --- | --- |
| Navigate to showcases | Click "Showcases" / "See More" | Go to `/trustnet.html` |
| Jump to process | Click "Work Process" | Scroll to `#process` |
| Open blog | Click "Blog" | Go to `/blog` |
| Open contact | Click "Contact" | Open `modal-contact` |
| Open project CTA | Click "Tell Us About Your Project" | Open `modal-project` |
| Toggle mobile nav | Click hamburger | Toggle `.open` on `#navbar-menu` |

## Validation

No inputs on the page itself. The modals own their validation.

## Navigation outcomes

| Outcome | Trigger | Next screen / exit |
| --- | --- | --- |
| Showcases | Showcases / See More | `screen-showcases-trustnet` |
| Blog | Blog link | `screen-blog` |
| Contact | Contact / CTA | `state-contact-form` |
| Process | Work Process | same page, `#process` |

## Edge cases

- **NDA banner** — no client names are shown; only the TrustNet showcase is
  intentionally public.
- **Mobile** — sections stack; the nav collapses; technology logos use a
  mobile-specific layout.

## Open questions

- [ ] The footer copyright is pinned to `2020`. Should it become dynamic or be
  updated? (non-blocker)
- [ ] The "Production Workflow In Detail" link is commented out in
  `work_process.html`; is it wanted? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.1 | Showcase renamed from TrustNet to TrustNet. |
| 2026-11-27 | 0.1.0 | Initial draft from current templates. |
