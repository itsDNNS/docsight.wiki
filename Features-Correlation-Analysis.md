# Correlation Analysis

The Correlation Analysis view combines modem signal data, speedtest results, and detected events on a single unified timeline. This makes it easy to identify patterns and build evidence for ISP complaints.

## How It Works

DOCSight pulls data from three sources and aligns them by timestamp:

| Source | Data |
|---|---|
| **Modem** | Health status, DS power, DS SNR, US power, uncorrectable errors |
| **Speedtest** | Download/upload speed, ping, jitter, packet loss |
| **Events** | Health changes, power/SNR changes, modulation changes, error spikes |

## Time Range

Select the time range using the dropdown at the top:

- **Last 24 Hours** (default)
- **Last 48 Hours**
- **Last 7 Days**

## Signal Health Timeline Chart

The main chart shows signal health over time with color-coded zones:

- **Green zones**: Signal healthy
- **Red zones**: Signal degraded

Speedtest results are plotted on the timeline, showing whether speed drops correlate with signal degradation.

## Unified Timeline

Below the chart, a detailed timeline lists all data points from all sources in chronological order. Each entry shows:

- **Modem**: Health status with DS SNR, power levels, and error counts
- **Speedtest**: Download/upload speed, ping, jitter, plus signal health at time of test
- **Events**: Severity, type, and message with color-coded badges

## CSV Export

Click the export button to download the correlation data as a CSV file for further analysis in Excel, Google Sheets, or other tools.

## Use Cases

### Proving Speed Issues to Your ISP

1. Set the time range to cover the period of poor performance
2. Look for speedtest results that coincide with signal degradation (red zones)
3. Export the data as CSV and attach it to your complaint
4. Use the [Complaint Generator](Filing-a-Complaint) for a pre-written letter with this evidence

### Identifying Patterns

- **Time-of-day patterns**: Signal degradation at specific times (e.g., evening peak hours) suggests network congestion
- **Correlated drops**: Speed drops that always coincide with SNR/power changes point to a physical cable issue
- **Isolated speed drops**: Speed issues without signal problems may indicate ISP-side throttling or routing issues

## Requirements

- Modem data is always available
- Speedtest data requires [Speedtest Tracker](Speedtest-Tracker-Setup) integration
- Events are generated automatically from signal changes
