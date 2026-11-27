# Hosting infrastructure

## Origin

| Item | Value |
|---|---|
| Provider | GitHub Pages |
| Domain | `smileservices.dev` (`output/CNAME`) |
| Branch | `gh-pages` |
| Source repo (deployed) | `smileservices/smileservices.github.io` (the `output/` submodule) |
| Source repo (this) | `smileservices/smileservices.github.io.project` |
| TLS | Provided by GitHub Pages for the custom domain |

## Deployment path

```text
source (this repo)
  └─ make publish → output/ (submodule working tree)
       └─ make github → ghp-import -b gh-pages → push origin gh-pages
            └─ GitHub Pages serves smileservices.dev
```

## External dependencies

| Dependency | Used by | Purpose | Data sent |
|---|---|---|---|
| GitHub Pages | hosting | Serve the site + TLS | Public requests only |
| Google Fonts | `base_homepage.html` | `Roboto Mono` webfont | Visitor IP/browser (third party) |
| Formspree | contact modals | Receive + forward submissions | Email + message (personal data) |

## Isolation / access

- **Publishing** requires push access to the deployed repo (`gh-pages`) and the
  ability to update the `output` submodule pointer.
- **No application credentials** exist in this repo. The Formspree endpoint is a
  public form URL, not a secret; its account credentials live outside the repo.
- **Content blog** is a separate repository pinned by submodule commit.

## Open questions

- [ ] Is the Google Fonts request acceptable under the privacy posture (it sends
  visitor IPs to Google), or should fonts be self-hosted? (non-blocker, but a
  compliance decision)
- [ ] Are GitHub Pages deployment protections / required approvals configured for
  `gh-pages`? (non-blocker)

## Changelog

| Date | Version | Change |
| --- | --- | --- |
| 2026-11-27 | 0.1.0 | Initial draft. |
