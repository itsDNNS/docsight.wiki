# Quick Start

From zero to monitoring in 5 minutes.

## 1. Start DOCSight

```bash
docker run -d --name docsight --restart unless-stopped -p 8765:8765 -v docsight_data:/data ghcr.io/itsdnns/docsight:stable
```

> New to Docker? See the **[Installation Guide](Installation)** for step-by-step instructions. On Windows, start with the **[Windows Quick Start](Windows-Quick-Start)**.
>
> `stable` is the newest tagged release. Use `latest` only if you want unreleased changes from `main`; see [Image tags](Installation#image-tags-stable-or-latest).

## 2. Connect Your Modem

Open `http://localhost:8765` in your browser. The first-run page lets you **view a demo**, **connect your modem**, or **restore from backup**. To connect your modem, the setup wizard asks for:
- Your modem type (FRITZ!Box, Vodafone Station, Technicolor, Arris/SURFboard, Sagemcom, Hitron, Compal, Netgear, Sercom DM1000, or Generic Router for fiber/DSL/satellite). See [Supported Modems](Supported-Modems) for the full list.
- Your modem's address (defaults are filled in per modem type)
- Your modem login credentials (not needed for Generic Router and some no-login modems)
- The poll interval and your time zone

Click **Test Connection** to verify, then complete the wizard. See [First-Time Setup](Installation#step-3-first-time-setup) for details, including the connection-type question and searchable modem list on `main`.

## 3. Sit Back

DOCSight monitors your connection around the clock. When something goes wrong, you'll see it on Home and in the [Event Log](Features-Event-Log).

## What You'll See

- **Home** with the line status: one segment per channel, colored good, tolerated, marginal, or critical, plus the worst deviation explained against its target range ([details](Features-Dashboard))
- **Key figures** for downstream and upstream power, errors, and the last speed test
- **Signal Trends** showing your connection quality over time
- **Event Log** tracking automatic anomaly detection

> **Release note:** this describes Home on `main` (`latest`). The newest tagged release, `v2026-09-16.1` (`stable`), still uses the earlier sidebar layout with a hero card and metric cards; see [Dashboard](Features-Dashboard#tagged-release-layout-v2026-09-161).

## Optional Extras

| Feature | What it adds | Setup |
|---|---|---|
| [Speedtest Tracker](Speedtest-Tracker-Setup) | Speed test history and charts | Connect your STT instance in Settings |
| [Home Assistant](Home-Assistant) | MQTT sensors for automations | Enter MQTT broker in Settings |
| [BQM Integration](Features-BQM) | External latency graphs | Enter BQM URL in Settings |
| Admin Password | Protect the web UI | Set in Settings under Security (Access and integrations on `main`) |

## Troubleshooting

If DOCSight starts but setup or collection does not behave as expected, run the local doctor inside the container:

```bash
docker exec docsight python -m app.doctor
```

For shareable support output, use:

```bash
docker exec docsight python -m app.doctor --json > docsight-doctor.json
```

The doctor is passive and redacted by default. See [Doctor Diagnostics](Doctor-Diagnostics) for details.

## Updating

```bash
docker pull ghcr.io/itsdnns/docsight:stable
docker stop docsight
docker rm docsight
docker run -d \
  --name docsight \
  -p 8765:8765 \
  -v docsight_data:/data \
  --cap-add NET_RAW \
  --restart unless-stopped \
  ghcr.io/itsdnns/docsight:stable
```

Your data is stored in the `docsight_data` volume and survives updates. `--cap-add NET_RAW` lets the [Connection Monitor](Features-Connection-Monitor) use ICMP probes; without it, it falls back to TCP.

## Compose Examples

Want to add Speedtest Tracker, BNetzA sidecar, or MQTT? See [Example Compose Stacks](Example-Compose-Stacks) for ready-made `docker-compose.yml` files.
