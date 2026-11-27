# Secrets

Where credentials come from and who may use them. **Never record a secret value
in this file or anywhere in the repo.**

The static site itself requires **no runtime secrets**. Credentials exist only
for the humans/tools that publish.

## Sources

| Environment | Source | Notes |
|---|---|---|
| local build | none | Building the site needs no credentials |
| publish (`make github`) | developer's Git/SSH credentials | Push access to `gh-pages` |
| Formspree | Formspree account credentials | Stored outside the repo |
| GitHub Pages | GitHub account/org settings | 2FA required |

## Inventory

| Secret | Purpose | Read by | Rotation |
|---|---|---|---|
| Git/SSH key or token | Push to `gh-pages` / submodules | maintainer tooling | per organization policy |
| Formspree account login | Manage form + notifications | agency owner | per policy |
| (none) | — | — | — |

## Rules

- Never commit `.env`, tokens, or SSH keys. `.gitignore` excludes `*.env`.
- The Formspree form URL (`https://formspree.io/mnqgorpj`) is **not** a secret;
  it is public in the HTML by design.
- Publishing credentials are least-privilege: only what is needed to push the
  deploy branch.
- Test/staging credentials do not exist (there is no staging).
