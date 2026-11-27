---
id: screen-showcases-trustnet
type: screen
title: TrustNet showcase
status: approved
version: 0.1.1
updated: 2026-11-27
owners: [owner]
route: /trustnet.html
area: showcase
template: themes/clean-blog/templates/showcases/trustnet.html
related:
  flows: [flow-visitor-journey]
  code:
    - themes/clean-blog/templates/showcases/trustnet_header.html
    - themes/clean-blog/templates/showcases/trustnet_accordion.html
    - content/pages/trustnet.md
---

# TrustNet showcase — screen

## Purpose

A case study proving the agency can design, build, and operate a real product.
It documents TrustNet's identity model, OIDC integration, encryption and consent
audit design, data stores, and edge delivery.

## Layout

1. **Global navigation**
2. **Header** — "Showcasing TrustNet" and the product description
3. **Accordion sections** — Featured, identity without PII, standard OIDC,
   encryption/blind indexes, consent audit, consent escalation, Vault secrets,
   RabbitMQ events, segregated data stores, edge delivery
4. **Footer CTA + footer**
5. **Modals**

## Copy

| Element | Copy (placeholder form) | Pinned |
| --- | --- | --- |
| Title | `Showcasing TrustNet` | yes |
| Summary | `Identity for your product, without the PII in your database …` | yes |
| Sections | Architecture descriptions with highlighted guarantees | no |

## Actions

| Action | Trigger | Result |
| --- | --- | --- |
| Expand/collapse section | Click an accordion header | Toggle the section |
| Return home | Click logo | `/` |
| Contact | Click Contact / CTA | Open contact modal |

## Validation

None.

## Navigation outcomes

| Outcome | Trigger | Next screen / exit |
| --- | --- | --- |
| Home | Logo | `screen-home` |
| Blog | Blog link | `screen-blog` |
| Contact | Contact | `state-contact-form` |

## Edge cases

- **Long content on mobile** — accordions keep the page scannable; the
  technology logo grid has a mobile-specific layout.

## Open questions

- [ ] Should the TrustNet architecture claims be reviewed by the owner before
  each publish? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.1 | Replaced the Noodles.dev case study with TrustNet. |
| 2026-11-27 | 0.1.0 | Initial draft from current templates. |
