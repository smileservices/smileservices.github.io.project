# Security guards — living contract

These are enforceable rules, not aspirations. Review can and should point here.
A change violating a guard does not merge; changing a guard requires an ADR.

## Logging & secrets

- G1. **Never commit secrets** — tokens, SSH keys, Formspree account
  credentials, `.env`. Only public identifiers (e.g. the form URL) may appear in
  source.
- G2. Build logs and error output must not print credentials.
- G3. `.env` is local-only and gitignored; examples contain placeholders only.

## External scripts and data

- G4. Every third-party script/stylesheet loaded by the theme is documented in
  `02-architecture/infrastructure/hosting.md` and the threat model.
- G5. No personal data in URLs, analytics events, or client-side storage. There
  is no analytics configured; do not add one without a privacy decision.
- G6. Form fields send the minimum needed (email + message). Do not add hidden
  fields that collect extra personal data without a data-inventory entry.

## Data handling

- G7. Contact submissions are never stored in the repo or in client storage; they
  go only to Formspree.
- G8. Any new third-party processor that receives personal data gets an entry in
  `06-compliance/processor-dpas.md` and the data inventory in the same change.
- G9. Test/fixture content is synthetic; never paste real client or personal data
  into templates or commit messages.
- G10. Company/legal details (name, address, VAT) are treated as load-bearing;
  changes require owner confirmation.

## Boundaries

- G11. There are no admin/internal APIs. Do not add one to a static site.
- G12. Every outbound link the site presents is a deliberate choice; external
  links use `rel="noopener"` where opened in a new context.
- G13. Do not introduce a build step that executes untrusted code from content.
- G14. Publishing (`make github`) is done only by maintainers with deploy access;
  the `gh-pages` branch is the only deployment target.
- G15. One component owns a derivation (e.g. compiled CSS); do not re-implement it
  elsewhere.
- G16. The contact endpoint is public by design; do not treat it as an
  authorization boundary.
