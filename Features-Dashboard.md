# Dashboard

The Live Dashboard is your primary view into your cable connection's health.

## Health Banner

At the top, a color-coded health assessment gives you an instant overview:
- 🟢 **Good**: Everything within ideal parameters
- 🟡 **Marginal**: Some values outside ideal range, with specific explanations
- 🔴 **Poor**: Critical issues detected, with actionable recommendations

The banner lists every issue found (e.g., "Upstream power elevated," "High uncorrectable error count") with a plain-language explanation.

## Gaming Quality Badge

When enabled in Settings, a colored badge appears in the hero card showing your connection's gaming readiness as an A-F grade. Hover for the numeric score. See [Gaming Quality Index](Features-Gaming-Quality) for details.

## Metric Cards

Four expandable cards show your key metrics:

| Card | What it shows |
|---|---|
| **↓ Downstream** | Signal level (dBmV) and signal clarity/SNR (dB) with visual range bars |
| **↑ Upstream** | Transmit power (dBmV) and theoretical upstream capacity (Mbit/s) |
| **⚠ Errors** | Uncorrectable and correctable error counts |
| **⚡ Speed** | Latest speedtest result (download, upload, ping, jitter) with color coding |

Click any card to expand it and see per-channel details.

### Speed Card Colors

The speed card automatically compares your actual speed against your booked speed (from Fritz!Box connection info or manual settings):
- 🟢 ≥ 80% of booked speed
- 🟡 50-80% of booked speed
- 🔴 < 50% of booked speed

## Channel Details

Below the metric cards, expandable sections show:
- **Downstream Channels**: All DS channels grouped by DOCSIS version, with per-channel health indicators
- **Upstream Channels**: All US channels with per-channel theoretical bitrate (e.g. "30.72 Mbit/s" for 64-QAM) and warnings for individual issues. Bitrate cells turn amber/red when modulation degrades.

## Event Widget

The 5 most recent events from the last 24 hours appear below the health banner. See [Event Log](Features-Event-Log) for details.

## Date Navigation

Use the date navigator in the topbar to browse historical snapshots. Navigate by day to see how your connection looked at any point in the past.

## Manual Poll

Click the refresh button to trigger an immediate poll of your modem and/or speedtest tracker, without waiting for the next scheduled poll.
