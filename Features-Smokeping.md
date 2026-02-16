# Smokeping Integration

DOCSight can display live latency graphs from your [Smokeping](https://oss.oetiker.ch/smokeping/) instance, giving you network latency data alongside your DOCSIS signal metrics.

## What is Smokeping?

Smokeping is a latency measurement tool that sends pings to configured targets and visualizes the results as graphs showing latency, jitter, and packet loss over time. When combined with DOCSight's DOCSIS monitoring, you can correlate signal degradation with actual network performance issues.

## Setup

1. Install and configure **Smokeping** on your network (e.g. as a Docker container)
2. Note the **base URL** of your Smokeping web interface (e.g. `http://192.168.178.15:8067/smokeping`)
3. In DOCSight Settings, expand **Smokeping**
4. Enter the Smokeping **URL** and your **target names** (comma-separated, e.g. `Global.Google, Vodafone.Hop2`)
5. Save

## Configuration

| Variable | Default | Description |
|---|---|---|
| `SMOKEPING_URL` | | Base URL of your Smokeping instance (without `/cache/`) |
| `SMOKEPING_TARGETS` | | Comma-separated list of targets (e.g. `Global.Google, Vodafone.Hop2`) |

Target names must match the hierarchy in your Smokeping configuration. For example, if your Smokeping has a target `Global > Google`, the target name is `Global.Google`.

## Live Graph View

The Smokeping view in the sidebar shows live graphs for all configured targets. Use the timespan tabs to switch between:

| Timespan | Description |
|---|---|
| **3h** | Last 3 hours (detailed view) |
| **30h** | Last 30 hours |
| **10d** | Last 10 days |
| **1y** | Last year (overview) |

Graphs are fetched in real-time from your Smokeping instance via DOCSight's built-in proxy. No data is stored locally.

## How It Works

Unlike BQM (which stores daily snapshots), Smokeping integration uses a **proxy approach**:

- DOCSight proxies graph requests directly to your Smokeping instance
- Each graph load triggers Smokeping's CGI to regenerate the cache with fresh data
- No database storage needed, graphs are always live
- A short cache (60s) prevents excessive requests when switching views
