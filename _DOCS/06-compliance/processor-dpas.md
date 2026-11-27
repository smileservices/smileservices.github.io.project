# Third-party processors and DPAs

| Processor | Service | Personal data | DPA / terms | Notes |
|---|---|---|---|---|
| Formspree | Contact form backend | Email + message | Confirm Formspree DPA / terms | Form id `mnqgorpj`; public endpoint |
| GitHub | GitHub Pages hosting | Request IP/UA | GitHub Data Protection Agreement | Static origin |
| Google | Google Fonts | Request IP/UA | Google Fonts terms | Loaded from `base_homepage.html` |

## Rules

- A new processor that receives personal data gets a row here and in the data
  inventory in the same change (guard G8).
- Reference the DPA location/date once confirmed; never paste contract secrets.

## Open questions

- [ ] Confirm and record the DPA/terms links and dates for Formspree and Google
  Fonts.
- [ ] Decide whether Google Fonts stays third-party or is self-hosted.
