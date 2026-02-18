# Speedtest Integration

Connect DOCSight to a self-hosted [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker) instance to track your actual internet speed alongside DOCSIS signal data.

## What You Get

- **Dashboard Card**: Latest speed test result with color-coded health (green/yellow/red vs. booked speed)
- **Overview Chart**: Speed history visualized over time
- **Sortable History Table**: All results with server ID, download, upload, ping, and jitter
- **Server Tracking**: Each result shows the Ookla server ID used for the test (hover for full server name)
- **Anomaly Highlighting**: Poor results automatically highlighted in the table
- **Client-Side Date Filtering**: Filter results by date range
- **Incremental Caching**: Results cached locally in SQLite for fast loading

## Setup

See [Speedtest Tracker Setup](Speedtest-Tracker-Setup) for connection instructions.

## How Caching Works

DOCSight fetches all results from Speedtest Tracker on first load and caches them in SQLite. After that, only new results are fetched (delta sync). This keeps the speedtest view fast even with thousands of results.
