# 02-architecture

How SmileServices.dev is built: the static publishing pipeline, the theme and
styling boundaries, the content sources, and the decisions that shape them.
This folder explains **why** the system has the shape it does.

There is no application server. The architecture is a **build pipeline**:
content + theme → Pelican → static output → GitHub Pages.

## Contents

| Path | Purpose |
|---|---|
| `services/` | One document per build component and its boundary |
| `infrastructure/` | Hosting, DNS, TLS, submodules, external services |
| `decisions/` | Numbered, immutable Architecture Decision Records (ADRs) |
| `spikes.md` | Register of open go/no-go questions and their outcomes |
| `spikes/` | Evidence files for spikes (payloads, measurements, notes) |
| `threat-model.md` | Assets, adversaries, threats, and mitigations |

## Components at a glance

```text
content/pages/  content/blog/        src/scss/
      │               │                 │
      └───────┬───────┘                 │ npm run css
              ▼                         ▼
          Pelican  ────────────►  themes/clean-blog/static/css/main.css
              │                         ▲
              └──────────┬──────────────┘
                         ▼
                    output/  (git submodule)
                         │  make github → ghp-import
                         ▼
                 gh-pages branch → GitHub Pages → smileservices.dev
```

## Rules

- **An accepted ADR is binding.** Never rewrite one; supersede it with a new ADR
  that references the old number.
- Every non-obvious boundary (who owns the templates, which repo owns the blog,
  which artifact is deployed) belongs in an ADR or a service doc, not only in
  code.
- A spike is a time-boxed question with a written outcome. "Resolved: PASS" or
  "Resolved: FAIL" plus evidence — never an open-ended investigation.
- Threat-model entries name the asset, the adversary, the attack, and the
  mitigation or accepted residual risk.

## Agent notes

- Prefer this folder over guessing when a change touches the build, the theme,
  the deployment path, or the submodules.
- If a change needs a new invariant (e.g. a new third-party script), write the
  ADR or record it in the threat model first.
