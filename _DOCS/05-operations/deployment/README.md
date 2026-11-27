# deployment

## Topology

| Environment | Host(s) | Purpose | Data |
|---|---|---|---|
| local | developer machine | build + preview | none |
| production | GitHub Pages (`gh-pages`) | real visitors | contact data transits Formspree |

## Environments

| Concern | local | production |
|---|---|---|
| Config source | `pelicanconf.py` | `publishconf.py` |
| Deploy | none | `make github` → `ghp-import` → `gh-pages` |
| Domain | `localhost:8000` | `https://smileservices.dev` (`output/CNAME`) |
| Access | any developer | maintainers with push to the deploy repo |
| Backups | n/a (git history is the backup) | n/a (git history) |

## Release procedure

1. Ensure submodules are current:
   `git submodule update --init --recursive`.
2. Build production output:
   `make publish`.
3. Spot-check `output/index.html`, `output/trustnet.html`, `output/blog/index.html`.
4. Publish:
   `make github` (runs `ghp-import -b gh-pages output/` and pushes).
5. Verify `https://smileservices.dev` serves the new build (hard refresh).

Rollback: see [`../runbooks/deploy.md`](../runbooks/deploy.md).

## Config / credential parity checklist

- [ ] `output/CNAME` = `smileservices.dev`.
- [ ] Contact forms point at the intended Formspree form id.
- [ ] `content/blog` submodule initialized at the intended commit.
- [ ] `SITEURL`/`RELATIVE_URLS` unchanged unless deliberately changed.
- [ ] `make publish` succeeded locally before pushing.

## Open questions

- [ ] Is `make github` from a developer machine the approved release path, or
  should GitHub Actions own it? (see SPIKE `SP-02`)
