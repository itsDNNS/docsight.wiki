# Contributing

Thanks for your interest in contributing to DOCSight! Please read this before submitting code.

For the full guide, see [CONTRIBUTING.md](https://github.com/itsDNNS/docsight/blob/main/CONTRIBUTING.md) in the repository.

## Before You Start

**Open an issue first** before working on any new feature or significant change. This lets us discuss the approach and make sure it fits the project direction. PRs without a prior issue may be closed.

Small bugfixes and typo corrections are fine without an issue.

## Guidelines

- One PR per feature/fix. Don't bundle unrelated changes.
- Keep changes focused and minimal.
- Add tests for new functionality.
- Maintain all 4 language translations (EN/DE/FR/ES) in `app/i18n/*.json`.
- Run the full test suite before submitting a PR.
- AI-generated bulk PRs without prior discussion will not be merged.

## Development Setup

```bash
git clone https://github.com/itsDNNS/docsight.git
cd docsight
pip install -r requirements.txt
pip install pytest
python -m pytest tests/ -v
```

## Docker Dev Environment

```bash
docker compose -f docker-compose.dev.yml up -d --build
```

Dev container runs on port **8766** (production uses 8765).

## Project Structure

```
app/
  main.py            — Entrypoint, polling loop, thread management
  web.py             — Flask routes and API endpoints
  analyzer.py        — DOCSIS channel health analysis
  fritzbox.py        — FritzBox data.lua API client
  config.py          — Configuration management (env + config.json)
  storage.py         — SQLite snapshot storage
  event_detector.py  — Signal anomaly detection
  mqtt_publisher.py  — MQTT Auto-Discovery for Home Assistant
  report.py          — Incident Report PDF generator (fpdf2)
  speedtest.py       — Speedtest Tracker API client
  thinkbroadband.py  — BQM integration
  i18n/              — Translation files (EN/DE/FR/ES JSON)
  fonts/             — Bundled DejaVu fonts for PDF generation
  templates/         — Jinja2 HTML templates
tests/               — pytest test suite (175+ tests)
```
