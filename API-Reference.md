# API Reference

DOCSight exposes a REST-style API for the web UI, external clients, and automation.

Most endpoints live under `/api/*` and return JSON. A few endpoints return binary data such as PNG images, PDF reports, or backup archives.

## Authentication

When an admin password is set, almost all API endpoints require authentication.

Two auth modes are supported:

- **Session auth** via `/login` for browser clients
- **Bearer token auth** via `Authorization: Bearer dsk_...` for programmatic access

Bearer tokens are meant for integrations and only work on `/api/` routes. Pages such as the dashboard and Settings need a session. A token can read from `/api/` routes, and it can change data only on these routes:

- `POST /api/poll` and `POST /api/speedtest/run`
- `POST /api/events/<id>/acknowledge`, `/api/events/acknowledge`, `/api/events/unacknowledge` and `/api/events/acknowledge-all`
- `POST /api/journal`, `PUT /api/journal/<id>` and `POST /api/journal/unassign`
- `POST /api/incidents`, `PUT /api/incidents/<id>`, `POST /api/incidents/<id>/extend` and `POST /api/incidents/<id>/assign`
- `POST /api/connection-monitor/pinned-days`
- `POST /api/bqm/fetch-now`

Every other write needs a session and answers `403` with `{"error": "Session authentication required"}` to a token. Routes marked **Session only** below refuse tokens even for reading.

### Without an admin password

An instance without a password (`AUTH_DISABLED=true`, demo mode, the Windows desktop app) needs no sign-in. A write (`POST`, `PUT`, `DELETE`) that does not come from a browser page on HTTPS or this computer must then carry `X-DOCSight-Request: 1` or `Authorization: Bearer dsk_...`; otherwise DOCSight answers `403`. This keeps other websites from changing DOCSight through your browser. Reading needs neither.

```bash
curl -X POST -H "X-DOCSight-Request: 1" http://docsight.local:8765/api/poll
```

### Exceptions

- `GET /health` does not require auth
- `GET /metrics` has its own optional token check, see [Prometheus Metrics](Prometheus-Metrics)

## Timestamps

- Stored timestamps are UTC ISO format with `Z` suffix, for example `2026-03-10T14:30:00Z`
- Date-only fields use `YYYY-MM-DD`
- Many read endpoints (for example events, trends, channel history, and the channel status matrix) convert timestamps to the configured timezone and return local time **without** `Z`, for example `2026-03-10T15:30:00`. Treat a timestamp without `Z` as local time in the configured timezone, and one with `Z` as UTC.

## Response Format

There is **no single universal envelope** for all endpoints.

Current patterns include:

- raw objects, for example `/api/device`
- raw arrays, for example `/api/trends`
- success/error JSON objects, for example `/api/config`
- binary responses, for example `/api/report`, `/api/bqm/image/<date>`, `/api/backup`

Always inspect the endpoint-specific response shape below.

## Health and Status

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | No | Basic health check with app status, DOCSIS health, and version |
| GET | `/metrics` | No (optional token with `METRICS_REQUIRE_TOKEN`) | Prometheus metrics, see [Prometheus Metrics](Prometheus-Metrics) |
| GET | `/api/device` | Yes | Detected modem/router information |
| GET | `/api/connection` | Yes | ISP name, connection type, and detected provisioned speeds |
| GET | `/api/collectors/status` | Yes | Collector health, failure counts, and next poll timing |

## Configuration and Admin

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/config` | Yes | Save configuration values |
| POST | `/api/test-modem` | Yes | Test modem connection with submitted credentials. On failure, it returns `success: false`, a generic `error`, a `reason` (`unreachable`, `auth`, or `unexpected`), and a Wiki `help_url` |
| POST | `/api/test-fritz` | Yes | Deprecated alias for `/api/test-modem` |
| POST | `/api/setup/detect-modem` | Yes | Opt-in modem search at four fixed local addresses; returns `devices` with `host`, `url`, and suggested driver keys. Takes no input |
| POST | `/api/test-mqtt` | Yes | Test MQTT broker connection and wait for the broker to accept the login; uses TLS on port 8883 like the publisher |
| POST | `/api/notifications/test` | Yes | Send a test notification to configured channels |
| GET | `/api/notifications/pwa/status` | Yes | Web Push configuration state, public key, and subscription count |
| POST | `/api/notifications/pwa/subscribe` | Yes | Store this browser's push subscription |
| POST | `/api/notifications/pwa/unsubscribe` | Yes | Remove this browser's push subscription |
| POST | `/api/demo/start` | Session only | Start the populated local demo on an unconfigured instance (first-run page) |
| POST | `/api/demo/migrate` | Yes | Convert a demo instance to live mode while keeping user data |

## Core Data and Analysis

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/poll` | Yes | Trigger an immediate modem poll |
| GET | `/api/snapshots` | Yes | List available snapshot timestamps |
| GET | `/api/snapshots/<timestamp>` | Yes | Stored snapshot, without the raw modem payload |
| GET | `/api/snapshots/at?time=<YYYY-MM-DDTHH:MM[:SS]>&step=-1\|0\|1` | Yes | Snapshot nearest to a wall-clock time in the configured zone, or the one before/after it, with the previous snapshot's uncorrectable counter |
| GET | `/api/trends?range=1h\|6h\|1d\|2d\|3d\|7d\|30d\|90d` | Yes | Rolling trend data (default `1d`). Legacy `range=day\|week\|month&date=YYYY-MM-DD` remains supported for anchored views. Optional `end=YYYY-MM-DDTHH:MM[:SS]` (wall-clock time in the configured zone) ends the window in the past; an end that is not in the past means now |
| GET | `/api/trends/signal?range=1d` | Yes | Compact rolling signal series (`timestamp`, `ds_power_avg`, `us_power_avg`, `ds_snr_avg`) for the Home trend chart |
| GET | `/api/channels` | Yes | Current downstream/upstream channels plus aggregated summary |
| GET | `/api/thresholds` | Yes | Active threshold profile used for analysis |
| GET | `/api/gaming-score` | Yes | Gaming Quality Index `enabled`, `score`, `grade`, `has_speedtest`, `components` (score, measured value, unit), and `raw` values; `null` score without a complete Speedtest result |
| GET | `/api/channel-history?selector=<selector>&direction=ds\|us&range=1d` | Yes | Time series for a single channel. Legacy `channel_id=<id>` and `days=N` remain supported |
| GET | `/api/channel-compare?selectors=<a>,<b>&direction=ds\|us&range=7d` | Yes | Overlay history for up to 64 channels. Legacy `channels=1,2,3` and `days=N` remain supported |
| GET | `/api/channel-status?range=1d` | Yes | Channel status matrix: 48 cells per current channel with the worst rating per interval. Alternatively `start=` and optional `end=` in local time, at most 366 days |
| GET | `/api/correlation?hours=24&sources=modem,speedtest,events,capture` | Yes | Unified cross-source correlation timeline. `hours` 1–2160; `sources` from `modem`, `speedtest`, `events`, `bnetz`, `capture`, `segment` (default all). Optional `end` as for `/api/trends` |
| GET | `/api/export?mode=full\|update` | Yes | AI/LLM-oriented markdown export of current state and context. Browser UI handles preview, scope notes, and local redaction before copy/download |

## Before/After Comparison

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/comparison?from_a=...&to_a=...&from_b=...&to_b=...` | Yes | Compare two explicit time windows with period summaries, deltas, health distribution, and time series |

### Comparison Response

Returns an object with:

- `period_a`
- `period_b`
- `delta`

Each period includes:

- `from`
- `to`
- `snapshots`
- `avg`
- `total`
- `health_distribution`
- `timeseries`

## Modulation Performance

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/modulation/distribution?direction=us\|ds&days=7` | Yes | Distribution and health trend by modulation/protocol group |
| GET | `/api/modulation/intraday?direction=us\|ds&date=YYYY-MM-DD` | Yes | Intraday per-channel modulation timeline |
| GET | `/api/modulation/trend?direction=us\|ds&days=7` | Yes | Legacy modulation trend endpoint |

## Events

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/events?limit=200&offset=0` | Yes | Event list, newest first; `limit` 1 to 1000. Filters: `severity`, `event_type`, `event_prefix` (for example `device_`, matched literally), `acknowledged=0\|1`, `exclude_operational=true`. Returns `events` and `unacknowledged_count`, which follows the `event_type` filter |
| GET | `/api/events/export.csv` | Yes | Streamed CSV of every event matching the same filters, newest first. `limit` and `offset` do not apply |
| GET | `/api/events/count` | Yes | Count of unacknowledged events. `scope=attention` counts only unacknowledged warning and critical events of the last 24 hours |
| POST | `/api/events/<id>/acknowledge` | Yes | Acknowledge a single event |
| POST | `/api/events/acknowledge` | Yes | Acknowledge a list of events, body `{"ids": [1, 2, 3]}` with 1 to 1,000 ids |
| POST | `/api/events/acknowledge-all` | Yes | Acknowledge all events |
| POST | `/api/events/unacknowledge` | Yes | Mark a list of events as unacknowledged again (Undo), body `{"ids": [1, 2, 3]}` with 1 to 1,000 ids |

## Evidence Journey

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/evidence/checklist?incident_id=N` or `?from=...&to=...` | Yes | Evidence checklist for a case or time window; see [Evidence Journey](Features-Evidence-Journey) |

## Speedtest

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/speedtest` | Yes | List speedtest results with quality classification |
| GET | `/api/speedtest/<id>` | Yes | Detail view for one result |
| GET | `/api/speedtest/<id>/signal` | Yes | Closest modem snapshot for a result |
| POST | `/api/speedtest/run` | Yes | Trigger a Speedtest Tracker run |
| DELETE | `/api/speedtest/cache` | Yes | Clear cached Speedtest Tracker data |
| POST | `/api/test-speedtest` | Yes | Test Speedtest Tracker connectivity |

## Journal and Incidents

### Journal Entries

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/journal?limit=1000&search=...&incident_id=N` | Yes | List journal entries |
| POST | `/api/journal` | Yes | Create a journal entry |
| GET | `/api/journal/<id>` | Yes | Get a single entry with attachments |
| PUT | `/api/journal/<id>` | Yes | Update an entry |
| DELETE | `/api/journal/<id>` | Yes | Delete an entry |
| POST | `/api/journal/<id>/attachments` | Yes | Upload an attachment |
| GET | `/api/attachments/<id>` | Yes | Download an attachment |
| DELETE | `/api/attachments/<id>` | Yes | Delete an attachment |
| GET | `/api/journal/export?format=csv\|json\|markdown` | Yes | Export journal entries |
| GET | `/api/journal/icon-keywords` | Yes | Keywords for automatic entry icons per category, in the UI language plus English and German |

### Journal Import and Bulk Actions

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/journal/import/preview` | Yes | Upload Excel/CSV and preview parsed rows, including skipped rows and validation metadata |
| POST | `/api/journal/import/confirm` | Yes | Confirm import of selected rows that are ready to import |
| DELETE | `/api/journal/batch` | Yes | Batch delete journal entries |
| POST | `/api/journal/unassign` | Yes | Remove incident assignments from entries |

### Incident Containers

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/incidents?status=open` | Yes | List incidents |
| POST | `/api/incidents` | Yes | Create an incident |
| GET | `/api/incidents/<id>` | Yes | Get a single incident |
| PUT | `/api/incidents/<id>` | Yes | Update an incident |
| DELETE | `/api/incidents/<id>` | Yes | Delete an incident |
| POST | `/api/incidents/<id>/assign` | Yes | Assign journal entries to an incident |
| POST | `/api/incidents/<id>/extend` | Yes | Grow an incident's window to cover `{"start_date", "end_date"}` (YYYY-MM-DD); never shrinks it, open-ended windows stay open |
| GET | `/api/incidents/<id>/timeline` | Yes | Combined incident timeline including journal, correlation, and BNetzA data |
| GET | `/api/incidents/<id>/report` | Yes | Generate an incident-specific PDF report |

## Reports and Complaint Generation

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/report?days=7` | Yes | Generate a PDF evidence package for the selected rolling period |
| GET | `/api/complaint?days=7` | Yes | Generate ISP complaint letter text |

Both endpoints also accept an exact timezone-aware report window with paired `from` and `to` parameters, for example `/api/report?from=2026-06-10T18:00:00Z&to=2026-06-10T23:00:00Z`. Use either `days` or `from`/`to`, never both. Exact windows are normalized to UTC and limited to 90 days.

### Comparison-Aware Report Parameters

Both `/api/report` and `/api/complaint` can include active before/after comparison data with:

- `comparison_from_a`
- `comparison_to_a`
- `comparison_from_b`
- `comparison_to_b`

### Complaint Parameters

| Parameter | Type | Description |
|---|---|---|
| `days` | int | Report period, clamped to 1-90 |
| `from` | ISO-8601 timestamp | Exact report-window start; requires `to` and a timezone |
| `to` | ISO-8601 timestamp | Exact report-window end; requires `from` and a timezone |
| `lang` | string | Language code |
| `name` | string | Customer name |
| `number` | string | Customer or contract number |
| `address` | string | Customer address |
| `include_bnetz` | boolean | Include the most relevant BNetzA campaign from the period |
| `bnetz_id` | int | Force a specific BNetzA campaign |

`/api/complaint` returns JSON with at least:

- `text`
- `lang`
- `window.from`
- `window.to`

## German TKG Compensation

These authenticated module endpoints manage local claim drafts and the calculation described in [German TKG Compensation](Features-TKG-Compensation).

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/de-tkg/context` | Session only | Return optional-module capabilities, configured local date, and available customer defaults; no outage discovery |
| GET | `/api/de-tkg/claims` | Session only | List local German TKG claim drafts |
| POST | `/api/de-tkg/claims` | Session only | Create a local claim draft |
| GET | `/api/de-tkg/claims/<id>` | Session only | Read one claim draft |
| PUT | `/api/de-tkg/claims/<id>` | Session only | Update facts, letter text, or status; fact changes invalidate derived output |
| DELETE | `/api/de-tkg/claims/<id>` | Session only | Explicitly delete a claim draft |
| POST | `/api/de-tkg/claims/<id>/calculate` | Session only | Calculate confirmed complete-outage days and missed appointments with the stored rules version |
| GET | `/api/de-tkg/claims/<id>/letter` | Session only | Retrieve the current generated letter; add `?download=1` to download it as `.txt` |
| POST | `/api/de-tkg/claims/<id>/letter` | Session only | Generate or update the editable German provider letter |

The four-step assistant uses manually entered facts, confirmed days and details, a calculation, and letter editing with copy or `.txt` export. The core flow remains available without optional supporting modules. Customer defaults are empty when Reports is disabled or demo mode is active.

The API still accepts `draft` and `completed` status values, although the assistant has no completion control or separate completed step. Generate a current letter before setting `completed`.

## BNetzA Measurements

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/bnetz/upload` | Yes | Upload a BNetzA PDF or CSV |
| GET | `/api/bnetz/measurements` | Yes | List uploaded campaigns and parsed results |
| GET | `/api/bnetz/pdf/<id>` | Yes | Download the original uploaded PDF |
| DELETE | `/api/bnetz/<id>` | Yes | Delete a measurement campaign |

## BQM Integration

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/bqm/dates` | Yes | List dates with archived BQM graphs |
| GET | `/api/bqm/image/<date>` | Yes | Return archived BQM image as PNG |
| GET | `/api/bqm/live` | Yes | Return live or cached BQM PNG with source headers |
| GET | `/api/bqm/data/<date>` | Yes | Parsed BQM CSV data for one date |
| GET | `/api/bqm/data/range` | Yes | Parsed BQM CSV data for a date range |
| GET | `/api/bqm/data/dates` | Yes | Dates with parsed BQM CSV data |
| POST | `/api/bqm/import-csv` | Yes | Import BQM CSV data |
| POST | `/api/bqm/import` | Yes | Bulk-import dated BQM PNG/JPEG images after UI preview/validation |
| DELETE | `/api/bqm/images` | Yes | Delete one, many, or all BQM images |

### BQM Delete Modes

`DELETE /api/bqm/images` accepts one of:

- `{"date": "YYYY-MM-DD"}`
- `{"start": "YYYY-MM-DD", "end": "YYYY-MM-DD"}`
- `{"all": true, "confirm": "DELETE_ALL"}`

## Smokeping

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/smokeping/targets` | Yes | List configured Smokeping targets |
| GET | `/api/smokeping/graph/<target>/<timespan>` | Yes | Proxy Smokeping graph as PNG |

## Weather

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/weather?count=2000` | Yes | Weather history, newest first |
| GET | `/api/weather/current` | Yes | Latest weather reading |
| GET | `/api/weather/range?start=...&end=...` | Yes | Weather data for a time range |

## FRITZ!Box Segment Utilization

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/fritzbox/segment-utilization?range=24h\|7d\|30d\|all` | Yes | Stored FRITZ!Box cable segment utilization samples, latest value, and stats |
| GET | `/api/fritzbox/segment-utilization/range?start=...&end=...` | Yes | Segment utilization data for a custom time window |
| GET | `/api/fritzbox/segment-utilization/events?range=7d&threshold=80&min_minutes=3` | Yes | Detected segment saturation events |

These endpoints are only meaningful for FRITZ!Box cable devices.

## Modules and Themes

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/modules` | Yes | List discovered modules and status |
| POST | `/api/modules/<module_id>/enable` | Yes | Enable a module; restart required except for themes |
| POST | `/api/modules/<module_id>/disable` | Yes | Disable a module; restart required except for themes |
| POST | `/api/modules/batch` | Yes | Apply pending module toggles from the Settings form |
| GET | `/api/themes` | Yes | List installed theme modules including theme data |
| GET | `/api/themes/registry` | Yes | List available remote themes not yet installed |
| POST | `/api/themes/install` | Session only | Install a theme by `id`; the download address comes from the registry entry |
| GET | `/api/modules/registry` | Yes | List installable community modules |
| POST | `/api/modules/install` | Session only | Install a module by `id`; the download address comes from the registry entry |
| POST | `/api/modules/update` | Session only | Replace an installed module with the newer version the registry lists |
| POST | `/api/modules/uninstall` | Session only | Uninstall an installed module |

## Backup and Restore

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/backup` | Session only | Create and download a `.tar.gz` backup |
| POST | `/api/backup/scheduled` | Session only | Create a backup in the configured backup directory |
| GET | `/api/backup/list` | Session only | List stored backups |
| DELETE | `/api/backup/<filename>` | Session only | Delete a backup file |
| POST | `/api/restore/validate` | Session only | Validate a backup archive before restore |
| POST | `/api/restore` | Session only | Restore a backup archive |
| GET | `/api/browse?path=/backup` | Session only | Browse server-side directories for backup path selection |

## Connection Monitor

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/connection-monitor/targets` | Yes | List all configured targets |
| POST | `/api/connection-monitor/targets` | Yes | Create a target (`label` required, `host` optional) |
| PUT | `/api/connection-monitor/targets/<id>` | Yes | Update target fields (auto-enables when host is set) |
| DELETE | `/api/connection-monitor/targets/<id>` | Yes | Delete a target and its samples |
| GET | `/api/connection-monitor/samples/<id>` | Yes | Get samples with envelope format (`start`, `end`, `limit`, `resolution` params) |
| GET | `/api/connection-monitor/stats` | Yes | Per-target range statistics (`start`, `end` params) with avg/min/max/P95 latency, packet loss, and sample count |
| GET | `/api/connection-monitor/summary` | Yes | Summary stats (avg latency, packet loss) for all targets |
| GET | `/api/connection-monitor/outages/<id>` | Yes | Derived outages from consecutive timeouts (`start`, `end`, `threshold` params) |
| GET | `/api/connection-monitor/export/<id>` | Yes | CSV or raw ping log export (`start`, `end`, `resolution`, `format` params) |
| GET | `/api/connection-monitor/capability` | Yes | Current probe method (`icmp` or `tcp`) and reason |
| POST | `/api/connection-monitor/traceroute/<id>` | Yes | Run traceroute for a target |
| GET | `/api/connection-monitor/traces/<id>` | Yes | List traceroute runs for a target |
| GET | `/api/connection-monitor/trace/<id>` | Yes | Fetch one traceroute result |
| GET | `/api/connection-monitor/pinned-days` | Yes | List all pinned days with UTC epoch ranges |
| POST | `/api/connection-monitor/pinned-days` | Yes | Pin a day (`date` or `timestamp`, optional `label`) |
| DELETE | `/api/connection-monitor/pinned-days/<date>` | Yes | Unpin a day by date |

### Samples Response

`GET /api/connection-monitor/samples/<id>` returns an envelope:

```json
{
  "meta": {
    "resolution": "raw",
    "bucket_seconds": null,
    "blended": false
  },
  "samples": [...]
}
```

The `resolution` parameter accepts `auto` (default), `raw`, `1min`, `5min`, or `1hr`. With `auto`, the backend selects the best resolution for the requested time range. When `limit=0`, all matching samples are returned.

With `auto`, a window of up to a day that starts more than 7 days ago (beyond the raw retention) blends in the aggregated buckets like a long window, instead of returning no samples.

### Export Formats

`GET /api/connection-monitor/export/<id>` returns CSV by default. Add `format=pinglog&resolution=raw` for the ISP-ready plain text raw ping log:

```text
/api/connection-monitor/export/1?start=1780599113.494&end=1780771913.494&resolution=raw&format=pinglog
```

Ping log output starts with comment headers and then writes one raw probe per line:

```text
# DOCSight raw ping log
# Target: Google DNS (8.8.8.8)
# Timezone: Europe/Berlin
# Format: YYYY-MM-DD HH:MM:SS.mmm TZ target status latency unit method
# Range: 2026-06-04 20:51:53.494 CEST to 2026-06-06 20:51:53.494 CEST

2026-06-04 20:51:56.551 CEST 8.8.8.8 pong 27.390 ms icmp
2026-06-04 20:52:31.000 CEST 8.8.8.8 timeout - - icmp
```

`pong` means the target replied to the probe. `timeout` means no reply was received within the timeout window. The fields are timestamp, timezone, target, status, latency, unit, and probe method.

Raw samples include `latency_ms`, `timeout`, and `probe_method`. Aggregated samples include `avg_latency_ms`, `min_latency_ms`, `max_latency_ms`, `p95_latency_ms`, `packet_loss_pct`, and `sample_count`.

### Export Columns

CSV columns depend on the resolution:

| Resolution | Columns |
|---|---|
| `raw` | datetime, latency_ms, timeout, probe_method |
| `1min`, `5min`, `1hr` | datetime, avg_latency_ms, min_latency_ms, max_latency_ms, p95_latency_ms, packet_loss_pct, sample_count |

## Smart Capture

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/smart-capture/executions?limit=50` | Yes | List recent execution records, newest first; `limit` 1 to 500 |

### Execution Record

Each record includes:

| Field | Type | Description |
|---|---|---|
| `id` | int | Execution record ID |
| `trigger_type` | string | Event type that triggered (e.g. `modulation_change`, `snr_change`) |
| `action_type` | string | Action adapter (e.g. `capture`) |
| `status` | string | One of `pending`, `fired`, `completed`, `suppressed`, `expired` |
| `fired_at` | string | ISO-8601 UTC timestamp when action was dispatched |
| `completed_at` | string | ISO-8601 UTC timestamp when result was linked |
| `suppression_reason` | string | Why execution was blocked (only for `suppressed` status) |
| `linked_result_id` | int | Speedtest result ID (only for `completed` status) |
| `last_error` | string | Error message (only for `expired` status) |
| `details` | string | JSON-serialized event details from the triggering event |
| `created_at` | string | ISO-8601 UTC timestamp when the record was created |

## API Tokens

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/tokens` | Session only | List API tokens |
| POST | `/api/tokens` | Session only | Create a new token |
| DELETE | `/api/tokens/<id>` | Session only | Revoke a token |

## Notes for Client Authors

- Some endpoints return localized timestamps for UI convenience
- Some endpoints return empty arrays instead of errors when a module is disabled or has no data yet
- Binary endpoints should be handled by `Content-Type`, not by assuming JSON
- Feature modules may add more `/api/*` endpoints over time, so clients should tolerate additive changes
