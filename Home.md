# DOCSight Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/docsight-logo-v2.svg" alt="DOCSight" width="128">
</p>

DOCSight monitors your DOCSIS cable connection around the clock, detects problems before you notice them, and helps you build evidence when your ISP falls short. It is a self-hosted evidence system first, not just another dashboard, with live diagnostics, long-term trends, incident documentation, and complaint-ready workflows.

**Self-hosted** • **Demo mode** • **Complaint-ready exports** • **22 modem families** • **Home Assistant + MQTT** • **MIT licensed**

## Getting Started

| Your situation | Where to go |
|---|---|
| **First time, just want it running** | [Quick Start](Quick-Start) -- 5 minutes with Docker |
| **Need step-by-step for your platform** | [Installation](Installation) -- Docker, Synology, Unraid, Podman, Portainer |
| **On Windows 10/11** | [Windows Quick Start](Windows-Quick-Start) for 24/7 monitoring, or the [Windows Desktop Preview](Windows-Desktop-Preview) to try it without Docker |
| **No Docker / bare metal** | [Running without Docker](Running-without-Docker) |
| **Want to try it first** | `docker run -d -p 8765:8765 -e DEMO_MODE=true ghcr.io/itsdnns/docsight:stable` |
| **Want to know what is released** | [Releases](https://github.com/itsDNNS/docsight/releases) and [Image tags: stable or latest](Installation#image-tags-stable-or-latest) |

> **About this Wiki:** pages describe the `main` branch. Behavior that is not yet in the newest tagged release (`v2026-09-16.1`, the `stable` image) is marked **Main branch (`latest`)**, and the [Roadmap](Roadmap#unreleased-on-main) lists all unreleased changes.

After setup: [Configuration](Configuration) for fine-tuning, integrations, and admin password, including the [settings sections](Configuration#settings-sections) on `main`.

## Features

### Monitoring
- **[Dashboard (Home)](Features-Dashboard)** -- Line status with one segment per channel, key figures, findings, recent events, and sources; task-based navigation with a mobile bottom bar, search with keyboard shortcuts, and a notice center (`main`)
- **[Connection Monitor](Features-Connection-Monitor)** -- Always-on per-target latency, packet loss, outage tracking, traceroute burst capture, raw ping logs, sample aggregation, and pinned days
- **[Signal Trends](Features-Signal-Trends)** -- Historical charts with DOCSIS reference zones
- **[Before/After Comparison](Features-Before-After-Comparison)** -- Side-by-side period comparison with presets, deltas, and health distribution
- **[Channels](Features-Channel-Timeline)** -- Channel status matrix (`main`), per-channel history, and multi-channel overlay with URL-persistent state
- **[Event Log](Features-Event-Log)** -- Automatic anomaly detection (power drift, SNR drops, error spikes, modem restarts) in a compact timeline (`main`)
- **[Smart Capture](Features-Smart-Capture)** -- Auto-triggers speedtests on signal degradation events
- **[Gaming Quality Index](Features-Gaming-Quality)** -- A-F grade from the weakest of latency, jitter, and packet loss in the latest Speedtest result
- **[Modulation Performance](Features-Modulation-Performance)** -- Per-protocol-group health index with intraday channel drill-down
- **[Cable Segment Utilization](Features-Segment-Utilization)** -- FRITZ!Box cable segment load monitoring with correlation integration
- **[In-App Glossary](Features-Glossary)** -- Search and read cable and DOCSIS terms inside DOCSight, in a help panel over the current view on `main`

### Documentation & Evidence
- **[Incident Journal](Features-Incident-Journal)** -- Track ISP issues with attachments and Excel/CSV import
- **[Correlation Analysis](Features-Correlation-Analysis)** -- Signal, speed, events, reachability, and segment load on one timeline
- **[Evidence Journey](Features-Evidence-Journey)** -- Check which evidence is ready for a case or time window and hand it to the report
- **[German TKG Compensation](Features-TKG-Compensation)** -- Confirm complete-outage days or missed appointments, review the versioned § 58 TKG calculation, and export an editable German provider letter locally
- **[Filing a Complaint](Filing-a-Complaint)** -- Generate ISP complaint letters with your data as evidence, including active comparison results
- **[LLM Export](Features-LLM-Export)** -- Structured, locally redacted report for AI-assisted analysis

### Integrations
- **[Speedtest Tracker](Features-Speedtest)** -- Speed test history alongside signal data with manual trigger button ([Setup](Speedtest-Tracker-Setup))
- **[BNetzA Breitbandmessung](Features-BNetzA)** -- Official German measurement protocols with legal weight
- **[ThinkBroadband BQM](Features-BQM)** -- Native interactive charts from daily CSV data with calendar view
- **[Smokeping](Features-Smokeping)** -- Live latency graphs from your Smokeping instance
- **[Weather](Features-Weather)** -- Weather data overlay for signal correlation
- **[Notifications](Notifications)** -- Severity-filtered alerts through direct webhooks, Discord, an optional Apprise sidecar, or PWA Web Push
- **[Home Assistant](Home-Assistant)** -- MQTT sensors with auto-discovery
- **[Prometheus Metrics](Prometheus-Metrics)** -- Native `/metrics` endpoint for Prometheus and Grafana

### System
- **[Module System](Modules)** -- Modular architecture with enable/disable, theme modules, community modules via volume mount, [build your own](https://github.com/itsDNNS/docsight-modules)
- **[Themes](Themes)** -- 15 built-in themes including Graphite (default on `main`) and Classic, light/dark/system mode, contrast checks, and community themes
- **[Backup & Restore](Backup-and-Restore)** -- Scheduled backups, one-click download, restore from setup wizard
- **[Demo Mode](Features-Demo-Mode)** -- 9 months of realistic synthetic data for evaluation

## Supported Modems

DOCSight supports 22 modem families across multiple manufacturers on `main` (21 in the `v2026-09-16.1` release). Select your modem in the setup wizard or set `MODEM_TYPE` in your environment. See [Supported Modems](Supported-Modems) for every driver.

| Manufacturer | Models | DOCSIS |
|---|---|---|
| **AVM** | FRITZ!Box Cable | 3.0 / 3.1 |
| **Arris/CommScope** | SURFboard S33, S34, SB8200 (HNAP and CBN firmware), CM8200A, CM3500B, SB6141, SB6183, SB6190 | 3.0 / 3.1 |
| **Technicolor** | TC4400, CGM4981COM (Cox) | 3.1 |
| **Compal** | CH7465 Connect Box, CH7465 Play/UPC | 3.0 |
| **Sagemcom** | F@st 3896 (Tele2, DNA), F3896LG (Virgin Media Hub 5, Ziggo), PYUR FAST3896-15 (experimental, `main` only) | 3.1 |
| **Vodafone** | Station CGA/TG, Ultra Hub 7 | 3.0 / 3.1 |
| **Hitron** | CODA-56, CODA-4680 | 3.1 |
| **Netgear** | CM1000, CM3000 | 3.1 |
| **Sercom** | DM1000 | 3.1 |

Your modem not listed? See [Requesting Modem Support](Requesting-Modem-Support).

## Common Goals

**"My internet is slow and I want proof"** -- Start with [Before/After Comparison](Features-Before-After-Comparison) or [Correlation Analysis](Features-Correlation-Analysis), upload your [BNetzA measurement](Features-BNetzA), then [file a complaint](Filing-a-Complaint).

**"My connection was completely unavailable or a technician missed an appointment"** -- Use the [German TKG Compensation](Features-TKG-Compensation) assistant to confirm the facts, inspect the prospective § 58 TKG calculation, and prepare an editable German letter.

**"I want my Home Assistant to know about my connection"** -- See [Home Assistant Integration](Home-Assistant) for MQTT setup and sensor list.

**"I want alerts in Telegram, Matrix, ntfy, Gotify, or email"** -- See [Notifications](Notifications) for direct webhook and Apprise sidecar setup.

**"I game and want to know if my connection is stable"** -- Check the [Gaming Quality Index](Features-Gaming-Quality) and [Signal Trends](Features-Signal-Trends) for jitter and latency patterns.

**"I want to see real DOCSight setups before I deploy"** -- Start with [Show and tell](https://github.com/itsDNNS/docsight/discussions/categories/show-and-tell) and the thread [Share your DOCSight setup and what it helped you prove](https://github.com/itsDNNS/docsight/discussions/343).

## Community and Support

| Need | Best place |
|---|---|
| Setup help and troubleshooting | [GitHub Discussions: Q&A](https://github.com/itsDNNS/docsight/discussions/categories/q-a) |
| Feature ideas and roadmap feedback | [GitHub Discussions: Ideas](https://github.com/itsDNNS/docsight/discussions/categories/ideas) |
| Share your setup, exports, or evidence workflow | [GitHub Discussions: Show and tell](https://github.com/itsDNNS/docsight/discussions/categories/show-and-tell) |
| Confirmed bugs and regressions | [Bug report issue form](https://github.com/itsDNNS/docsight/issues/new?template=bug_report.yml) |
| New modem support requests | [Modem support request form](https://github.com/itsDNNS/docsight/issues/new?template=modem_support.yml) |
| Security vulnerabilities | [Private security advisory](https://github.com/itsDNNS/docsight/security/advisories/new) |

Useful starting points:

- **[Where to ask what in DOCSight](https://github.com/itsDNNS/docsight/discussions/342)** -- Maintainer routing guide for support, ideas, bug reports, and security
- **[Share your DOCSight setup and what it helped you prove](https://github.com/itsDNNS/docsight/discussions/343)** -- Real-world setups, dashboards, exports, and evidence workflows
- **[Community Apps](Community-Apps)** -- Third-party apps built on DOCSight (DOCSIOS for iOS/iPadOS)
- **[Community Proof Templates](Community-Proof-Templates)** -- Safe templates for setup stories, modem reports, and ISP outcomes
- **[Proof Pack](Proof-Pack)** and **[Feature Matrix](Feature-Matrix)** -- Demo-safe evidence samples and an honest overview of what ships

## Reference & Development

- **[Reference Values](Reference-Values)** -- VFKD thresholds for power, SNR, and errors
- **[Bridge Mode Compatibility](Bridge-Mode-Compatibility)** -- Modem access behind a separate router
- **[API Reference](API-Reference)** -- REST endpoints for automation
- **[Architecture](Architecture)** -- Collectors, drivers, modules, storage, and the web layer
- **[Building Modules](https://github.com/itsDNNS/docsight-modules)** -- Build and share your own DOCSight modules
- **[Adding Modem Support](Adding-Modem-Support)** -- Contribute a driver for your modem
- **[Translating](Translating)** -- Add or improve language translations
- **[Contributing](Contributing)** -- Development setup and guidelines
- **[Developer Testing](Developer-Testing)** -- Test suites, fixtures, Wiki checks, and the dashboard trend benchmark
- **[Roadmap](Roadmap)** -- Release history and unreleased changes on `main`

---

DOCSight is open source (MIT) and runs entirely on your local network. It works as an installable PWA with cached app-shell support, but live monitoring data still comes from your local DOCSight server and modem.
