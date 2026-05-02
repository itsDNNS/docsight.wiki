# BQM Integration

DOCSight can fetch ThinkBroadband BQM data from public CSV share URLs and can still archive legacy PNG graph URLs from [ThinkBroadband BQM](https://www.thinkbroadband.com/broadband/monitoring/quality).

![BQM Graphs](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/bqm.png)

## What is BQM?

ThinkBroadband's Broadband Quality Monitor is an external service that measures your connection's latency, packet loss, and jitter from outside your network. This complements DOCSight's internal DOCSIS monitoring by showing what your connection looks like from the internet's perspective.

## Setup

1. Create a free BQM account at [thinkbroadband.com](https://www.thinkbroadband.com/broadband/monitoring/quality)
2. Get your public BQM share URL. Use the CSV share URL when available; PNG graph URLs remain supported as a legacy fallback.
3. In DOCSight Settings, expand **ThinkBroadband BQM**
4. Enter your BQM share URL
5. Save

With CSV URLs, DOCSight stores parsed latency and packet-loss rows. With PNG URLs, DOCSight fetches the graph daily and stores it for historical browsing.

## Calendar View

The BQM view shows a **month calendar grid** for navigating archived graphs:

- **Day cells** with a purple dot indicate dates that have BQM data
- **Today** is highlighted with a ring indicator
- **Selected date** is highlighted with a filled background
- Click any day with data to load that graph

### Quick Navigation

- **Today** / **Yesterday** buttons for fast access
- **Month navigation** arrows to browse previous months

### Live Refresh

When viewing today's date, DOCSight fetches a **live graph** directly from ThinkBroadband instead of showing the daily archive. The live image:

- Auto-refreshes approximately every **15–17 minutes** while the BQM view is active
- Shows a **Live** badge and last-updated timestamp
- Falls back gracefully to the cached daily image if the live fetch fails

> **Polling jitter:** Each refresh cycle adds a random offset of 0–120 seconds to the 15-minute base interval. This prevents multiple DOCSight instances (or browser tabs) from hitting ThinkBroadband at the exact same moment, reducing server load and avoiding rate limiting.

### Daily Collection Spread

DOCSight collects the daily BQM data once per day at the configured time (default: `02:00`). To avoid all instances requesting BQM data simultaneously, each instance applies a **random spread offset of 0–120 minutes** on startup. This offset is added to the configured collection time and remains constant for the lifetime of the process.

For example, with the default `02:00` collection time, different instances will collect between `02:00` and `04:00`.

> **Note:** The spread offset only affects _when_ the graph is fetched, not which date the graph is stored as. Graphs collected before 12:00 are always stored as the previous day's date, regardless of the offset.

### Slideshow / Auto-Play

Browse through multiple days automatically:

1. **Select a range**: Click a date, then **Shift+click** another date to highlight a range
2. **Play**: Click the play button (or press **Space**) to start stepping through available dates
3. **Speed**: Choose 1s, 2s, or 5s per image
4. **Pause/Resume**: Click play again or press **Space**
5. **Stop**: Click stop or press **Escape** to reset

**Keyboard shortcuts** (when BQM view is active):

| Key | Action |
|---|---|
| Space | Play / Pause slideshow |
| Escape | Stop slideshow |
| Left Arrow | Previous frame (pauses if playing) |
| Right Arrow | Next frame (pauses if playing) |

### Cross-View Date Linking

When you select a date range in Signal Trends or the Incident Journal timeline, switching to the BQM view pre-selects that same range in the calendar. This makes it easy to correlate DOCSIS signal issues with external quality data.
