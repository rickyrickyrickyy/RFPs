# AGENTS.md

## Cursor Cloud specific instructions

This is a **static HTML documentation site** (no build step, no Node.js, no Docker). The only runtime dependency beyond a browser is Python 3 with pip packages for the optional i18n tooling.

### Serving the site locally

```bash
python3 -m http.server 8000        # from repo root, then open http://localhost:8000
```

No build or compile step is required — the HTML/CSS is served directly.

### i18n / translation tooling

The `zh/` (Chinese) and `pt/` (Portuguese) mirrors are generated from English HTML by `tools/build_i18n.py`. Dependencies are listed in `tools/requirements-i18n.txt`. Quick-test mode (structure only, no translation API calls):

```bash
python3 tools/build_i18n.py --no-translate --limit 2
```

Full regeneration (requires Argos models or internet for Google/MyMemory):

```bash
python3 tools/install_argos_models.py   # one-time: download offline models
python3 tools/build_i18n.py
```

### Linting / testing

There is no linter, test framework, or CI configured. Validation is manual: serve the site and verify pages render correctly in a browser. The i18n build script's `--no-translate --limit N` mode serves as a quick smoke test for the Python tooling.

### Key gotchas

- Running `build_i18n.py` modifies HTML files in-place (adds `<link>` to `assets/site.css`, injects language bar, sets `<html lang="...">`). Reset with `git checkout -- .` if you only wanted to test.
- Argos Translate model download (`install_argos_models.py`) can be slow on first run (~500 MB). The `--no-translate` flag avoids this entirely.
- The Cursor rules (`.cursor/rules/`) reference an AI persona called **Marceline** with persistent memory in `memory/`. These are not runtime dependencies.
