# Local development

The runnable stack is the Pelican build on the developer machine. There is no
container stack, database, or proxy.

## Toolchain

| Tool | Version in repo | Notes |
|---|---|---|
| Python | 3.10 (observed) | `requirements.txt` pins Pelican 4.2 |
| Pelican | 4.2.0 | `pip install -r requirements.txt` |
| Node | 24 (observed) | Only needed for the SCSS step |
| npm | 11 (observed) | `node-sass@^5` may not build on Node 24 — see SP-01 |
| ghp-import | 2.x | Only needed to publish |

## Startup

```sh
# 1. Python deps
python3 -m pip install -r requirements.txt

# 2. Submodules (blog content + published output)
git submodule update --init --recursive

# 3. Build and serve (http://127.0.0.1:8000)
make html
make serve
```

Alternative live-reload loop:

```sh
make devserver      # pelican -lr, regenerate on change
```

## Styling loop

```sh
npm install
npm run css         # src/scss → themes/clean-blog/static/css/main.css
make html           # rebuild so output/ picks up the CSS
```

`./reload_css.sh` chains `npm run css && make html && pelican --listen`.

## Ports

| Service | Port | Notes |
|---|---|---|
| Pelican dev server | 8000 | `make serve` / `--listen` |

## Deliberate differences from production

- Plain HTTP on `localhost` instead of HTTPS on the custom domain.
- `pelicanconf.py` instead of `publishconf.py` (feeds off, output deletion off).
- Data is none in both; there is no local dataset.
- The CSS step runs locally; production consumes the committed `main.css`.

## Open questions

- [ ] Provide a pinned virtualenv/`requirements` that works on current Python so
  contributors do not fight the 2020 pins. (non-blocker)
