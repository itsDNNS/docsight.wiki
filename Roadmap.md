# Roadmap

This is the development roadmap for DOCSight. Items marked with ✅ are complete and released.

## Modulation & Signal Intelligence
- ✅ **Modulation Watchdog**: Track and alert on QAM modulation changes per channel with severity based on QAM hierarchy
- ✅ **Per-Channel Timeline**: Historical view of individual channel metrics (DS Power, SNR, Error rates, US Modulation, US Power) over time
- ⬜ **Modulation History Graph**: Replace text-based timeline with a stepped line chart for better readability (Issue #16)
- ⬜ **Channel Heatmap**: Visual grid of all channels color-coded by modulation quality
- ⬜ **OFDMA Analysis**: Detect OFDMA block usage, flag subcarrier count fluctuations
- ⬜ **Adaptive Polling**: Automatically increase poll frequency when errors spike
- ⬜ **Upstream Channel Count Monitoring**: Alert when upstream channels drop
- ⬜ **Ingress/Return Path Scoring**: Composite score for return path interference detection
- ✅ **Modulation-Aware Thresholds**: Per-modulation health evaluation based on VFKD guidelines, with configurable `thresholds.json` (256QAM, 64QAM, 1024QAM for DS; EuroDOCSIS 3.0/3.1 for US; per-modulation SNR)

## Diagnosis & Reporting
- ✅ **Incident Report Export**: Two-step complaint flow with editable letter + technical PDF
- ✅ **Incident Journal**: Document ISP issues with attachments
- ⬜ **Enhanced LLM Export**: Export with historical context (Events, Speedtests, Journal) and selectable time range (Initial/Update)
- ⬜ **Ping Correlation**: Built-in latency monitor overlaid on error graphs
- ⬜ **Before/After Comparison**: Side-by-side overlay of two time periods
- ⬜ **FritzBox Event Log Parser**: Extract T3/T4 Timeout events and DOCSIS error codes
- ⬜ **Plain-Language Explanations**: "What does this mean?" tooltips

## Alerting & Notifications
- ⬜ **Notification System**: Alerts via webhook, Telegram, Discord, email, or Gotify/ntfy
- ⬜ **Power Level Drift Detection**: Alert on relative 24h changes (catch creeping degradation)
- ⬜ **Scheduled Health Digest**: Daily/weekly summary message
- ⬜ **Gaming/Real-Time Quality Index**: Score for latency-sensitive applications

## External Monitoring Integration
- ✅ **ThinkBroadband BQM**: Daily broadband quality graph archive
- ✅ **Speedtest Tracker**: Speed test history with charts and caching
- ⬜ **Configurable HA Discovery Prefix**: Support non-standard Home Assistant discovery prefixes (default: `homeassistant`). See [Issue #12](https://github.com/itsDNNS/docsight/issues/12)
- ⬜ **Smokeping Integration**: Import Smokeping latency data

## Enhanced Dashboard
- ✅ **Changelog Splash**: "What's New" dialog on version updates
- ✅ **Manual Poll Buttons**: On-demand data refresh
- ⬜ Combined timeline: All data sources on a single time axis
- ⬜ Segment load indicator: Visualize peak-hour degradation patterns
- ⬜ Network uptime calendar: Month-view heatmap of daily quality

## Multi-Modem Support
- ⬜ Plugin architecture for modem drivers
- ⬜ **Vodafone Station / CommScope driver**
- ⬜ **Arris / Technicolor / Sagemcom drivers**
- ⬜ SNMP-based generic driver
- ⬜ Community-contributed drivers with documentation template

---

Want to work on one of these? [Open an issue](https://github.com/itsDNNS/docsight/issues) to discuss the approach first!
