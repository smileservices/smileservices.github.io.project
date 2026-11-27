# Data inventory

Every place/flow where personal data appears. This site stores no data itself;
submissions transit a third-party processor.

| Data | Category | Source | Purpose | Lawful basis | Stored where | Retention | Notes |
|---|---|---|---|---|---|---|---|
| Email address | personal (contact) | Contact modal `_replyto` | Reply to a prospective client | Art. 6(1)(b) pre-contract / 6(1)(f) legitimate interest | Formspree + agency email inbox | Per inbox/Formspree policy — **TBD** | Required field |
| Message | personal (free text) | Contact modal `message` | Understand the enquiry | same as above | Formspree + agency email inbox | Per inbox/Formspree policy — **TBD** | Required; may contain any data the sender chooses |
| Visitor IP / user agent | personal (technical) | Every HTTP request | Deliver the page; TLS | Art. 6(1)(f) legitimate interest | GitHub Pages logs; Formspree | Provider-defined | Not stored by us |
| Visitor IP / user agent | personal (technical) | Google Fonts request | Render typography | Art. 6(1)(f) legitimate interest | Google | Provider-defined | Third-party request from the page |

## Stores

| Store | Owner | Data | Notes |
|---|---|---|---|
| Formspree | Formspree (processor) | Email + message | Configured form id `mnqgorpj` |
| Agency email inbox | SC Smile Services SRL | Forwarded submissions | Controller's own mailbox |
| GitHub Pages logs | GitHub | Request metadata | Hosting provider |
| This repository | SC Smile Services SRL | **No personal data** | Only public company/legal details |

## No-tracking statement

- No analytics is configured (`GOOGLE_ANALYTICS`, `GAUGES`, `PIWIK_*` unset).
- No cookies are set by the site's own code.
- The only third-party requests are Google Fonts (CSS/webfont) and, on submit,
  Formspree.

## Rules

- A new personal-data flow/column requires an entry here in the same change
  (guard G8/G10).
- Never place real submissions in fixtures or tests (guard G9).

## Open questions

- [ ] Fill in the retention period for Formspree and the agency inbox.
- [ ] Decide whether Google Fonts should be self-hosted to avoid third-party IP
  disclosure (see `../02-architecture/threat-model.md`).
