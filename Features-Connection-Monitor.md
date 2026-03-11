# Connection Monitor

The Connection Monitor is a DOCSight-native always-on latency monitor. It continuously probes configured targets and tracks latency, packet loss, and outages -- replacing the need for a separate PingPlotter or Smokeping setup.

> **Availability:** All modem types and Generic Router mode. Enable in Settings > Connection Monitor.

## Why This Matters

Cable internet issues are often intermittent -- your connection drops for 30 seconds at 8 PM, but by the time you run a speedtest, everything looks fine. The Connection Monitor runs 24/7 and catches exactly these moments:

- **Prove packet loss** -- Document drops your ISP claims don't exist
- **Catch evening congestion** -- See latency spikes during peak hours
- **Correlate with DOCSIS data** -- Compare outages against signal quality, modem events, and speedtest results
- **Build evidence** -- Export CSV data for ISP complaints

## What You See

### Dashboard Card

A compact card on the main dashboard shows the current state across all targets:

| Metric | Description |
|---|---|
| **Avg Latency** | Average response time across all targets |
| **Packet Loss** | Percentage of failed probes in the last 60 seconds |

### Detail View

The dedicated Connection Monitor view (sidebar > Connection Monitor) provides:

#### Stats Cards

Top-level KPIs for the selected time range: average latency, packet loss percentage, and sample count.

#### Per-Target Statistics

A comparison table showing each target's average latency, P95 latency, packet loss, and sample count. Includes automatic diagnostics:

- **External issue** -- Gateway is fine but external targets show packet loss
- **Internal/ISP issue** -- Gateway is also affected

#### Combined Latency Chart

A PingPlotter-style chart showing latency for all targets on a single timeline with color-coded zones:

| Zone | Latency | Meaning |
|---|---|---|
| Green | < 20 ms | Excellent |
| Yellow | 20-50 ms | Good |
| Orange | 50-100 ms | Degraded |
| Red | > 100 ms | Poor |

Timeout markers (red dots) highlight failed probes.

#### Availability Band

A compact color bar showing uptime vs. downtime across the selected time range.

#### Outage Log

A table of detected outages with start time, end time, duration, and affected targets. Overlapping outages across targets are automatically grouped (likely same root cause).

### Time Ranges

| Range | Description |
|---|---|
| **1h** | Last hour (default) |
| **6h** | Last 6 hours |
| **24h** | Last 24 hours |
| **7d** | Last 7 days |

Data refreshes automatically every 10 seconds.

## Configuration

### Enable

Go to **Settings** > **Connection Monitor** and toggle **Enable Connection Monitor**.

### Settings

| Setting | Default | Description |
|---|---|---|
| **Probe interval** | 5000 ms | Time between probes per target. Minimum 1000 ms. |
| **Probe method** | Auto | Auto tries ICMP first, falls back to TCP. Can be forced to ICMP only or TCP only. |
| **TCP port** | 443 | Port used for TCP probes |
| **Keep samples** | 0 (keep all) | Delete samples older than this many days |
| **Outage threshold** | 5 | Consecutive timeouts before an outage event is triggered |
| **Loss warning** | 2.0% | Packet loss percentage that triggers a warning event |

### Targets

Add targets in the same settings section. Default targets (Cloudflare DNS 1.1.1.1, Google DNS 8.8.8.8) are seeded on first enable.

Each target has a **label** (display name) and a **host** (IP or hostname). New targets are disabled until a host is provided, then automatically enabled.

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

TCP connect probe to port 443. Works everywhere without special permissions. Slightly higher latency than ICMP due to TCP handshake overhead.

### Auto Mode

Tries ICMP first. If unavailable (no `NET_RAW`), falls back to TCP automatically. The detail view shows a badge indicating which mode is active.

## Events

The Connection Monitor generates events that appear in the Event Log:

| Event | Severity | Trigger |
|---|---|---|
| **Target unreachable** | Critical | Consecutive timeouts exceed the outage threshold |
| **Target recovered** | Info | First successful probe after an outage |
| **Packet loss warning** | Warning | Windowed packet loss exceeds the configured percentage (5-minute cooldown) |

## CSV Export

Each target can be exported as CSV from the detail view. The export contains all samples in the selected time range with columns: datetime, latency_ms, timeout, probe_method.

## Backup

Connection Monitor data (`connection_monitor.db`) is automatically included in DOCSight backups and restored alongside the main database. See [Backup & Restore](Backup-and-Restore).

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/connection-monitor/targets` | List all targets |
| POST | `/api/connection-monitor/targets` | Create a target |
| PUT | `/api/connection-monitor/targets/<id>` | Update a target |
| DELETE | `/api/connection-monitor/targets/<id>` | Delete a target |
| GET | `/api/connection-monitor/samples/<id>` | Get samples (supports `start`, `end`, `limit`) |
| GET | `/api/connection-monitor/summary` | Summary stats for all targets |
| GET | `/api/connection-monitor/outages/<id>` | Derived outages (supports `start`, `end`, `threshold`) |
| GET | `/api/connection-monitor/export/<id>` | CSV export (supports `start`, `end`) |
| GET | `/api/connection-monitor/capability` | Current probe method and reason |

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
