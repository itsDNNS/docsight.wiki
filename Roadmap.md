# Roadmap

> Documentation current as of **v2026-02-19.2**

This is the development roadmap for DOCSight. Items marked with ✅ are complete and released.

## v2.0 -- Complete Platform Redesign ✅

**[Released](https://github.com/itsDNNS/docsight/releases/tag/v2026-02-17.1)** | **[Milestone](https://github.com/itsDNNS/docsight/milestone/1)** (9/9 closed)

DOCSight v2.0: from single-modem monitoring to a multi-source DOCSIS diagnostics platform with a completely redesigned UI.

- ✅ **Complete UI Redesign** -- Charcoal + Purple design system, collapsible sidebar, hero card with sparkline, channel health donuts, all views modernized, mobile-responsive
- ✅ **Unified Collector Interface** -- Standardized pattern for all data sources ([#23](https://github.com/itsDNNS/docsight/issues/23))
- ✅ **Gaming Quality Index** -- A-F grade with dedicated view: score gauge band, weighted component breakdown (Latency 30%, Jitter 25%, Packet Loss 20%, DOCSIS 15%, SNR 10%), and per-genre game compatibility cards ([#20](https://github.com/itsDNNS/docsight/issues/20))
- ✅ **Modulation Watchdog & Power Drift Detection** -- Early warning for signal degradation ([#21](https://github.com/itsDNNS/docsight/issues/21))
- ✅ **Smokeping Integration** -- External latency correlation ([#22](https://github.com/itsDNNS/docsight/issues/22))
- ✅ **Vodafone Station Support** -- CGA6444VF/CGA4322DE + TG3442DE with auto-detection ([#14](https://github.com/itsDNNS/docsight/issues/14))
- ✅ **Technicolor TC4400 Support** -- Standalone DOCSIS 3.1 modem driver ([#24](https://github.com/itsDNNS/docsight/issues/24))
- ✅ **Vodafone Ultra Hub 7 Support** -- Sercomm DOCSIS 3.1 router ([#29](https://github.com/itsDNNS/docsight/issues/29))
- ✅ **BNetzA Integration** -- Upload and analyze official Breitbandmessung PDF protocols ([#28](https://github.com/itsDNNS/docsight/issues/28))
- ✅ **Demo/Test Mode** -- Evaluate DOCSight without a real router, 90 days of seeded history ([#30](https://github.com/itsDNNS/docsight/issues/30))
- 🚫 **FritzBox Event Log Parser** -- Closed: redundant with existing event log, FritzBox-specific, fragile parsing ([#17](https://github.com/itsDNNS/docsight/issues/17))
- 🚫 **OFDMA Channel Analysis** -- Closed: subcarrier data not exposed by any modem API ([#18](https://github.com/itsDNNS/docsight/issues/18))

## Post-v2.0 Releases

- ✅ **Incident Import, Icons & Search** -- Excel/CSV import, icon picker, full-text search for the incident journal ([#58](https://github.com/itsDNNS/docsight/issues/58))
- ✅ **Incident Groups** -- Organize journal entries under named incidents with status tracking ([#66](https://github.com/itsDNNS/docsight/issues/66))
- ✅ **BNetzA Automated Measurements** -- File watcher collector for auto-importing BNetzA PDFs/CSVs, CSV parser, docker-compose sidecar for headless Breitbandmessung ([#63](https://github.com/itsDNNS/docsight/issues/63))
- ✅ **Arris CM3500B Driver** -- DOCSIS 3.1 standalone modem with mixed 3.0/3.1 channel support and HTTPS enforcement ([#77](https://github.com/itsDNNS/docsight/issues/77))
- ✅ **Unitymedia Connect Box (CH7465) Driver** -- Session-based auth support
- ✅ **Speedtest Server Tracking** -- Server ID and name displayed in the results table ([#79](https://github.com/itsDNNS/docsight/issues/79))
- ✅ **Upstream Bandwidth Display** -- Theoretical per-channel bitrate and aggregate capacity based on QAM order ([#81](https://github.com/itsDNNS/docsight/issues/81))
- ✅ **BQM Calendar View** -- Month calendar grid with date indicators, live today refresh, slideshow/auto-play, cross-view date linking ([#65](https://github.com/itsDNNS/docsight/issues/65))
- ✅ **4096QAM MER Threshold Fix** -- Corrected from extrapolated 42/45 dB to CableLabs PHYv3.1 spec values (39/40 dB)
- ✅ **Multi-Channel Comparison** -- Overlay multiple channels on a single chart for side-by-side analysis ([#80](https://github.com/itsDNNS/docsight/issues/80))
- ✅ **Notification System** -- Alerts via webhook, ntfy, Discord, Gotify, and custom endpoints ([#19](https://github.com/itsDNNS/docsight/issues/19))
- ✅ **BQM Bulk Import** -- Upload historical ThinkBroadband BQM images with auto-date detection, configurable collection time, deletion support ([#67](https://github.com/itsDNNS/docsight/issues/67))
- ✅ **Backup & Restore** -- One-click backup download, scheduled automatic backups with retention, restore from setup wizard, server-side directory browser ([#64](https://github.com/itsDNNS/docsight/issues/64))
- ✅ **CM3500 Provisioned Speeds** -- Parse downstream/upstream provisioned speeds from service flow configuration ([#84](https://github.com/itsDNNS/docsight/issues/84))

## Planned

- ⬜ **Before/After Comparison** -- Side-by-side signal quality overlay for two time periods ([#50](https://github.com/itsDNNS/docsight/issues/50))

## Modulation & Signal Intelligence
- ✅ **Modulation Watchdog**: Track and alert on QAM modulation changes per channel with severity based on QAM hierarchy
- ✅ **Per-Channel Timeline**: Historical view of individual channel metrics (DS Power, SNR, Error rates, US Modulation, US Power) over time
- ✅ **Modulation History Graph**: Stepped line chart with fixed QAM scales per DOCSIS version ([#16](https://github.com/itsDNNS/docsight/issues/16))
- ✅ **Modulation-Aware Thresholds**: Per-modulation health evaluation based on VFKD guidelines, with configurable `thresholds.json` (256QAM, 64QAM, 1024QAM, 4096QAM/OFDM for DS; EuroDOCSIS 3.0/3.1 for US; per-modulation SNR)
- ✅ **Upstream Bandwidth Display**: Theoretical per-channel bitrate and aggregate capacity from QAM order and symbol rate ([#81](https://github.com/itsDNNS/docsight/issues/81))
- ⬜ **Adaptive Polling**: Automatically increase poll frequency when errors spike
- ⬜ **Upstream Channel Count Monitoring**: Alert when upstream channels drop
- ⬜ **Ingress/Return Path Scoring**: Composite score for return path interference detection

## Diagnosis & Reporting
- ✅ **Incident Report Export**: Two-step complaint flow with editable letter + technical PDF
- ✅ **Incident Journal**: Document ISP issues with attachments, icons, search, and Excel/CSV import
- ✅ **Incident Groups**: Organize journal entries under named incidents with status tracking and filter bar ([#66](https://github.com/itsDNNS/docsight/issues/66))
- ✅ **ISP Contact Directory & Escalation Guide**: Per-provider complaint contacts and BNetzA escalation paths ([#44](https://github.com/itsDNNS/docsight/issues/44))
- ✅ **BNetzA Breitbandmessung Integration**: Import official BNetzA measurement PDFs, view results in a dedicated sidebar page, and include them as evidence in the ISP complaint letter ([#28](https://github.com/itsDNNS/docsight/issues/28))
- ✅ **BNetzA Automated Measurements**: File watcher for auto-importing PDFs/CSVs from a watched directory, CSV parser, docker-compose sidecar ([#63](https://github.com/itsDNNS/docsight/issues/63))
- ✅ **Enhanced LLM Export**: Export with historical context (Events, Speedtests, Journal) and selectable time range (Initial/Update)
- ⬜ **Before/After Comparison**: Side-by-side overlay of two time periods ([#50](https://github.com/itsDNNS/docsight/issues/50))
- ✅ **Notification System**: Alerts via webhook, ntfy, Discord, Gotify, and custom endpoints with severity filtering and cooldown ([#19](https://github.com/itsDNNS/docsight/issues/19))
- ✅ **Plain-Language Explanations**: [DOCSIS Glossary](DOCSIS-Glossary) covers all terms in plain language; health banner shows human-readable issue descriptions

## External Monitoring Integration

**Latency & Speed:**
- ✅ **ThinkBroadband BQM**: Calendar view with live refresh, slideshow, and cross-view date linking ([#65](https://github.com/itsDNNS/docsight/issues/65))
- ✅ **BQM Bulk Import**: Upload historical BQM images with auto-date detection, configurable collection time, deletion support ([#67](https://github.com/itsDNNS/docsight/issues/67))
- ✅ **Smokeping**: Live latency graphs via proxy integration ([#22](https://github.com/itsDNNS/docsight/issues/22))
- ✅ **Speedtest Tracker**: Speed test history with charts, caching, and server tracking ([#79](https://github.com/itsDNNS/docsight/issues/79))

**Home Assistant (MQTT):**
- ✅ **MQTT Auto-Discovery**: Full sensor set with per-channel entities and health status
- ✅ **Configurable HA Discovery Prefix**: Support non-standard Home Assistant discovery prefixes ([#12](https://github.com/itsDNNS/docsight/issues/12))
- ✅ **MQTT LWT & Availability**: Sensors show as unavailable when DOCSight is offline ([#36](https://github.com/itsDNNS/docsight/issues/36))
- ✅ **DOCSight Status Sensor**: `binary_sensor` with `device_class: running` based on LWT topic ([#47](https://github.com/itsDNNS/docsight/issues/47))
- ✅ **Selective Entity Defaults**: Only important entities enabled by default; rest opt-in ([#46](https://github.com/itsDNNS/docsight/issues/46))
- ✅ **Public URL for HA**: User-defined `PUBLIC_URL` for device configuration link ([#37](https://github.com/itsDNNS/docsight/issues/37))
- ✅ **MQTT TLS**: Automatic TLS on port 8883 with optional insecure mode

## Enhanced Dashboard
- ✅ **Manual Poll Buttons**: On-demand data refresh
- ✅ **Live Countdown**: Auto-refresh countdown timer in topbar
- ✅ **Update Check**: GitHub release check with sidebar badge (non-blocking background check)
- ✅ **Sponsor Link**: GitHub Sponsors link in sidebar
- ✅ **Signal Threshold Lines**: Dashed reference lines (good/warn/critical) in Signal Trends and Channel Timeline
- ✅ **Rolling Trend Ranges**: Week = last 7 days (intraday), Month = last 30 days
- ✅ **Cross-Source Correlation**: All data sources on a single time axis — DOCSIS events, speedtest results, and signal snapshots correlated ([#23](https://github.com/itsDNNS/docsight/issues/23))
- ✅ **Multi-Channel Comparison**: Overlay multiple channels on a single chart for side-by-side analysis ([#80](https://github.com/itsDNNS/docsight/issues/80))
- ⬜ Segment load indicator: Visualize peak-hour degradation patterns
- ⬜ Network uptime calendar: Month-view heatmap of daily quality

## Multi-Modem Support
- ✅ **Driver architecture**: Class-based `ModemDriver` with registry and auto-loading
- ✅ **Vodafone Station** (CGA + TG variants), **Technicolor TC4400**, **Ultra Hub 7**
- ✅ **Arris CM3500B** -- Mixed DOCSIS 3.0/3.1, HTTPS enforcement ([#77](https://github.com/itsDNNS/docsight/issues/77))
- ✅ **Unitymedia Connect Box (CH7465)** -- Session-based auth
- ✅ Community-contributed drivers with [documentation template](Adding-Modem-Support)
- ⬜ Sagemcom F@st series
- ⬜ SNMP-based generic driver

## Resilience & Performance
- ✅ **Offline-Safe Web UI**: GitHub update check runs in background thread, never blocks page loads
- ✅ **Parallel Collector Polling**: Run collectors in ThreadPoolExecutor to prevent timeout accumulation ([#39](https://github.com/itsDNNS/docsight/issues/39))
- ✅ **Backup & Restore**: One-click backup download, scheduled automatic backups with configurable retention, restore from setup wizard ([#64](https://github.com/itsDNNS/docsight/issues/64))

---

Want to work on one of these? [Open an issue](https://github.com/itsDNNS/docsight/issues) to discuss the approach first!
