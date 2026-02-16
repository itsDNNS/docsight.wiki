# Channel Timeline

The Channel Timeline view lets you track individual channel metrics over time. Select any downstream or upstream channel to see its historical performance.

## Downstream Channels

For DS channels, you get:
- **Power & SNR chart** (dual-axis line chart)
- **Error History** (correctable + uncorrectable errors as bar chart)
- **Modulation badge** showing current modulation (e.g. 256QAM)

## Upstream Channels

For US channels, you get:
- **Power chart** with VFKD reference zones
- **Modulation timeline** showing modulation changes over time

> US channels don't report error counters on the Fritz!Box, so no error chart is shown.

## Modulation Timeline

When a channel's modulation changes, the timeline shows each change as a color-coded segment:

| Color | Meaning |
|-------|---------|
| 🟢 Green | Upgrade (e.g. 16QAM -> 64QAM) |
| 🔴 Red | Downgrade (e.g. 64QAM -> 16QAM) |
| 🔵 Cyan | Stable / initial value |

This makes it easy to spot when your ISP's CMTS is struggling with your return path.

## Time Ranges

Choose from:
- **1 Day** -- detailed intraday view
- **3 Days** -- short-term trends
- **7 Days** -- weekly overview (default)
- **30 Days** -- monthly perspective

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/channels` | List all current DS and US channels |
| `GET /api/channel-history?channel_id=X&direction=ds\|us&days=7` | Per-channel time series data |

*Added in v2026-02-13.2*
