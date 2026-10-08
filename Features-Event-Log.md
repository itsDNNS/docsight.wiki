# Event Log

The Event Log automatically detects and records significant changes in your connection. No configuration needed. Events are stored permanently in the SQLite database and persist across restarts.

![Event Log in the former table layout](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/events.png)

*Screenshot of the former table layout with the sidebar, captured with synthetic demo data. The `main` branch shows the compact timeline described below.*

## Event Types and Thresholds

| Event | Trigger | Severity |
|---|---|---|
| **Health Change** | Overall status transitions (good/tolerated/marginal/critical) | Warning (degradation), Critical (to critical), Info (recovery) |
| **Power Shift** | DS or US power changes by more than 2.0 dBmV between polls | Warning |
| **SNR Drop** | SNR crosses the warning threshold for its modulation (e.g., 33 dB for 256QAM) | Warning (below warning), Critical (below critical) |
| **Error Spike** | Uncorrectable errors increase by more than 1,000 between polls | Warning |
| **Modulation Change** | QAM modulation upgrade or downgrade on any channel | Info (upgrade), Warning (small downgrade), Critical (3+ level drop) |
| **Channel Change** | DS or US channel count increases or decreases | Info |
| **Modem restart detected** | Error counters reset on most channels between polls | Info |
| **Software Update** | The modem reports a new software version (usually with a reboot) | Info |
| **Reboot** | The modem's uptime dropped without a software change | Warning |
| **IP Change** | The modem's WAN IPv4 or IPv6 address changed without a reboot | Info |
| **Packet Loss Warning** | [Connection Monitor](Features-Connection-Monitor) packet loss above the configured threshold | Warning |
| **Smart Capture** | [Smart Capture](Features-Smart-Capture) triggered a speed test | Info |
| **Monitoring Started / Stopped** | DOCSight starts or stops polling (operational events) | Info |

Software Update, Reboot, and IP Change are **device events**; they require a modem driver that reports software version, uptime, or WAN addresses.

### Modulation Hierarchy

The modulation watchdog uses this QAM hierarchy to judge severity:

QPSK/4QAM < 8QAM < 16QAM < 64QAM < 256QAM < 1024QAM < 4096QAM

A drop from 256QAM to 64QAM (2 levels) is a warning. A drop from 256QAM to 16QAM (3+ levels) is critical. Upgrades are always informational.

### What Triggers "Critical" Health

The health assessment combines multiple factors. Any of these alone can push health to "critical":

- DS power outside critical range for the channel's modulation
- SNR below critical threshold
- US power outside critical range
- Total uncorrectable errors above 10,000

## On Home

Home lists the three newest non-operational events under **Recent events**, with a link to the full log. See [Dashboard](Features-Dashboard#findings-recent-events-and-sources).

## Full Event Log view

> **Main branch (`latest`):** the compact timeline below replaces the event table of the `v2026-09-16.1` release. The release table offers the same filters, **Acknowledge All**, CSV export, and **Show more** pagination.

Open the Event Log from **Events** in the navigation.

- **Day sections:** events are grouped by calendar day in your configured time zone, labeled **Today**, **Yesterday**, or the date, with the number of events per day.
- **Collapsed repeats:** consecutive events of the same type on the same day collapse into one run, for example a flapping health state shown as *4 in a row*. A run shows its worst severity, its time span, and how many of its events are unacknowledged. Expand it to see each event.
- **Details:** expand an event to see its recorded details, such as old and new values. Values are formatted in the page language.
- **Filters:** severity tabs (**All**, **Info**, **Warning**, **Critical**), a **Device** filter for device events, and **Hide Operational**, which is on by default and hides monitoring start/stop entries.
- **Acknowledge:** select individual events or runs and use **Acknowledge selected (N)**, or **Acknowledge visible** for everything currently shown. Up to 1,000 events can be acknowledged in one request. Acknowledging keeps scroll position, open details, and loaded pages.
- **Export CSV** downloads all events matching the current filters (up to 10,000 rows). Cells that start with formula characters are escaped.
- **Show more** loads the next page; a failed load keeps the already loaded events.

> **Main branch (`latest`):**
> - **Undo:** acknowledging shows a toast with **Undo** for 6 seconds (hovering or focusing it pauses the time). Undo marks the events as unacknowledged again.
> - **Add to case:** with the Incident Journal enabled, selected events can be added to a case with **Add to case…**: an existing case grows its window to cover the events' days, or a new case starts with exactly those days. Acknowledged events can be selected for this too.
> - **Journal notes:** journal entries appear in the timeline at the start of their day, with the case they belong to. Clicking one opens the entry.
> - **Long messages:** a message that does not fit its row shows a chevron and opens in place, for example a firmware update with both versions, the prior uptime and the reason. All rows of all days share the same columns.
> - **Language:** event messages are shown in the UI language here, in Correlation Analysis, and in the case timeline of the journal.
> - **Links:** the filters are part of the address, for example `#events?severity=warning&device=1&operational=shown`, so a bookmark or shared link opens the log with the same filters.

### Navigation badge

> **Main branch (`latest`)**

The badge on **Events** counts only what still needs a look: **unacknowledged warning and critical events of the last 24 hours**. Info and operational events never raise it.

### Empty states

With no events yet, the view says so and offers **Set up notifications**. When filters hide every event, it says *No events match these filters* and offers **Show all events**.

## Health Hysteresis

If your connection hovers near a threshold boundary (e.g., SNR fluctuating around 38 dB between "tolerated" and "marginal"), the event log can fill up with repeated state toggles even though the connection is perfectly stable. Health hysteresis prevents this flapping.

**How it works:** When enabled, a health state change only triggers after N consecutive polls confirm the new state. If the value bounces back before reaching the threshold count, no event is emitted. This applies to both degradations and recoveries.

**Configuration:** **Settings > Connection > Polling > Health Hysteresis** on `main` (**Settings > Notifications** in the `v2026-09-16.1` release), or via `HEALTH_HYSTERESIS` env var. Set to the number of consecutive polls required (recommended: 3). Default is 0 (instant, no hysteresis).

**Example with hysteresis=3 at 15-minute polling:**

| Poll | Health | Result |
|---|---|---|
| 1 | marginal | Pending (1/3) |
| 2 | tolerated | Reset (bounced back) |
| 3 | marginal | Pending (1/3) |
| 4 | marginal | Pending (2/3) |
| 5 | marginal | Confirmed, event emitted |

Without hysteresis, this sequence would produce 4 health_change events. With hysteresis=3, it produces 1.

## Notifications

Events can trigger notifications to external services through a direct webhook, native Discord webhook formatting, or an optional Apprise API sidecar for targets such as Telegram, Matrix, ntfy, Gotify, Slack, Pushover, and email. See [Notifications](Notifications) for setup and [Configuration](Configuration) for environment variables. Events are filtered by severity before sending, so you can choose to only be notified about warnings and critical events.
