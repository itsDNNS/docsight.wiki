# Event Log

The Event Log automatically detects and records significant changes in your connection. No configuration needed.

## Event Types

| Event | Severity | Description |
|---|---|---|
| **Health Change** | ⚠️ Warning / 🔴 Critical | Overall health transitions (e.g., good → marginal → poor) |
| **Power Change** | ⚠️ Warning | Downstream or upstream power shifts by more than 2 dBmV |
| **SNR Change** | ⚠️ Warning / 🔴 Critical | SNR drops below warning (30 dB) or critical (25 dB) threshold |
| **Channel Change** | ℹ️ Info | Downstream or upstream channel count changes |
| **Modulation Change** | ℹ️ Info / ⚠️ Warning / 🔴 Critical | QAM modulation upgrades or downgrades (severity based on QAM hierarchy) |
| **Error Spike** | ⚠️ Warning | Uncorrectable errors jump by more than 1,000 between polls |
| **Monitoring Started** | ℹ️ Info | First poll after DOCSight starts |

## Modulation Watchdog

The modulation watchdog uses a QAM hierarchy to determine severity:

- **Critical**: Large downgrades of 3+ QAM levels (e.g., 256QAM → 16QAM)
- **Warning**: Smaller downgrades (e.g., 256QAM → 64QAM)
- **Info**: Upgrades (e.g., 16QAM → 256QAM)

QAM hierarchy (lowest to highest): QPSK/4QAM → 8QAM → 16QAM → 64QAM → 256QAM → 1024QAM → 4096QAM

## Dashboard Widget

The Live Dashboard shows the 5 most recent events from the last 24 hours below the health banner.

## Event Log View

The full Event Log (accessible from the sidebar under **Monitoring**) shows all events with:
- Filtering by severity and event type
- Acknowledge individual events or all at once
- Unacknowledged event count shown as a badge in the sidebar
- Pagination for large event histories

## How It Works

DOCSight compares each new poll result with the previous one. When a significant change is detected, an event is created and stored in the SQLite database. Events persist across restarts.
