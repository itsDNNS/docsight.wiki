# Speedtest Integration

Connect DOCSight to a self-hosted [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker) instance to track your actual internet speed alongside DOCSIS signal data.

![Speedtest view](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/speedtest.png)

*Captured with synthetic demo data.*

## What You Get

### On Home

Home shows the latest result as the **Last speedtest** key figure (download/upload, ping, and the share of your booked download speed) and in the source row. Both use color coding against your booked tariff:

| Download ratio | Color | Meaning |
|---|---|---|
| 80% or more | Green | Getting what you pay for |
| 50-79% | Amber | Below expected, worth monitoring |
| Below 50% | Red | Significant underperformance |

The same logic applies to upload. If no booked speed is configured, the values default to green.

### Speedtest History

A sortable table showing all results with download/upload speed, ping, jitter, packet loss, and the test server. Poor results are automatically highlighted. Expand a row with **Show signal at this time** to see what the test measured beyond the row:

- **Latency under load:** how much the latency rose during download and upload over the idle ping, for example `↓ +70 ms · ↑ +0 ms`. Like Waveform's bufferbloat test, a rise above 60 ms is shown in orange and above 200 ms in red.
- **Ping range** with the jitter under load, and the **server**.
- **Line at test time:** the health of the modem snapshot closest to the test, the reasons for it, and DS power, SNR, US power and uncorrectable errors, coloured only where DOCSight's analysis found a problem.
- **Details** (folded): ISP, external and server IP, latency figures, the data the test transferred, channels and upstream modulation, plus a link to the result on Speedtest.net.

The server column shows the server name, with the Ookla server ID as a tooltip, and is sortable by name; the row toggles have accessible names. On small screens, each result is stacked into a compact card instead of a wide table row.

Missing measurements are stored and shown as empty instead of zero. A test without a download or upload rate shows a dash or counts as failed: it gets no share of the booked speed, no color rating, and does not complete a [Smart Capture](Features-Smart-Capture#execution-history) execution. A measured 0 stays a valid result. Zeros cached before this behavior cannot be told apart from real zeros and are not rewritten. Use the date range filter above the table to narrow down to a specific period.

A result is highlighted when it is below 80% of your booked speed; without a booked speed, below 80% of the median of the shown results. The range is kept in the address, for example `#speedtest?range=30`.

### Speed Chart

A line chart showing download and upload speed over time. Useful for spotting patterns like evening slowdowns (congestion) or sustained degradation.

A dashed line marks your booked download speed, labeled *Booked DL (… Mbps)*. Without a booked speed, it marks 80% of the median download.

## How Caching Works

DOCSight syncs results from your Speedtest Tracker instance and caches them locally in SQLite:

1. **First sync**: Pulls up to 2,000 historical results
2. **Subsequent syncs**: Only fetches results newer than the last cached ID (delta sync). After a long pause, DOCSight pages through all new finished results, 500 at a time. If a page fails, nothing from that sync is imported and the next sync starts again from the same point
3. **Poll interval**: Checks for new results every 5 minutes (300 seconds)
4. **Dashboard**: The latest result is always fetched fresh, independent of the cache

This keeps the speedtest view fast even with thousands of results.

## Correlation with Signal Data

Speedtest results appear in the [Correlation Analysis](Features-Correlation-Analysis) timeline as single measurements next to the modem signal, events, and reachability. DOCSight treats them as independent observations: a speed test does not inherit the signal health of a nearby modem snapshot, and it does not prove availability between tests. Look for speed drops that overlap in time with signal degradation or packet loss.

## Smart Capture

Speedtests can be triggered automatically when DOCSight detects signal degradation. Smart Capture monitors for events like modulation downgrades or SNR drops and fires a speedtest at the exact moment the problem occurs. See [Smart Capture](Features-Smart-Capture) for configuration and details.

## Setup

See [Speedtest Tracker Setup](Speedtest-Tracker-Setup) for connection instructions (URL, API token, and HTTPS/self-signed certificate options).

DOCSight also includes a guided setup dialog for Speedtest Tracker. It explains the required URL/token, offers a copyable configuration hint, links directly to the Speedtest module settings panel, and points you to the real Settings test path. The setup dialog uses neutral validation guidance; it does not show a success state until the configured connection has been tested in Settings.

For local HTTPS Speedtest Tracker instances with self-signed certificates, keep certificate verification enabled by default and enable **Insecure TLS** only for that self-signed endpoint. The same setting is available as `SPEEDTEST_TLS_INSECURE=true` for environment-based deployments.

## Booked Speed Configuration

To enable color coding, tell DOCSight your contracted speeds:

- **Settings UI**: Set "Booked Download" and "Booked Upload" (in Mbit/s) under **Settings > Connection > Provider and plan**
- **Environment variables**: `BOOKED_DOWNLOAD=250` and `BOOKED_UPLOAD=40`
- **Auto-detection**: Some modems (Fritz!Box, CM3500) report provisioned speeds automatically

The latest complete result also feeds the [Gaming Quality Index](Features-Gaming-Quality).
