# infrastructure

Documents for the supporting systems: hosting, DNS/TLS, submodules, and
third-party services. There is no database, cache, queue, or object storage of
our own — the site is static.

## Files

| File | Covers |
|---|---|
| [`hosting.md`](hosting.md) | GitHub Pages, custom domain, TLS, `gh-pages` flow |
| [`../services/content-sources.md`](../services/content-sources.md) | Git submodules and content repositories |

## Rules

- State the **isolation model** explicitly: which repository owns which
  artifact, and which credentials can reach it.
- Any new third-party service that receives data needs an entry in
  [`../../06-compliance/`](../../06-compliance/) in the same change.
- Record the decision that selected a technology as an ADR; this folder holds the
  operational detail.
- No secret values here — only names, paths, and access rules.
