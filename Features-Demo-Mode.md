# Demo Mode

Demo Mode lets you explore the full DOCSight dashboard without a real cable modem. It generates 9 months of realistic DOCSIS data so you can evaluate the UI, test integrations, or use it for development.

## Quick Start

```bash
docker run -d --name docsight-demo -p 8765:8765 -e DEMO_MODE=true ghcr.io/itsdnns/docsight:stable
```

Open `http://localhost:8765`. No setup wizard, no credentials needed.

On a fresh instance without `DEMO_MODE`, the first-run page also offers **View demo – without your own modem data**, which seeds the same demo on that instance.

## What Gets Generated

Demo Mode seeds the database with comprehensive synthetic data on first start:

### Signal Data (270 days, 15-min intervals)

- **25 downstream channels** (24 SC-QAM + 1 OFDM) and **5 upstream channels** (4 SC-QAM + 1 OFDMA)
- **Diurnal cycle**: Power drifts by about 0.5 dBmV over 12-hour periods (simulating temperature effects on cable attenuation)
- **Seasonal drift**: Slow 0.3 dBmV variation over ~45-day cycles
- **Bad periods**: Every 10 days, a 2-8 AM window with SNR drops (2-5 dB), elevated power, and uncorrectable error spikes
- **Error accumulation**: Correctable errors grow slowly (0-5 per poll), uncorrectable errors are rare (2% chance per poll) but spike during bad periods

### Speedtest Results (~690 results over 270 days)

Up to 3 tests per day (about 15% skipped) with realistic patterns:
- **Normal**: 220-265 Mbps download, 35-42 Mbps upload, 8-15 ms ping
- **Bad periods**: 150-200 Mbps download, 15-35 ms ping
- **Server rotation**: Results cycle through 3 Ookla servers

### BNetzA Campaigns (9 campaigns)

Monthly measurement campaigns over 270 days. 3 campaigns intentionally show "deviation" verdicts (download below 200 Mbps, upload below 30 Mbps) to demonstrate the complaint workflow.

### Incident Journal (12 entries, 3 incident groups)

Pre-written entries covering common scenarios: initial setup notes, seasonal drift observations, ISP upgrade, channel drops, noise issues, maintenance windows, firmware updates, speed complaints. Organized into 3 incident containers ("Seasonal Signal Drift", "Upstream Noise Issue", "Firmware Update Issues").

### BQM Quality Graphs (30 days)

Procedurally generated PNG quality graphs with green/yellow/red latency bands.

### Events (30+ entries)

Health changes, power shifts, SNR drops, channel changes, and error spikes spread across the 270-day history.

### Connection Monitor (7 days)

Samples every 10 seconds for three targets (Gateway, Cloudflare DNS, Google DNS) with three evening outages of two, three, and eight minutes, plus outage, packet-loss, and manual traceroutes. This feeds the [Connection Monitor](Features-Connection-Monitor) view and the reachability lane in [Correlation Analysis](Features-Correlation-Analysis).

### Weather (270 days)

Hourly outdoor temperature with seasonal patterns for the temperature overlay.

### Cable segment utilization (7 days)

> **Main branch (`latest`):** not seeded in the `v2026-09-16.1` release.

One-minute FRITZ!Box segment samples with evening peaks around 20:30 local time, higher load on weekends, and three saturated evenings (1, 3, and 5 days ago, about 20:00–21:15) above 90% downstream load. Saturated evenings stay whole regardless of when the demo was seeded. The data appears in [Segment Utilization](Features-Segment-Utilization) and in the segment lane of [Correlation Analysis](Features-Correlation-Analysis). The Segment Utilization view is shown while the demo uses the default FRITZ!Box modem type.

## Integrations in Demo Mode

- **MQTT**: If configured, demo data is published to your broker with Home Assistant auto-discovery. Useful for testing HA dashboards.
- **Speedtest/BQM/Smokeping**: Simulated, no external services needed.
- All features work: Correlation Analysis, LLM Export, Filing a Complaint, Backup & Restore.

## Device Info

The demo modem reports itself as:

| Field | Value |
|---|---|
| Manufacturer | DOCSight |
| Model | Demo Router |
| Software | Demo v2.0 |
| Connection | 250/40 Mbit/s Cable |

## Switching to Real Monitoring

All demo rows are marked with `is_demo=1` in the database. The demo banner on Home offers:

- **Connect own modem:** removes the demo data and opens the setup wizard's modem connection step.
- **Exit demo:** removes the demo data and returns to the first-run page.

Both keep journal entries and incidents you created yourself. You can also call `POST /api/demo/migrate`. When the instance runs with `DEMO_MODE=true`, the banner says that demo mode is enforced and cannot be disabled from the UI; remove the environment variable instead.
