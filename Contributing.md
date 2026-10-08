# Contributing

Thanks for your interest in contributing to DOCSight! The authoritative guide is [CONTRIBUTING.md](https://github.com/itsDNNS/docsight/blob/main/CONTRIBUTING.md) in the repository; this page summarizes it and links the technical pages in this Wiki.

## Before You Start

**Open an issue or start an [Ideas discussion](https://github.com/itsDNNS/docsight/discussions/categories/ideas) first** before working on any new feature or significant change. This lets us discuss the approach and make sure it fits the project architecture. PRs without prior discussion may be closed.

Small bugfixes and typo corrections are fine without an issue.

## Guidelines

- One PR per feature/fix. Don't bundle unrelated changes.
- Keep changes focused and minimal.
- Follow the pipeline architecture; new functionality integrates into the existing data flow.
- Add tests for new functionality.
- When changing core UI strings, update all 24 core language files in `app/i18n/` and run `python scripts/i18n_check.py --validate`. On `main`, every built-in module with strings also ships all 24 languages, so a changed module string needs its `en.json` and every language file of that module; community modules can rely on the English fallback. See [Translating](Translating).
- Templates keep styling in the stylesheets and behavior in the scripts (`main`): no inline `on…=` handlers (use the delegated `data-action` attributes documented in `app/static/js/actions.js`), no inline styles except CSS custom properties, and only theme tokens that are defined. Buttons, form fields, toggles, cards, badges, segmented controls, data tables, dialogs, toasts, and the save bar are defined once in `app/static/css/components.css`. Tests enforce these rules.
- Run the Python and JavaScript test suites before submitting a PR.
- AI-generated bulk PRs without prior discussion will not be merged.

## Development Setup

```bash
git clone https://github.com/itsDNNS/docsight.git
cd docsight
python -m pip install --require-hashes -r requirements.txt
python -m pip install --require-hashes -r requirements-test.txt
python -m pytest tests/ -n auto --ignore=tests/e2e -m "not wiki"
npm ci
npm test
```

Run the app locally with `python -m app.main` and open `http://localhost:8765`. Browser end-to-end tests, the mobile quality gate, fixtures, the Wiki documentation checks, and the dashboard trend benchmark are described in [Developer Testing](Developer-Testing).

## Docker Dev Environment

```bash
docker compose -f docker-compose.dev.yml up -d --build
```

The dev container runs in demo mode on port **8767** (`http://localhost:8767`); production uses port 8765.

## Architecture

DOCSight uses a modular, collector-based architecture: collectors feed the analyzer and storage, and the Flask web layer presents the results. Apps are constructed with `app.app_factory.create_app()`, and internal code uses `current_runtime()`. See [Architecture](Architecture) for the collector pattern, driver format profiles, the module registration contract, storage, and the web layer.

- New data sources implement the `Collector` base class, preferably as a [module](Modules).
- New modem types implement the `ModemDriver` base class; see [Adding Modem Support](Adding-Modem-Support).
- Collectors run in parallel threads; protect shared state with locks.

## Project Structure

```
app/
  app_factory.py     - Deterministic Flask application construction
  registration.py    - Registration planning, collision checks, and application
  main.py            - Entrypoint, ThreadPoolExecutor polling loop
  runtime.py         - Per-application runtime state and locks
  web.py / web_auth.py / web_locale.py - HTTP adapter, auth policy, request language
  analyzer.py        - DOCSIS channel health analysis
  line_status.py / channel_matrix.py - Home line status and Channels status matrix
  event_detector.py  - Signal anomaly detection
  config.py          - Configuration management (env + config.json)
  storage/           - SQLite storage, WAL mode, migrations
  collectors/        - Core collectors (modem, demo, segment utilization) and discovery
  drivers/           - Modem drivers and pure format profiles (drivers/formats/)
  modules/           - Built-in modules (backup, bnetz, bqm, connection_monitor, evidence, journal, ...)
  blueprints/        - Flask blueprints (config, polling, data, analysis, events, ...)
  i18n/              - Core translations (24 languages)
  static/, templates/ - Frontend assets and Jinja2 templates
tests/               - pytest, Node, and Playwright test suites
scripts/             - Developer scripts (i18n check, E2E shards, benchmark)
docker-compose.yml     - Production Docker setup
docker-compose.dev.yml - Development Docker setup
```

## Building Modules

If your feature is independent from core DOCSIS monitoring, building it as a module is the preferred approach:

- **[Module System Overview](Modules)** — how modules work, managing installed modules, driver modules
- **[Themes](Themes)** — theme package format
- **[Community Module Registry](https://github.com/itsDNNS/docsight-modules)** — starter template, manifest reference, contribution types, testing, and submission process
- Study the [built-in modules](https://github.com/itsDNNS/docsight/tree/main/app/modules) for real-world examples

Browser code in modules must pass every app-owned URL through `docsightUrl(path)` so DOCSight keeps working below a [reverse-proxy path prefix](Reverse-Proxy#path-prefixes). The full module and browser URL contracts are in CONTRIBUTING.md.

## Documentation

User and developer documentation lives in this Wiki. The repository keeps only its core documents: README, the security, support, contributing, code of conduct, code signing, and trademark policies, the data contract, the pull request template, and the Windows packaging notes. When a change affects behavior, update the matching Wiki page and mark unreleased behavior as **Main branch (`latest`)** until it ships in a tagged release.
