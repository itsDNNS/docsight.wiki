# Configuration

Configuration is stored in `config.json` inside the Docker volume and persists across restarts. Environment variables override config.json values.

## Via Web UI (recommended)

1. Start the container. The setup wizard opens automatically.
2. Enter your modem URL, username, and password. Test the connection.
3. Optionally configure MQTT broker for Home Assistant integration.
4. Set poll interval, history retention, and language.
5. Done. Monitoring starts immediately.

Access `/settings` at any time to change configuration, set an admin password, or toggle light/dark mode.

## Via Environment Variables

Copy `.env.example` to `.env` and edit:

| Variable | Default | Description |
|---|---|---|
| `MODEM_TYPE` | `fritzbox` | Modem driver (`fritzbox`, `tc4400`, `ultrahub7`, `vodafone_station`) |
| `MODEM_URL` | `http://192.168.178.1` | Modem URL |
| `MODEM_USER` | | Modem username |
| `MODEM_PASSWORD` | | Modem password |
| `MQTT_HOST` | | MQTT broker host (optional) |
| `MQTT_PORT` | `1883` | MQTT broker port (`8883` enables TLS automatically) |
| `MQTT_USER` | | MQTT username (optional) |
| `MQTT_PASSWORD` | | MQTT password (optional) |
| `MQTT_TLS_INSECURE` | `false` | Disable TLS certificate verification (for self-signed certs on port 8883) |
| `MQTT_TOPIC_PREFIX` | `docsight` | MQTT topic prefix for sensor data |
| `MQTT_DISCOVERY_PREFIX` | `homeassistant` | Home Assistant MQTT discovery prefix |
| `POLL_INTERVAL` | `900` | Polling interval in seconds |
| `WEB_PORT` | `8765` | Web UI port |
| `PUBLIC_URL` | | Public URL for HA device link (e.g. `https://docsight.example.com`) |
| `HISTORY_DAYS` | `0` | Snapshot retention in days (0 = unlimited) |
| `ADMIN_PASSWORD` | | Web UI password (optional) |
| `BQM_URL` | | ThinkBroadband BQM share URL (.png, optional) |
| `SPEEDTEST_TRACKER_URL` | | Speedtest Tracker URL (optional) |
| `SPEEDTEST_TRACKER_TOKEN` | | Speedtest Tracker API token (optional) |
| `BOOKED_DOWNLOAD` | `0` | Your booked download speed in Mbit/s (for speedtest color coding) |
| `BOOKED_UPLOAD` | `0` | Your booked upload speed in Mbit/s (for speedtest color coding) |
| `SMOKEPING_URL` | | Smokeping base URL (optional) |
| `SMOKEPING_TARGETS` | | Comma-separated Smokeping targets (optional) |
| `GAMING_QUALITY_ENABLED` | `false` | Show gaming quality badge in dashboard (optional) |

## Settings Sections

The settings page is organized into sections:

1. **Modem** — Modem type, URL, credentials, ISP name
2. **General** — Poll interval, history retention, language, admin password
3. **Integrations** — Speedtest Tracker, BQM, Smokeping, MQTT (collapsible sections)
4. **Appearance** — Theme (dark/light), gaming quality index toggle

Optional sections (Speedtest, BQM, Smokeping, MQTT) are collapsed by default. Click to expand.

## Speedtest Color Coding

The speedtest card on the dashboard uses color coding to show how your actual speed compares to what you're paying for:

| Ratio | Color | Meaning |
|---|---|---|
| ≥ 80% | 🟢 Green | Getting what you pay for |
| 50–80% | 🟡 Yellow | Below expected performance |
| < 50% | 🔴 Red | Significantly below booked speed |

DOCSight automatically uses your modem's connection info to determine the booked speed (where supported). You can also set it manually in Settings under "Booked Download" and "Booked Upload".
