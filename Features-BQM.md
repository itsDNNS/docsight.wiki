# BQM Integration

DOCSight can collect ThinkBroadband BQM data from public CSV share URLs and can still archive legacy PNG graph URLs from [ThinkBroadband BQM](https://www.thinkbroadband.com/broadband/monitoring/quality).

![BQM view](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/bqm.png)

*Captured with synthetic demo data.*

## What is BQM?

ThinkBroadband's Broadband Quality Monitor measures latency, packet loss, and jitter from outside your network. It complements DOCSight's internal DOCSIS monitoring by showing what your connection looks like from the internet's perspective.

## Recommended setup: CSV Yesterday

Use a **CSV Yesterday** share URL for daily collection. This gives DOCSight parsed latency and packet-loss data for interactive charts.

1. Create a free BQM account at [thinkbroadband.com](https://www.thinkbroadband.com/broadband/monitoring/quality).
2. Open your BQM share options.
3. Copy the **CSV Yesterday** share URL.
4. In DOCSight Settings, expand **ThinkBroadband BQM** (under **Measurement sources**).
5. Paste the CSV Yesterday URL into **Share URL**.
6. Set the daily collection time.
7. Save.

After saving a new BQM URL, DOCSight immediately tries one initial fetch. After that it collects once per day at the configured time. PNG links remain supported only for legacy image mode, and only as ThinkBroadband share links; DOCSight does not follow redirects and refuses images larger than 5 MB.

**Do not use CSV Live for daily collection.** CSV Live is useful for spot checks, but daily history should use CSV Yesterday so DOCSight stores a stable completed day.

## Import existing history

If you want more history before the daily collector takes over, use the CSV bulk import.

1. Open **BQM Graphs**.
2. Click **Import**.
3. Add ThinkBroadband CSV exports.
4. Use the 12-month CSV export when you want a larger initial history.
5. Review the import preview.
6. Import only when the validation state is clean.

DOCSight stores imported CSV rows in the same chart data store as daily collection. Duplicate timestamps are ignored, so re-importing an already loaded period is safe.

## Legacy PNG image import

If you already have saved BQM graph images, DOCSight can still import them as legacy evidence:

1. Open **BQM Graphs**.
2. Click **Import**.
3. Drag in PNG/JPEG images or use **Browse BQM images**.
4. Review the preview table before importing.
5. Fill in any missing dates detected from filenames.
6. Import only when the inline validation state says the images are ready.

Unsupported file types and missing dates stay visible inside the modal. The import action remains disabled until every selected image has a usable date.

## Calendar and charts

The BQM view shows a month calendar for navigating collected data:

- Day cells with data are marked.
- Today is highlighted.
- The selected date is highlighted.
- Click a day with CSV data to load an interactive chart.
- Click a day with only legacy PNG data to load the archived image.
- Use **Today**, **Yesterday**, **7d**, **30d**, and **1y** shortcuts for common ranges. The shortcut that matches the shown range stays highlighted, and multi-day charts label the time axis with dates as well as times.

The chart or image sits in the same frame as the Smokeping graphs: the title and the day or range it covers above, the graph on a calm surface, and the source below.

## Live and cached status

When viewing today's date, DOCSight can fetch a live PNG directly from ThinkBroadband. The live image:

- auto-refreshes approximately every 15 to 17 minutes while the BQM view is active;
- shows a **Live** status only when the image really came from a live request;
- labels cached PNG fallback separately if the live request fails.

This avoids presenting cached data as live freshness.

> **Polling jitter:** Each refresh cycle adds a random offset of 0 to 120 seconds to the 15-minute base interval. This prevents multiple DOCSight instances or browser tabs from hitting ThinkBroadband at the exact same moment.

## Daily collection and restarts

DOCSight collects daily BQM data once per day at the configured time, defaulting to `02:00`. To avoid all instances requesting BQM data simultaneously, each instance applies a random spread offset of 0 to 120 minutes on startup.

DOCSight records the last successful BQM collection in persistent metadata. If the app restarts after successfully collecting a target day, it does not fetch that same target day again.

Longer offline gaps are not silently backfilled by the daily collector. Use CSV bulk import for older missing periods.

## Cross-view date linking

When you select a date range in Signal Trends or the Incident Journal timeline, switching to the BQM view pre-selects that same range in the calendar. This makes it easy to correlate DOCSIS signal issues with external quality data.
