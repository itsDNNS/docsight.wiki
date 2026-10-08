# Signal Trends

Interactive charts showing your connection quality over time. Each chart includes colored reference zones based on VFKD (Vodafone Kabel Deutschland) guidelines so you can immediately see when values leave the safe range.

![Signal Trends in the former sidebar layout](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/trends.png)

*Screenshot of the former layout, captured with synthetic demo data; the range tabs have changed since then.*

## Time Ranges

Choose **1h**, **6h**, **1d** (default), **2d**, **3d**, **7d**, **30d**, or **90d**. Every range shows the stored polls in that window (every 15 minutes by default). When [Weather](Features-Weather) data is available, a temperature overlay can be toggled on (on `main`, it starts hidden).

If the selected range has no data, the view explains why and offers the longest range, a modem connection check, or a retry when loading failed.

If you need to compare two distinct periods instead of one rolling range, use [Before/After Comparison](Features-Before-After-Comparison). That view adds presets, side-by-side summaries, and complaint-ready evidence export.

Chart times are placed in the time zone configured in DOCSight and axis labels use the selected UI language (`main`), independent of the browser's time zone.

> **Main branch (`latest`):** the arrows **‹ ›** next to the range tabs move the window back and forward by its own length, so **1d** steps one day at a time. A window in the past shows a **Past period** line with its span and a **Back to now** button; picking another range keeps the end. The end is part of the link (`#trends?range=1d&end=2026-10-05T20:00`, wall-clock time in DOCSight's zone), so a past window can be bookmarked or shared. On phones, swipe a chart sideways: right for earlier, left for later.

## Charts

> **Main branch (`latest`):** points sit on a time axis. When DOCSight did not poll for a while (container stopped, modem unreachable), the line breaks and the pause shows as a hatched **No data** band with its length, instead of a line drawn straight across it. A chart with a single reading shows it as a dot.

> **Main branch (`latest`):** power and SNR charts show target bands (good, tolerated, marginal, critical) behind the line instead of single threshold lines, with a legend above the charts. Charts with many points use the full width and move their outer axis labels inward.

### Downstream Power (dBmV)

Shows your received signal level. Too low means weak signal, too high means overload.

| Zone | 256QAM (DOCSIS 3.0) | 1024/4096QAM (DOCSIS 3.1) |
|---|---|---|
| **Green** (good) | -3.9 to +13.0 dBmV | -1.9 to +15.0 dBmV |
| **Amber** (tolerated) | -5.9 to +18.0 dBmV | -3.9 to +20.0 dBmV |
| **Red** (critical) | below -8.0 or above +20.0 | below -6.0 or above +22.0 |

**What to do**: Sustained values outside the green zone usually indicate a cable or amplifier problem. If all channels drift together, the cause is likely before the splitter. If only some channels are affected, check individual connectors.

### Upstream Power (dBmV)

Shows your modem's transmit power. Higher values mean the modem is compensating for signal loss on the return path.

| Zone | EuroDOCSIS 3.0 | DOCSIS 3.1 |
|---|---|---|
| **Green** (good) | 41.1 to 47.0 dBmV | 44.1 to 47.0 dBmV |
| **Amber** (tolerated) | 37.1 to 51.0 dBmV | 40.1 to 48.0 dBmV |
| **Red** (critical) | below 35.0 or above 53.0 | below 38.0 or above 50.0 |

**What to do**: Upstream power creeping upward over days or weeks suggests increasing cable attenuation, often caused by corroding connectors or water ingress. Sudden jumps may indicate a splitter or amplifier failure.

### SNR / MER (dB)

Signal-to-Noise Ratio (or Modulation Error Ratio). Higher is better. Dropping SNR means more noise on your line.

| Zone | 256QAM | 1024QAM | 4096QAM (OFDM) |
|---|---|---|---|
| **Green** (good) | above 33.0 dB | above 39.0 dB | above 40.0 dB |
| **Amber** (warning) | 30.0 to 33.0 dB | 36.0 to 39.0 dB | 36.0 to 40.0 dB |
| **Red** (critical) | below 30.0 dB | below 36.0 dB | below 36.0 dB |

**What to do**: Evening SNR dips (18:00-23:00) often indicate neighborhood congestion on shared cable segments. Persistent low SNR across all channels points to ingress noise, typically from loose connectors or damaged shielding.

### Errors

Correctable (FEC) and uncorrectable error counts as stacked bars. These are raw modem counters and may be cumulative since the modem restarted.

- **Correctable errors** are normal in small numbers. They indicate noise that the modem's Forward Error Correction can handle.
- **Uncorrectable errors** mean data was lost and had to be retransmitted. Growth over time is more informative than a single cumulative total. Spikes of 1,000+ between polls trigger an [Event Log](Features-Event-Log) entry.

Some modems report only one counter type on particular channel families. DOCSight preserves every reported raw counter, but calculates the dashboard's uncorrectable-error share only from channels that report both counter types. Missing counters remain unknown rather than being treated as zero.

> **Main branch (`latest`):** the errors chart shows **new uncorrectable errors per interval** instead of the cumulative counter: every 5 minutes for 1h, 15 minutes for 6h, hourly for 1d, and up to one bar per day for 30d and 90d. A counter that drops after a modem restart counts its new value. Intervals without readings stay empty.

**What to do**: If uncorrectable errors consistently appear on the same channel(s), use the [Channel Timeline](Features-Channel-Timeline) to identify the affected frequency. This helps your ISP's technician pinpoint the source of interference.

## Chart Zoom

Click the expand icon in the top-right corner of any chart to open a full-screen modal with a re-rendered, larger version. Same reference zones apply. Close with Escape or clicking outside.

## Hover Tooltips

Hover over any data point to see the exact value and timestamp. Useful for finding the precise moment when a threshold was crossed.

> **Main branch (`latest`):** on phones, press and hold a chart to see the tooltip, then slide along the values without scrolling the page. A quick vertical swipe still scrolls; a quick sideways swipe moves the window back or forward (see [Time Ranges](#time-ranges)).

## Snapshot of a Point

> **Main branch (`latest`)**

Click a point in any Trends chart (or the channel timeline's power chart) to open the snapshot taken closest to that time, in a side panel (a sheet on phones):

- time and health of the snapshot, and the reasons for any health other than good
- DS power, DS SNR, US power, and the **new uncorrectable errors** since the snapshot before
- the four weakest downstream channels

**‹ ›** step to the previous or next snapshot. **Open channel N** opens the weakest channel's timeline, **Add to case…** adds the snapshot's day to a case, and **Copy as text** copies a short summary for a support ticket.
