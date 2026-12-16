# Connection Monitor

The Connection Monitor is a DOCSight-native always-on latency monitor. It continuously probes configured targets and tracks latency, packet loss, and outages -- replacing the need for a separate PingPlotter or Smokeping setup.

> **Availability:** All modem types and Generic Router mode. Enable in **Settings > Measurement sources**.

## Why This Matters

Cable internet issues are often intermittent -- your connection drops for 30 seconds at 8 PM, but by the time you run a speedtest, everything looks fine. The Connection Monitor runs 24/7 and catches exactly these moments:

- **Prove packet loss** -- Document drops your ISP claims don't exist
- **Catch evening congestion** -- See latency spikes during peak hours
- **Correlate with DOCSIS data** -- Compare outages against signal quality, modem events, and speedtest results
- **Build evidence** -- Export CSV data for ISP complaints

## What You See

### On Home

Home shows the Connection Monitor as an entry in the source row.

The Home entry summarizes recent observations from enabled targets, for example *2/3 OK · 9.3 ms · 0.5% Packet Loss*:

- **OK count:** enabled targets whose recent samples show no packet loss, out of all enabled targets.
- **Latency:** the average of the observed targets' average response times.
- **Packet loss:** the average of the observed targets' packet-loss percentages, shown only when there is loss.
- **State:** *Off · Turn on in Settings* (the entry then opens the Connection Monitor settings), *Starting · Collecting first measurements…*, or the observed summary. A target with 100% loss marks the entry critical, partial loss marks it degraded, and missing observations keep it neutral (*Partial*).

The summary window covers at least three probes: it is 60 seconds or three probe intervals, whichever is longer. In Demo Mode, the window ends at the newest seeded sample. Targets without recent samples do not count as healthy or dilute packet loss. If the summary request fails, stale readings are cleared. The summary does not show jitter; latency ranges are not jitter measurements.

### Detail View

The dedicated Connection Monitor view (**Connection > Connection Monitor**) keeps to three things: one number per target, one chart and the outages. Traceroutes are one switch away in **Expert mode**.

#### Numbers per Target

Each target shows its average latency for the shown period in large type, with P95 latency and packet loss below it. Values come from the backend range statistics, not from recomputing percentiles over chart buckets. Missing measurements appear as dashes rather than healthy readings. Click a target to hide or show its line in the chart; the choice stays across refreshes and range changes.

The view does not combine targets into top-level KPI cards or infer internal/external faults from private IP addresses. Compare observations for each target; an address alone does not establish its network role or the cause of a failure.

#### Latency Chart

One thin line per target on a linear latency axis that starts at 0 ms. A gateway at about 1 ms stays a calm line near the bottom, and changes of a few ms on remote targets are easy to see. The top of the axis follows the highest value in view, also after a zoom or when you hide a target. From one day on the chart shows averages per time slice. A faint band behind each line spans the lowest to the highest value of each slice, so short spikes stay visible; hovering a point shows that range next to the average. Outages appear as faint red bands, packet loss as a short red mark along the bottom edge. Line colors come from the active theme.

The chart uses a time axis. A pause in the monitoring shows as a hatched **No data** band instead of a line across it. On phones, press and hold the chart to read values.

**Drag across the chart to zoom in.** The numbers above the chart then describe the part in view. **Show whole range**, a double-click or Escape return to the full period. The zoom, opened outages and keyboard focus stay in place when the view refreshes.

Clicking an outage band opens the matching entry in the outage list.

#### Outages

A list of detected outages with start time, duration and affected targets. Overlapping outages across targets are grouped into one entry. Open an entry to see the traceroute recorded for that outage, per target.

#### Expert Mode

The **Expert mode** switch next to the time range shows the hop view and the traceroute section: target choice, **Run Traceroute** and the trace history. The switch is remembered per browser and is off by default.

#### Live Hops

While expert mode is on and the view is visible, DOCSight traces the selected target every five seconds and shows every hop on the way: host and address, how many requests were sent, packet loss, average and jitter in ms, and the range from the fastest to the slowest answer on a logarithmic bar. A hop that answers from several addresses lists all of them.

The table shows measurements only. A hop that never answers reads **No answer**: many routers do not reply to diagnostic packets while still forwarding traffic, so compare a hop with the hops after it and with the target before drawing conclusions.

Only one live measurement runs at a time; choosing another target replaces it. It pauses while the browser tab is hidden, stops when you leave the view or switch expert mode off, and ends after 15 minutes with **Measure again**.

#### Hop Recording

To look at hops for past periods, choose one target under **Settings > Measurement sources > Record hops**. DOCSight then traces that target once a minute in the background, with one request per hop. While the live view is open for the same target, its rounds are stored instead of measuring twice.

In expert mode, switch the hop table from **Live** to **Shown period**: it then follows the chart's time range and zoom. A zoom inside a 5-minute or 1-hour bucket shows those averages and says so. Without a recording, the section links to the setting.

Recorded rounds are kept for 24 hours, then combined into 5-minute buckets for 30 days and into hourly buckets after that; jitter stays exact across bucket boundaries. **Keep samples** and pinned days apply as for the other Connection Monitor data. One recorded target with about 12 hops adds roughly 17,000 rows per day, kept for one day, and about 3,500 bucket rows per day.

Live hops and hop recording need the ICMP traceroute helper, so the container needs `NET_RAW` (see [ICMP](#icmp-preferred)). Without it, and in the Windows desktop app, the section says so instead of showing a table. Rootless container networking (for example rootless Podman with pasta) can hide the hops between your router and the target; the table then shows only the target.

The raw ping log and outage CSV downloads are in the **⋯** menu next to the range picker.

### Time Ranges

| Range | Resolution |
|---|---|
| **1h** (default), **6h**, **1d** | Raw samples |
| **2d**, **3d**, **7d** | Raw samples, blended with aggregated buckets where raw samples were already aggregated |
| **30d** | 1-minute buckets |
| **90d** | 5-minute buckets |

Ranges up to 1d refresh every 10 seconds; longer ranges refresh every 60 seconds. A resolution indicator below the chart shows which data granularity is active.

The arrows **‹ ›** next to the range tabs move the window into the past and back, as in [Signal Trends](Features-Signal-Trends#time-ranges). While the window ends in the past, it does not refresh, and **Pin this day** (which pins today) is hidden. Short windows older than the 7 days of raw samples show the aggregated buckets instead of an empty chart.

When the enabled targets have no samples for the selected period, the view says so and offers a longer range. With no target enabled, it offers **Open Connection Monitor settings**.

### Sample Aggregation

To keep long-term storage efficient, DOCSight automatically aggregates older samples into time-bucketed averages:

| Age | Stored as | Granularity |
|---|---|---|
| 0 - 7 days | Raw samples | Per-probe (e.g. every 5s) |
| 7 - 30 days | 1-minute buckets | avg/min/max/P95 latency, packet loss |
| 30 - 90 days | 5-minute buckets | Re-aggregated from 1-minute data |
| > 90 days | 1-hour buckets | Re-aggregated from 5-minute data |

Aggregation runs automatically every 15 minutes alongside the regular cleanup cycle. Each bucket stores average, minimum, maximum, and P95 latency plus packet loss percentage, so charts still show meaningful detail at any zoom level.

For aggregated time ranges, the latency chart plots each bucket's average latency.

## Configuration

### Enable

Go to **Settings** > **Measurement sources**, toggle **Enable Connection Monitor**, and click **Save** in the bar at the bottom. The settings below are saved with **Save** as well; targets are added and removed directly.

### Settings

| Setting | Default | Description |
|---|---|---|
| **Probe interval** | 5000 ms | Time between probes per target, 1000–300000 ms. |
| **Probe method** | Auto | Auto tries ICMP first, falls back to TCP. Can be forced to ICMP only or TCP only. |
| **Keep samples** | 0 (keep all) | Delete samples older than this many days |
| **Outage threshold** | 5 | Consecutive timeouts before an outage event is triggered |
| **Loss warning** | 2.0% | Packet loss percentage that triggers a warning event |

The sample retention setting is in **Settings > Data and storage**, next to the other retention settings.

The configured probe interval is applied to every target, and unreadable values fall back to 5000 ms. Integer settings such as the probe interval must be whole numbers; Settings rejects values such as `1500.5`.

### Targets

Add targets in the same settings section. Default targets (Cloudflare DNS 1.1.1.1, Google DNS 8.8.8.8) are seeded on first enable.

Each target has a **label** (display name), a **host** (IP or hostname) and a **TCP port** (default 443), which TCP probes connect to. Changes are saved when you leave a field; a port outside 1–65535 goes back to the saved one. New targets are disabled until a host is provided, then automatically enabled.

**Recommended targets:**

| Target | Why |
|---|---|
| Your gateway/router IP | Detects local network issues |
| 1.1.1.1 (Cloudflare) | Reliable external reference |
| 8.8.8.8 (Google) | Second external reference |
| Your ISP's DNS | Detects ISP-specific issues |

## Probe Methods

The Connection Monitor supports two probe methods:

### ICMP (Preferred)

Standard ping. Most accurate latency measurement. Requires the `NET_RAW` capability in Docker:

```yaml
services:
  docsight:
    cap_add:
      - NET_RAW
```

Without `cap_add: [NET_RAW]`, DOCSight will usually show `TCP only` or fall back to TCP in `Auto` mode.

DOCSight now scopes raw-socket access to a small dedicated ICMP helper instead of giving that capability to the whole Python process. `cap_add: NET_RAW` is still required at the container level, but only the helper uses it and the main DOCSight application process remains unprivileged.

### TCP

TCP connect probe to the target's TCP port (443 by default). Works everywhere without special permissions. Slightly higher latency than ICMP due to TCP handshake overhead.

### Auto Mode

Tries ICMP first. If unavailable (no `NET_RAW`), falls back to TCP automatically. The detail view shows a badge indicating which mode is active.

## Traceroute

When problems are detected, DOCSight can capture the full network path (hop-by-hop) to show exactly where packets are being lost or delayed. This turns "my internet is slow" into "the bottleneck is at hop 5, my ISP's peering point."

### How It Works

Traceroute runs automatically when the Connection Monitor detects an outage or significant packet loss. It sends ICMP packets with incrementing TTL values to map every router between you and the target. Each hop reports its IP, hostname (via reverse DNS), latency, and how many of 3 probes responded.

The requests go out hop by hop with a short gap, and the replies are collected in between, so a trace usually finishes in well under a second. A hop that does not answer costs one timeout for the whole trace instead of one per probe. No requests are sent to hops beyond the target.

A dedicated setuid helper binary (`docsight-traceroute-helper`) handles the raw socket operations with immediate privilege dropping after socket creation.

### Automatic Triggers

| Event | Traceroute triggered |
|---|---|
| **Target unreachable** (outage) | Yes |
| **Packet loss warning** | Yes |
| **Stable connection** | No |

A 5-minute cooldown per target prevents excessive traces during flapping connections. If your connection is stable, no automatic traces are generated.

### Manual Traceroute

Switch on **Expert mode** in the Connection Monitor detail view, pick a target and click **Run Traceroute** for an immediate trace. The result appears inline with the full hop list.

### Trace History

Below the Run Traceroute button, a history table shows all past traces for the selected target:

| Column | Description |
|---|---|
| **Timestamp** | When the trace was captured |
| **Hops** | Number of hops to the target |
| **Fingerprint** | First 12 characters of the route's SHA256 hash |
| **Reached** | Whether the target was reached |
| **Trigger** | What caused the trace (manual, outage, packet loss) |

Click any row to expand the full hop list with per-hop details: IP address, hostname, latency, and how many of the 3 probes responded.

### Route Fingerprint

Each trace generates a SHA256 hash of the hop IP sequence. When the fingerprint changes between traces, the network path has changed -- useful for detecting ISP routing changes or failovers.

### Partial Results

If a trace times out (30-second hard cap), DOCSight returns whatever hops were collected up to that point. The trace is marked as "target not reached" with the partial hop list.

### Traceroute API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/connection-monitor/traceroute/<target_id>` | Run manual traceroute (synchronous, returns result) |
| GET | `/api/connection-monitor/traces/<target_id>` | List traces (supports `start`, `end`, `limit`) |
| GET | `/api/connection-monitor/trace/<trace_id>` | Single trace with all hops |

## Events

The Connection Monitor generates events that appear in the Event Log:

| Event | Severity | Trigger |
|---|---|---|
| **Target unreachable** | Critical | Consecutive timeouts exceed the outage threshold |
| **Target recovered** | Info | First successful probe after an outage |
| **Packet loss warning** | Warning | Windowed packet loss exceeds the configured percentage (5-minute cooldown) |

These events are also sent through the configured notification channels. Recovery messages need the minimum severity `info`; see [Connection Monitor alerts](Notifications#connection-monitor-alerts).

## Pin This Day

The Connection Monitor automatically aggregates older samples to save storage (see Sample Aggregation below). When you need to preserve the full raw-resolution data for a specific day, for example to document an ISP outage, you can pin that day. Pinned days are excluded from all cleanup and aggregation, so their raw samples are kept indefinitely.

### How to Pin

1. Open the Connection Monitor detail view
2. Select the **1d** time range (the pin button only appears in this view)
3. Click **Pin this day** next to the time range buttons
4. The day is now preserved and appears as a chip below the time range buttons

### Viewing Pinned Days

Pinned days appear as clickable chips below the time range buttons. Clicking a chip loads the full 24-hour period at raw resolution, regardless of how old the data is. Auto-refresh is disabled while viewing a pinned day.

Each chip shows the date and an optional label. Click the x on a chip to unpin the day and allow normal cleanup to reclaim the samples.

### When to Use

- **ISP outages** -- Pin the day of a major outage before the 7-day raw retention window expires
- **Before/after evidence** -- Pin a "bad day" to compare against current performance
- **Complaint preparation** -- Preserve raw evidence for ISP complaints or BNetzA filings

### API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/connection-monitor/pinned-days` | List all pinned days with UTC epoch ranges |
| POST | `/api/connection-monitor/pinned-days` | Pin a day (accepts `date` or `timestamp`, optional `label`) |
| DELETE | `/api/connection-monitor/pinned-days/<date>` | Unpin a day |

## Exports

### CSV Export

Each target can be exported as CSV from the detail view. The export automatically uses the same resolution as the current chart view -- raw samples for short ranges, aggregated data for 30d/90d. Columns depend on resolution:

| Resolution | Columns |
|---|---|
| Raw | datetime, latency_ms, timeout, probe_method |
| Aggregated | datetime, avg_latency_ms, min_latency_ms, max_latency_ms, p95_latency_ms, packet_loss_pct, sample_count |

### Raw Ping Log Export

For ISP support cases, DOCSight can export raw per-probe samples as a plain text ping log. This is separate from the CSV export and is intended to be easy to attach to a support ticket or complaint.

The Raw Ping Log download uses the selected time range or pinned day in the Connection Monitor detail view. It is in the **⋯** menu, under **Download raw log**. It always requests raw samples (`resolution=raw`) and writes one line per probe. The format is:

```text
YYYY-MM-DD HH:MM:SS.mmm TZ target status latency unit method
```

Example:

```text
# DOCSight raw ping log
# Target: Google DNS (8.8.8.8)
# Timezone: Europe/Berlin
# Format: YYYY-MM-DD HH:MM:SS.mmm TZ target status latency unit method
# Range: 2026-06-04 20:51:53.494 CEST to 2026-06-06 20:51:53.494 CEST

2026-06-04 20:51:56.551 CEST 8.8.8.8 pong 27.390 ms icmp
2026-06-04 20:52:31.000 CEST 8.8.8.8 timeout - - icmp
```

`pong` means the target replied to the probe. `timeout` means no reply was received within the timeout window. Use this export when you need complaint-ready evidence for intermittent packet loss, latency spikes, or short outages.

## Backup

Connection Monitor data (`connection_monitor.db`) is automatically included in DOCSight backups and restored alongside the main database. See [Backup & Restore](Backup-and-Restore).

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/connection-monitor/targets` | List all targets |
| POST | `/api/connection-monitor/targets` | Create a target |
| PUT | `/api/connection-monitor/targets/<id>` | Update a target |
| DELETE | `/api/connection-monitor/targets/<id>` | Delete a target |
| GET | `/api/connection-monitor/samples/<id>` | Get samples (supports `start`, `end`, `limit`, `resolution`) |
| GET | `/api/connection-monitor/summary` | Summary stats for all targets |
| GET | `/api/connection-monitor/outages/<id>` | Derived outages (supports `start`, `end`, `threshold`) |
| GET | `/api/connection-monitor/export/<id>` | CSV or raw ping log export (supports `start`, `end`, `resolution`, `format=pinglog`) |
| GET | `/api/connection-monitor/capability` | Current probe method and reason |
| POST | `/api/connection-monitor/traceroute/<id>` | Run manual traceroute (synchronous) |
| GET | `/api/connection-monitor/traces/<id>` | List traces for a target |
| GET | `/api/connection-monitor/trace/<id>` | Single trace with hops |
| GET | `/api/connection-monitor/pinned-days` | List all pinned days with UTC epoch ranges |
| POST | `/api/connection-monitor/pinned-days` | Pin a day (`date` or `timestamp`, optional `label`) |
| DELETE | `/api/connection-monitor/pinned-days/<date>` | Unpin a day |

All endpoints require authentication when an admin password is set. See [API Reference](API-Reference).

## Troubleshooting

### DOCSight shows `TCP only`

Check these points:

1. Your container has `cap_add: NET_RAW`
2. You redeployed after updating the image
3. The probe method is not explicitly set to `TCP only`

### TCP works but ICMP still does not

That usually means the container was started without the required capability, or the running container still uses an older image. Recreate the container after pulling the latest image.

### Running without Docker

Native Linux installs generally do not need Docker-specific capability settings. If ICMP is unavailable there, use `TCP only` temporarily and verify the runtime permissions of the DOCSight process.

## Related

- [Dashboard](Features-Dashboard)
- [Event Log](Features-Event-Log)
- [Correlation Analysis](Features-Correlation-Analysis)
- [Backup & Restore](Backup-and-Restore)
