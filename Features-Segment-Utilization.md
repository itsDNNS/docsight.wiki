# Cable Segment Utilization

The Cable Segment Utilization feature monitors the shared DOCSIS cable segment load on FRITZ!Box cable modems. It shows both the total segment utilization (across all customers on your cable segment) and your own device's share, in both downstream and upstream directions.

> **Availability:** FRITZ!Box cable modems with FRITZ!OS 8.20 or newer on supported cable firmware. The feature is enabled by default when a FRITZ!Box is configured and can be turned off in **Settings > Extensions** or with `SEGMENT_UTILIZATION_ENABLED=false`. [Demo Mode](Features-Demo-Mode) also seeds a week of sample data.

## Why This Matters

Cable internet is a shared medium -- you share bandwidth with your neighbors on the same cable segment. When the segment is heavily loaded during peak hours (typically evenings), everyone's speeds suffer. This feature lets you:

- **See peak-hour congestion** -- Identify when your segment is overloaded
- **Correlate slowdowns** -- Compare segment load with your signal quality and speedtest results
- **Build evidence** -- Document systematic oversubscription for ISP complaints

## What You See

### KPI Cards

Three cards at the top show the current state:

| Card | Description |
|---|---|
| **Downstream Total** | Network-wide downstream utilization (%) with min/avg/max stats |
| **Upstream Total** | Network-wide upstream utilization (%) with min/avg/max stats |
| **Status** | Polling state and sample count |

### Time-Series Charts

Two charts show utilization over time:

- **Downstream Utilization** -- Total segment load (solid purple) vs. your own share (dashed indigo)
- **Upstream Utilization** -- Total segment load (solid purple) vs. your own share (dashed indigo)

Points sit on a time axis, so the horizontal spacing follows the time between readings. Hovering a chart marks the total and own-share values with dots, and the tooltip shows date and time in every range. A longer pause in the readings breaks the line and shows as a hatched **No data** band, as in [Signal Trends](Features-Signal-Trends#charts). The 5- and 15-minute averages of older data (see [Data Retention](#data-retention)) do not count as pauses.

In longer ranges, several minutes can share one pixel. To read a short peak, drag across a chart to zoom in; the time axis then shows the times of the visible interval. Double-click the chart or select **Reset Zoom** to return to the full range. Changing the time range resets the zoom of both charts.

### Time Ranges

| Range | Description |
|---|---|
| **24h** | Last 24 hours with full detail |
| **7d** | Last 7 days |
| **30d** | Last 30 days |
| **All** | Complete history (default) |

### Saturation Events

Below the charts, **Segment Saturation Events** lists periods where downstream or upstream load stayed at or above the threshold (80% for at least 3 minutes by default). Each event shows its direction, duration, peak total load, your own peak share, the peak load caused by neighbors, and a confidence rating. Events are stored before samples are downsampled, so peaks remain visible after aggregation. An event that is still running when samples are downsampled keeps its raw samples until it has ended, so it is stored once with its full start and end.

**Open in correlation** switches to [Correlation Analysis](Features-Correlation-Analysis) with the smallest range that still contains the whole event: **1d**, **2d**, **3d**, or **7d**. The action is offered for events from the last seven days.

## Correlation Integration

Segment utilization data is included in the [Correlation Analysis](Features-Correlation-Analysis) timeline. This lets you overlay segment load alongside signal metrics, speedtest results, and events to identify patterns.

## Data Collection

- **Source:** FRITZ!Box monitoring API (`/api/v0/monitor/segment/0`)
- **Poll interval:** every 5 minutes; each poll stores the FRITZ!Box's own per-sample history, usually one sample per minute
- **Authentication:** Uses your existing FRITZ!Box credentials
- **Backfill:** Missed samples are retroactively collected from the modem's history buffer

### Data Retention

| Age | Granularity |
|---|---|
| 0-7 days | Raw samples (usually one per minute) |
| 7-30 days | 5-minute averages |
| 30-365 days | 15-minute averages |
| >365 days | Automatically deleted, including saturation events that ended before then |

## Accuracy Note

Values are estimates provided by the FRITZ!Box. They reflect the modem's view of segment load, which may differ from actual CMTS-level measurements.

### Comparing with the FRITZ!Box interface

The stored values match the per-minute values of the FRITZ!Box API. The FRITZ!Box interface (**Kabel-Informationen > Netzauslastung** in the German interface) shows up to one day as 15-minute bars, each the average of its quarter hour. DOCSight charts every per-minute reading, so short peaks look higher in DOCSight. For example, eight minutes between 89 and 95% can appear on the FRITZ!Box as a bar of about 80%, close to the 81% average of that quarter hour.

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/fritzbox/segment-utilization?range=24h` | Samples, latest value, and statistics |
| GET | `/api/fritzbox/segment-utilization/range?start=<ISO>&end=<ISO>` | Range query for correlation |
| GET | `/api/fritzbox/segment-utilization/events?range=7d&threshold=80&min_minutes=3` | Detected saturation events (`threshold` 1–100 %, `min_minutes` 1–1440) |

See [API Reference](API-Reference) for full details.

## Related

- [Dashboard](Features-Dashboard)
- [Correlation Analysis](Features-Correlation-Analysis)
- [FRITZ!Box Modem Page](Modem-FRITZ!Box)
