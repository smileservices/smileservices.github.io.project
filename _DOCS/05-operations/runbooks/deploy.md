# Runbook — deploy and rollback

Written for a tired human. Exact commands, expected output, stop condition.

## Preconditions

- You have push access to the deploy repository
  (`smileservices/smileservices.github.io`) and to `gh-pages`.
- Your checkout has submodules initialized.

```sh
git submodule update --init --recursive
```

**Stop if:** `content/blog` or `output` fail to initialize — fix submodule access
before continuing.

## Deploy

```sh
# 1. Build production output
make publish
```

**Expected:** Pelican exits 0 and `output/index.html` is newer than before.

```sh
# 2. Sanity-check the build
ls output/index.html output/trustnet.html output/blog/index.html
```

**Stop if:** any expected file is missing or the build errored.

```sh
# 3. Publish
make github
```

**Expected:** `ghp-import` writes `gh-pages` and `git push origin gh-pages`
succeeds.

```sh
# 4. Verify the origin
curl -sI https://smileservices.dev | head -1     # expect HTTP/2 200
```

**Stop if:** the origin still serves the old content after a few minutes — check
the `gh-pages` branch and GitHub Pages build status before retrying.

## Rollback

```sh
git -C output fetch origin gh-pages

# Pick the previous good commit on gh-pages:
git -C output log --oneline origin/gh-pages | head

# Reset the deploy branch to the previous good commit (example):
git -C output checkout gh-pages
git -C output reset --hard <good-commit>
git -C output push --force origin gh-pages
```

**Expected:** GitHub Pages redeploys the previous commit; `curl -sI
https://smileservices.dev` returns `200` and the previous content is visible.

**Stop condition:** If force-push is not permitted or the previous commit is not
identifiable, do **not** guess — restore by rebuilding the source at the last
known-good tag/commit and re-running `make publish && make github`.

## After the incident

- Add an entry to `_DOCS/04-development/log.md`.
- If behaviour must change, add a bug to `_DOCS/04-development/bugs.md`.
