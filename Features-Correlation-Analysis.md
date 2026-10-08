# Correlation Analysis

The Correlation Analysis view puts modem signal data, speed tests, detected events, Smart Capture actions, Connection Monitor reachability, cable segment load, and outdoor temperature on one time axis. Use it to see whether a slowdown, outage, or packet-loss window lines up with a signal problem.

Correlation appears in the navigation once at least one comparison source is available: [Speedtest Tracker](Features-Speedtest), [BQM](Features-BQM), or the [Connection Monitor](Features-Connection-Monitor).

## Sources

| Source | Data shown | Requires |
|---|---|---|
| **Modem** | Signal state, DS power, US (TX) power, DS SNR, uncorrectable errors per interval | Always available with a DOCSIS modem |
| **Speedtest** | Download/upload speed, ping, jitter | [Speedtest Tracker](Speedtest-Tracker-Setup) |
| **Events** | Health changes, power shifts, SNR drops, modulation changes, error spikes, and more | Always available |
| **Smart Capture** | Speed tests triggered by signal events | [Smart Capture](Features-Smart-Capture) |
| **Reachability** | Observed Connection Monitor coverage per interval: OK, degraded, down, or unknown | [Connection Monitor](Features-Connection-Monitor) |
| **Segment load** | FRITZ!Box downstream and upstream segment utilization | [Segment Utilization](Features-Segment-Utilization) |
| **Temperature** | Outdoor temperature | [Weather](Features-Weather) |

Every source is an **independent observation**. A speed test is a single measurement at its own timestamp; it does not establish availability between tests, and DOCSight does not assign the signal health of a nearby modem snapshot to it. Read the sources side by side and look for overlap in time.

## Time ranges

Select **1h**, **6h**, **1d** (default), **2d**, **3d**, **7d**, **30d**, or **90d**. Drag across the chart to zoom into a window; use the reset button to return to the full range.

> **Main branch (`latest`):** the arrows **‹ ›** next to the range tabs move the window into the past and back, as in [Signal Trends](Features-Signal-Trends#time-ranges). Every source, the channel status track, **Use as evidence**, **Save as case** and the CSV export follow the window that is shown. The end is part of the link (`#correlation?range=1d&end=…`), and a sideways swipe on the chart steps the window on phones.

## Chart

> **Main branch (`latest`):** each source has its own lane with its own scale below the main signal band. In the `v2026-09-16.1` release, speed tests, errors, segment load, and events are overlaid on the main chart's axes, and only reachability has its own lane. On phones (`main`), press and hold the chart to read values; a quick sideways swipe moves the window (see [Time ranges](#time-ranges)).

![Correlation view in the former layout](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/correlation.png)

*Screenshot of the former overlay chart, captured with synthetic demo data. It does not show the lanes described below.*

The **main band** shows DS power, US power, and SNR, plus the outdoor temperature when weather data exists. Below it, every source with data in the range gets its own lane, in this order:

| Lane | Shows |
|---|---|
| **Signal state** | The modem's health rating over time, as colored segments |
| **Uncorrectable errors per interval** | New uncorrectable errors between snapshots, with their own scale |
| **Speedtests (Mbps) · single measurements** | Download and upload as individual points with their own Mbps scale |
| **Segment load (%)** | FRITZ!Box segment utilization on a 0–100 % scale |
| **Events · ○ info △ warning ◇ critical** | Event markers by severity; select a marker for details |
| **Reachability · gaps unknown** | Connection Monitor buckets; activate the lane to open the Connection Monitor details |

Hidden sources take no space. Toggle series and lanes in the legend; the events entry also filters by event type. A shared crosshair and tooltip cover the main band and every lane, so you can read all values at one moment.

Below the chart, *Channel status in this period* shows the per-channel [status matrix](Features-Channel-Timeline#status-mode) for the same range (`main` only).

## Use as evidence

> **Main branch (`latest`)**

**Save as case** (`main`) adds the visible window to an existing case or starts a new case with it, using the same dialog as the Event Log.

**Use as evidence** opens the [Evidence Journey](Features-Evidence-Journey) for the visible window: the selected range, or the zoomed window if you zoomed in. The Evidence Journey then checks which evidence is ready for exactly that period.

## Unified timeline

Below the chart, a table lists the data points from all sources in chronological order:

- **Modem entries:** health badge, DS SNR, power levels, error counts
- **Speedtest entries:** download/upload speed, ping, jitter
- **Event entries:** severity badge, type, and message
- **Smart Capture entries:** the triggered speed test

## Export

- **PNG** saves the current chart image.
- **CSV** downloads the correlation data, including reachability buckets, for further analysis in a spreadsheet or as an attachment to an ISP complaint. Cells that start with formula characters are escaped.

## Typical patterns

**Evening congestion:** Speed drops consistently between 18:00 and 23:00, but the signal state stays green. This suggests ISP-side capacity issues rather than a cable problem. A rising **segment load** lane at the same time supports that reading on FRITZ!Box modems, and a [BNetzA measurement campaign](Features-BNetzA) during these hours strengthens your case.

**Signal problems at the same time as slow speed tests:** Speed tests that coincide with SNR drops, power shifts, or a red signal state point to a physical cable problem (loose connector, water ingress, faulty amplifier). The [Event Log](Features-Event-Log) shows the exact threshold crossings.

**Reachability gaps without signal changes:** Packet loss or outages in the reachability lane while the signal stays good can indicate problems beyond the cable segment, such as routing or peering. Compare the affected [Connection Monitor](Features-Connection-Monitor) targets.

## API

`GET /api/correlation?hours=24&sources=modem,speedtest,events,capture` returns the unified timeline. `hours` is clamped to 1–2160 (90 days). `sources` is a comma-separated subset of `modem`, `speedtest`, `events`, `bnetz`, `capture`, and `segment`; unknown or empty values select all sources. Each entry describes its own source observation.
