# Demo Mode

Demo Mode lets you explore the full DOCSight dashboard without a real cable modem. It generates realistic DOCSIS signal data so you can evaluate the UI, test integrations, or use it for development.

## Quick Start

```bash
docker run -d --name docsight-demo -p 8765:8765 -e DEMO_MODE=true ghcr.io/itsdnns/docsight:latest
```

Open `http://localhost:8765`. No setup wizard, no credentials needed.

## What You Get

Demo Mode creates a fully populated DOCSight instance:

| Feature | Details |
|---|---|
| **Channels** | 25 downstream + 4 upstream channels (DOCSIS 3.0 + 3.1) |
| **History** | 90 days of historical snapshots with realistic variation |
| **Events** | Pre-populated event log with health changes and power drift |
| **Speedtest** | Simulated speed test results with realistic patterns |
| **Incident Journal** | Works fully (entries, attachments, incident groups with 2 demo containers) |
| **Trends** | Day/week/month charts with diurnal and seasonal patterns |
| **Correlation** | Cross-source timeline with all three data sources |
| **Gaming Index** | Automatically enabled in demo mode |

## Simulated Data Characteristics

The demo data is designed to look realistic:

- **Power levels** vary slightly per poll (random drift within normal range)
- **SNR values** fluctuate naturally around baseline
- **Errors** slowly accumulate over time with occasional spikes
- **Speedtest results** follow diurnal patterns (slightly slower during peak hours)
- **Uptime** is simulated based on system time

## Configuration

Demo mode is activated via environment variable:

```
DEMO_MODE=true
```

Or in `docker-compose.yml`:

```yaml
environment:
  - DEMO_MODE=true
```

### Optional integrations in demo mode

- **MQTT**: If configured, demo data is published to your MQTT broker, including HA auto-discovery
- **Speedtest/BQM/Smokeping**: These integrations are simulated in demo mode, no external services needed

## Device Info

The demo modem reports itself as:

- **Manufacturer**: DOCSight
- **Model**: Demo Router
- **Software Version**: Demo v2.0
- **Connection**: 250/40 Mbit/s Cable
