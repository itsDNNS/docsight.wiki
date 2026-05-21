# Speedtest Integration

Connect DOCSight to a self-hosted [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker) instance to track your actual internet speed alongside DOCSIS signal data.

![Speedtest Tracker](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/speedtest.png)

## What You Get

### Dashboard Card

The speed card on the dashboard shows your latest result with color coding against your booked tariff:

| Download ratio | Color | Meaning |
|---|---|---|
| 80% or more | Green | Getting what you pay for |
| 50-79% | Amber | Below expected, worth monitoring |
| Below 50% | Red | Significant underperformance |

The same logic applies to upload. If no booked speed is configured, the card defaults to green.

### Speedtest History

A sortable table showing all results with download/upload speed, ping, jitter, packet loss, and Ookla server ID. Hover over the server ID to see the full server name. Poor results are automatically highlighted.

Use the date range filter above the table to narrow down to a specific period.

### Speed Chart

A line chart showing download and upload speed over time. Useful for spotting patterns like evening slowdowns (congestion) or sustained degradation.

## How Caching Works

DOCSight syncs results from your Speedtest Tracker instance and caches them locally in SQLite:

1. **First sync**: Pulls up to 2,000 historical results
2. **Subsequent syncs**: Only fetches results newer than the last cached ID (delta sync)
3. **Poll interval**: Checks for new results every 5 minutes (300 seconds)
4. **Dashboard**: The latest result is always fetched fresh, independent of the cache

This keeps the speedtest view fast even with thousands of results.

## Correlation with Signal Data

Speedtest results appear in the [Correlation Analysis](Features-Correlation-Analysis) timeline. For each speed test, DOCSight finds the closest modem snapshot (within 2 hours) and shows the signal health at the time of the test. This makes it easy to prove that a speed drop coincided with signal degradation.

## Smart Capture

Speedtests can be triggered automatically when DOCSight detects signal degradation. Smart Capture monitors for events like modulation downgrades or SNR drops and fires a speedtest at the exact moment the problem occurs. See [Smart Capture](Features-Smart-Capture) for configuration and details.

## Setup

See [Speedtest Tracker Setup](Speedtest-Tracker-Setup) for connection instructions (URL, API token, and HTTPS/self-signed certificate options).

DOCSight also includes a guided setup dialog for Speedtest Tracker. It explains the required URL/token, offers a copyable configuration hint, links directly to the Speedtest module settings panel, and points you to the real Settings test path. The setup dialog uses neutral validation guidance; it does not show a success state until the configured connection has been tested in Settings.

For local HTTPS Speedtest Tracker instances with self-signed certificates, keep certificate verification enabled by default and enable **Insecure TLS** only for that self-signed endpoint. The same setting is available as `SPEEDTEST_TLS_INSECURE=true` for environment-based deployments.

## Booked Speed Configuration

To enable color coding, tell DOCSight your contracted speeds:

- **Settings UI**: Set "Booked Download" and "Booked Upload" (in Mbit/s) under Integrations
- **Environment variables**: `BOOKED_DOWNLOAD=250` and `BOOKED_UPLOAD=40`
- **Auto-detection**: Some modems (Fritz!Box, CM3500) report provisioned speeds automatically
