# API Reference

DOCSight exposes a REST API for all dashboard functionality. All `/api/*` endpoints return JSON unless noted otherwise.

**Timestamps:** All timestamp fields in API responses use UTC with Z-suffix (`YYYY-MM-DDTHH:MM:SSZ`). Date-only fields (`date`, `start_date`, `end_date`) use `YYYY-MM-DD` without timezone. Clients should convert UTC timestamps to the user's local timezone for display.

## Authentication

When an admin password is set, all API endpoints (except `/health` and `/login`) require authentication. There are two methods:

**Session (browser):** Log in at `/login` with the admin password. The session cookie authenticates subsequent requests.

**API Token (programmatic):** Create a Bearer token in Settings > General. Pass it via the `Authorization` header:

```
Authorization: Bearer dsk_...
```

API tokens can be individually revoked without changing the admin password. Token creation and revocation require a session login (tokens cannot manage other tokens).

Unauthenticated requests to `/api/*` endpoints return `401 JSON` instead of a redirect. Non-API paths still redirect to `/login`.

Login uses rate limiting: 5 attempts per 15-minute window with exponential backoff.

## Endpoints

### Health & Status

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | No | Health check. Returns `{"status": "ok", "docsis_health": "good/tolerated/marginal/critical/waiting", "version": "v..."}` |
| GET | `/metrics` | No | Prometheus text exposition format. See [Prometheus Metrics](Prometheus-Metrics) for full reference |
| GET | `/api/device` | Yes | Modem device information (model, manufacturer, firmware, uptime) |
| GET | `/api/collectors/status` | Yes | Status of all data collectors (last poll, next poll, failure count) |

### Configuration

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/config` | Yes | Save configuration. Body: JSON with config keys |
| POST | `/api/test-modem` | Yes | Test modem connection with given credentials |
| POST | `/api/test-mqtt` | Yes | Test MQTT broker connection |
| GET | `/api/thresholds` | Yes | Active analysis thresholds (read-only). Internal keys stripped |

### Data Collection

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/poll` | Yes | Trigger immediate modem poll (rate limited to 10s intervals) |
| GET | `/api/snapshots` | Yes | List available snapshot timestamps |
| GET | `/api/snapshots/<timestamp>` | Yes | Full analysis at a specific point in time |

### Trends & Analysis

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/trends?range=day\|week\|month` | Yes | Aggregated trend data for signal metrics |
| GET | `/api/channels` | Yes | Current DS and US channels with overall health summary |
| GET | `/api/channel-history?channel=ID&days=7` | Yes | Per-channel time series (power, SNR, errors, modulation) |
| GET | `/api/channel-compare?channels=1,2,3&direction=ds\|us&days=7` | Yes | Multi-channel time series for overlay comparison (max 6 channels) |
| GET | `/api/correlation?hours=24` | Yes | Cross-source correlation timeline (modem + speedtest + events) |

### Modulation Performance

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/modulation/distribution?direction=us\|ds&days=7` | Yes | Per-protocol-group modulation distribution with daily breakdown and health trend |
| GET | `/api/modulation/intraday?direction=us\|ds&date=YYYY-MM-DD` | Yes | Per-channel modulation timeline for a single day with degradation summaries |
| GET | `/api/modulation/trend?direction=us\|ds&days=7` | Yes | Legacy: per-day trend data (health index + low-QAM %) |

### Events

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/events?page=1&per_page=50` | Yes | List detected events with filtering and pagination |
| GET | `/api/events/count` | Yes | Count of unacknowledged events (for badge display) |
| POST | `/api/events/<id>/acknowledge` | Yes | Acknowledge a single event |
| POST | `/api/events/acknowledge-all` | Yes | Acknowledge all unacknowledged events |

### Speedtest

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/speedtest` | Yes | Speedtest results with speed quality classification |
| GET | `/api/speedtest/<id>` | Yes | Full speedtest result by ID with speed quality classification |
| GET | `/api/speedtest/<id>/signal` | Yes | Closest modem snapshot for a specific speedtest result |

### Journal Entries

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/journal?limit=1000&search=...&incident_id=N` | Yes | List entries (incident_id: omit=all, 0=unassigned, N=specific) |
| POST | `/api/journal` | Yes | Create new journal entry (supports `icon` and `incident_id` fields) |
| GET | `/api/journal/<id>` | Yes | Get single entry with attachments |
| PUT | `/api/journal/<id>` | Yes | Update entry (title, date, description, icon, incident_id) |
| DELETE | `/api/journal/<id>` | Yes | Delete entry (cascades to attachments) |
| POST | `/api/journal/<id>/attachments` | Yes | Upload file attachment (multipart/form-data) |
| POST | `/api/journal/import/preview` | Yes | Upload Excel/CSV file, returns parsed preview with column auto-detection |
| POST | `/api/journal/import/confirm` | Yes | Bulk-import selected rows from preview |
| DELETE | `/api/journal/batch` | Yes | Batch delete entries (body: `{all: true, confirm: "DELETE_ALL"}`) |
| POST | `/api/journal/unassign` | Yes | Remove incident assignment (body: `{entry_ids: [...]}`) |
| GET | `/api/attachments/<id>` | Yes | Download attachment file |
| DELETE | `/api/attachments/<id>` | Yes | Delete single attachment |

### Incident Groups

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/incidents?status=open` | Yes | List incident containers (optional status filter) with entry counts |
| POST | `/api/incidents` | Yes | Create incident (name, description, status, start_date, end_date, icon) |
| GET | `/api/incidents/<id>` | Yes | Get single incident with entry count |
| PUT | `/api/incidents/<id>` | Yes | Update incident |
| DELETE | `/api/incidents/<id>` | Yes | Delete incident (entries become unassigned, not deleted) |
| POST | `/api/incidents/<id>/assign` | Yes | Assign entries to incident (body: `{entry_ids: [...]}`) |

### BNetzA / Broadband Measurement

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/bnetz/upload` | Yes | Upload BNetzA measurement PDF (multipart/form-data, field: `file`) |
| GET | `/api/bnetz/measurements` | Yes | List all uploaded measurement campaigns with individual results |
| GET | `/api/bnetz/pdf/<id>` | Yes | Download original uploaded PDF |
| DELETE | `/api/bnetz/<id>` | Yes | Delete a measurement campaign and its data |

### External Integrations

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/smokeping/targets` | Yes | List configured Smokeping monitoring targets |
| GET | `/api/smokeping/graph/<target>/<timespan>` | Yes | Proxy Smokeping graph image (returns PNG) |
| GET | `/api/bqm/dates` | Yes | List dates with archived BQM graphs |
| GET | `/api/bqm/image/<date>` | Yes | Get BQM graph for specific date (returns PNG) |
| GET | `/api/bqm/live` | Yes | Fetch live BQM graph from ThinkBroadband (falls back to today's cached image). Returns `X-BQM-Source: live\|cached` and `X-BQM-Timestamp` headers |

### API Tokens

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/tokens` | Yes | List all API tokens (name, prefix, created, last used; no hashes) |
| POST | `/api/tokens` | Session only | Create a new token. Body: `{"name": "Home Assistant"}`. Returns the plaintext token once |
| DELETE | `/api/tokens/<id>` | Session only | Revoke a token (soft delete) |

Token creation and revocation are restricted to session-authenticated users. Bearer tokens cannot manage other tokens.

### Reports & Export

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/journal/export?format=csv\|json\|markdown` | Yes | Export journal entries in the specified format |
| GET | `/api/export` | Yes | Generate LLM-ready markdown report of current connection status |
| GET | `/api/report?days=7` | Yes | Generate PDF incident report (returns application/pdf) |
| GET | `/api/complaint` | Yes | Generate ISP complaint letter as text |

#### `/api/complaint` Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `days` | int | 7 | Report period in days (1-90) |
| `lang` | string | UI language | Language code for the letter (en, de, fr, es) |
| `name` | string | | Customer name for the letter closing |
| `number` | string | | Customer/contract number |
| `address` | string | | Customer address |
| `include_bnetz` | boolean | false | Include the most relevant BNetzA measurement from the report period |
| `bnetz_id` | int | | Include a specific BNetzA measurement by ID (overrides include_bnetz) |

When `include_bnetz=true`, DOCSight selects the most recent BNetzA campaign within the report period that has a "deviation" verdict. If no deviation exists, the most recent campaign is used as supporting documentation. When `bnetz_id` is specified, that exact campaign is used regardless of the report period.

## New in v2026-02-27.1

### `GET /health`

Returns application health, DOCSIS connection health, and version.

```json
{
  "status": "ok",
  "docsis_health": "good",
  "version": "v2026-02-27.1"
}
```

`docsis_health` is `"waiting"` if no modem data has been collected yet, otherwise `"good"`, `"tolerated"`, `"marginal"`, or `"critical"`.

### `GET /api/device`

Returns modem device information. Returns `{}` if no device info is available yet.

```json
{
  "model": "FRITZ!Box 6690 Cable",
  "manufacturer": "AVM",
  "sw_version": "7.57",
  "uptime_seconds": 86400
}
```

**Generic Router mode:** Returns `{"model": "Generic Router", "manufacturer": "N/A"}` with no firmware or uptime fields. `/api/channels` returns empty `ds_channels` and `us_channels` arrays with `summary: null`.

### `GET /api/channels` (extended)

Now includes a `summary` object with aggregated signal metrics and health assessment. `summary` is `null` if no analysis has been performed yet.

```json
{
  "ds_channels": [...],
  "us_channels": [...],
  "summary": {
    "health": "tolerated",
    "health_issues": ["snr_tolerated"],
    "ds_total": 33, "us_total": 4,
    "ds_power_avg": 5.2, "ds_power_min": 2.1, "ds_power_max": 8.3,
    "us_power_avg": 43.1, "us_power_min": 41.0, "us_power_max": 45.2,
    "ds_snr_avg": 38.5, "ds_snr_min": 35.0, "ds_snr_max": 42.0,
    "ds_correctable_errors": 1234, "ds_uncorrectable_errors": 0,
    "us_capacity_mbps": 50.0
  }
}
```

### `GET /api/thresholds`

Returns the active analysis thresholds (read-only). Internal keys (prefixed with `_`) are stripped. Thresholds are organized by modulation type per category.

```json
{
  "downstream_power": {
    "256QAM": {"good_min": -3.9, "good_max": 13.0, "tolerated_min": -5.9, "tolerated_max": 18.0, ...},
    "64QAM": {...},
    "1024QAM": {...},
    "4096QAM": {...}
  },
  "upstream_power": {
    "EuroDOCSIS 3.0": {"good_min": 41.1, "good_max": 47.0, ...},
    "DOCSIS 3.1": {...}
  },
  "snr": {...},
  "errors": {...}
}
```

### `GET /api/snapshots/<timestamp>`

Returns the full analysis at a specific point in time. Returns `404` if the timestamp is not found.

```json
{
  "summary": {"health": "good", ...},
  "ds_channels": [...],
  "us_channels": [...]
}
```

### `GET /api/speedtest` and `GET /api/speedtest/<id>`

Both endpoints now include speed quality classification fields. The list endpoint returns an array, the detail endpoint a single object. Returns `404` if the ID is not found.

```json
{
  "id": 42,
  "timestamp": "2026-02-27T12:00:00Z",
  "download_mbps": 500.0,
  "upload_mbps": 50.0,
  "ping_ms": 12.0,
  "jitter_ms": 2.0,
  "packet_loss_pct": 0.0,
  "server_name": "Frankfurt",
  "speed_health": "good",
  "download_class": "good",
  "upload_class": "good"
}
```

**Classification fields:**

| Field | Values | Description |
|---|---|---|
| `download_class` | `good` / `warn` / `poor` / `null` | Download speed vs. booked speed |
| `upload_class` | `good` / `warn` / `poor` / `null` | Upload speed vs. booked speed |
| `speed_health` | `good` / `warn` / `poor` / `null` | Worst of download/upload class |

**Thresholds:** `good` = ≥80% of booked speed, `warn` = ≥50%, `poor` = <50%. All three fields are `null` when no booked speeds are configured.

---

## Response Format

Success responses:

```json
{"ok": true, "data": {...}}
```

Error responses:

```json
{"ok": false, "error": "Description of what went wrong"}
```

Image endpoints (`/api/smokeping/graph`, `/api/bqm/image`, `/api/bqm/live`) return raw PNG data with `Content-Type: image/png`.

The `/api/report` endpoint returns a PDF file with `Content-Type: application/pdf`.

### Import Endpoints

#### `POST /api/incidents/import/preview`

Upload an Excel or CSV file for parsing. Returns auto-detected column mapping and parsed rows.

- Content-Type: `multipart/form-data`
- Field: `file` (`.xlsx` or `.csv`, max 5 MB)

Response:

```json
{
  "columns": ["A", "B", "C"],
  "mapping": {"date": 1, "title": 2, "description": 3},
  "rows": [
    {"idx": 0, "date": "2024-01-15", "title": "Outage", "description": "...", "duplicate": false}
  ],
  "total": 50,
  "skipped": 3,
  "duplicates": 2
}
```

#### `POST /api/incidents/import/confirm`

Bulk-import rows from the preview. Checks for duplicates (same date + title) before inserting.

```json
{
  "rows": [
    {"date": "2024-01-15", "title": "Outage", "description": "Full outage for 2 hours"}
  ]
}
```

Response: `{"imported": 48, "duplicates": 2}`

#### `DELETE /api/incidents/batch`

Delete multiple incidents at once.

By IDs:
```json
{"ids": [1, 2, 3]}
```

Delete all (requires confirmation string):
```json
{"all": true, "confirm": "DELETE_ALL"}
```

Response: `{"deleted": 50}`
