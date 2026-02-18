# BQM Integration

DOCSight can fetch and archive daily broadband quality graphs from [ThinkBroadband BQM](https://www.thinkbroadband.com/broadband/monitoring/quality).

## What is BQM?

ThinkBroadband's Broadband Quality Monitor is an external service that measures your connection's latency, packet loss, and jitter from outside your network. This complements DOCSight's internal DOCSIS monitoring by showing what your connection looks like from the internet's perspective.

## Setup

1. Create a free BQM account at [thinkbroadband.com](https://www.thinkbroadband.com/broadband/monitoring/quality)
2. Get your BQM share URL (the `.png` graph link)
3. In DOCSight Settings, expand **ThinkBroadband BQM**
4. Enter your BQM share URL
5. Save

DOCSight fetches the graph daily and stores it for historical browsing.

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

- Auto-refreshes every **5 minutes** while the BQM view is active
- Shows a **Live** badge and last-updated timestamp
- Falls back gracefully to the cached daily image if the live fetch fails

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
