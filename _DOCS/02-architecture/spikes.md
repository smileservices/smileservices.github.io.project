# Spikes — open go/no-go questions

A spike is a time-boxed investigation that answers one question with evidence.
The question and its outcome live here; the evidence lives in `spikes/`.

## Register

| ID | Question | Status | Outcome | Evidence |
|---|---|---|---|---|
| `SP-01` | Can the site's pinned toolchain (Pelican 4.2 + `node-sass@^5`) build the SCSS on a current Node (24) / Python (3.10)? | `open` | — | `spikes/SP-01.md` |
| `SP-02` | Is the `output/` submodule + `ghp-import` still the intended deploy path, or should CI publish directly? | `open` | — | `spikes/SP-02.md` |

Status: `open` · `pass` · `fail` · `partial`.

## Rules

- One question per spike. If you need two, create two.
- Write the outcome even when it is negative; a failed spike is a result.
- Link every spike from `07-open_questions/index.md` while it is open.
- Spike code is throwaway and lives outside production packages; evidence
  (payloads, measurements, traces) is committed under `spikes/`.

## Open questions

- [ ] Resolve `SP-01` before making SCSS changes on a modern Node runtime.
- [ ] Resolve `SP-02` before changing the release process.
