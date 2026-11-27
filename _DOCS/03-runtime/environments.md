# Environments

| Environment | Purpose | Data | Access |
|---|---|---|---|
| local | authoring + build preview | none (static) | any developer |
| production | real visitors at `https://smileservices.dev` | none stored; contact data transits Formspree | maintainers with deploy access |

There is no staging environment; production is the static `gh-pages` branch.

## Per-environment configuration

| Concern | local | production |
|---|---|---|
| Settings file | `pelicanconf.py` | `publishconf.py` |
| Site URL | empty / relative | `SITEURL` empty, `RELATIVE_URLS = False` (see open question) |
| Output target | `output/` | `output/` → `gh-pages` |
| Feeds | disabled | `FEED_ALL_ATOM`, `CATEGORY_FEED_ATOM` enabled |
| Output cleanup | kept | `DELETE_OUTPUT_DIRECTORY = True` |
| Analytics | none | none configured |
| Hosting | `pelican --listen` | GitHub Pages |

## Parity checklist

Check on every release:

- [ ] `make publish` succeeds with `publishconf.py`.
- [ ] `output/CNAME` still contains `smileservices.dev`.
- [ ] `content/blog` submodule is initialized and at the intended commit.
- [ ] Contact forms still POST to the intended Formspree form id.
- [ ] The deployed `gh-pages` matches the local `output/` (no drift).

## Promotion

There is a single `local → production` step. The same build (static files) is
deployed; nothing is rebuilt server-side. Any config difference must be listed in
this file.

## Open questions

- [ ] `publishconf.py` sets `SITEURL = ''` and `RELATIVE_URLS = False`; confirm
  this is correct for `https://smileservices.dev` rather than a
  `SITEURL = 'https://smileservices.dev'` absolute setup. (blocker for correct
  canonical/absolute URLs)
