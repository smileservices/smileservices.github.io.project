# 03-runtime

How the site builds and runs: environments, local development, configuration,
and secrets. There is no running application — "runtime" here means the build
toolchain and the origin that serves the output.

## Contents

| File | Covers |
|---|---|
| `local-dev.md` | Local build/serve loop, ports, toolchain |
| `environments.md` | local / production (GitHub Pages) differences and parity |
| `secrets.md` | Where credentials come from (spoiler: almost none in-repo) |

## Rules

- Record **deliberate differences** between local and production, and why.
- Every environment-specific pin (URL, branch, config file) is documented here or
  in the relevant component doc.
- No secret values in this folder — only paths, names, and access rules.
