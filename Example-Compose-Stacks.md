# Example Compose Stacks

Ready-made `docker-compose.yml` examples for common setups. Copy the one that fits your needs and adjust as needed.

> All examples use named volumes so your data survives container recreation. See [Configuration](Configuration) for all available environment variables.
>
> The examples use the `stable` image tag (newest tagged release). Use `latest` for unreleased changes from `main`; see [Image tags](Installation#image-tags-stable-or-latest).

---

## Minimal

DOCSight only. The simplest setup.

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - TZ=Europe/Berlin

volumes:
  docsight_data:
```

---

## With Speedtest Tracker

DOCSight + [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker) for automated speed test history.

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - TZ=Europe/Berlin
      - SPEEDTEST_TRACKER_URL=http://speedtest:80
      # Set SPEEDTEST_TRACKER_TOKEN via .env or DOCSight Settings UI

  speedtest:
    image: lscr.io/linuxserver/speedtest-tracker:latest
    container_name: speedtest
    restart: unless-stopped
    ports:
      - "8999:80"
    volumes:
      - speedtest_data:/config
    environment:
      - TZ=Europe/Berlin
      - DB_CONNECTION=sqlite
      - APP_KEY=  # generate with: docker run --rm lscr.io/linuxserver/speedtest-tracker generate-key

volumes:
  docsight_data:
  speedtest_data:
```

After starting, open Speedtest Tracker at `http://localhost:8999`, create an API token under Settings, and enter it in DOCSight Settings. See the [Speedtest Tracker Setup Guide](Speedtest-Tracker-Setup) for details.

---

## With BNetzA Sidecar

DOCSight + [Breitbandmessung](https://github.com/fabianbees/breitbandmessung-docker) sidecar for automated BNetzA measurements. The sidecar runs the official BNetzA Desktop App in a headless browser on a configurable schedule and writes results to a shared volume that DOCSight imports automatically.

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
      - bnetz_data:/data/bnetz
    environment:
      - TZ=Europe/Berlin
      - BNETZ_WATCH_ENABLED=true
      - BNETZ_WATCH_DIR=/data/bnetz

  breitbandmessung:
    image: fabianbees/breitbandmessung:latest
    container_name: breitbandmessung
    restart: unless-stopped
    ports:
      - "5800:5800"    # noVNC web UI for initial setup
    volumes:
      - bnetz_data:/config/xdg/config/Breitbandmessung
    environment:
      - TZ=Europe/Berlin
      - TIME_START=13:00
      - TIME_END=22:30

volumes:
  docsight_data:
  bnetz_data:
```

After first start, open `http://localhost:5800` to complete the Breitbandmessung app setup (accept terms, select your ISP and tariff). Measurements are imported into DOCSight automatically.

See [BNetzA Breitbandmessung](Features-BNetzA) for details on the file watcher and CSV/PDF import.

---

## With Home Assistant (MQTT)

DOCSight + [Mosquitto](https://mosquitto.org/) MQTT broker for Home Assistant integration.

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - TZ=Europe/Berlin
      - MQTT_HOST=mosquitto
      - MQTT_PORT=1883
      # Set MQTT_USER / MQTT_PASSWORD if your broker requires auth

  mosquitto:
    image: eclipse-mosquitto:2
    container_name: mosquitto
    restart: unless-stopped
    ports:
      - "1883:1883"
    volumes:
      - mosquitto_data:/mosquitto/data
      - mosquitto_config:/mosquitto/config

volumes:
  docsight_data:
  mosquitto_data:
  mosquitto_config:
```

> If you already run an MQTT broker (e.g., via Home Assistant's Mosquitto add-on), skip the `mosquitto` service and point `MQTT_HOST` to your existing broker's IP address.

See [Home Assistant Integration](Home-Assistant) for sensor details and automation examples.

---

## With Apprise notification sidecar

DOCSight + [Apprise API](https://github.com/caronc/apprise-api) for optional alert fan-out to providers such as Telegram, Matrix, ntfy, Gotify, Slack, Pushover, and email. DOCSight still decides when to alert; Apprise handles provider-specific delivery.

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - TZ=Europe/Berlin
      - NOTIFY_APPRISE_ENABLED=true
      - NOTIFY_APPRISE_URL=http://apprise:8000
      # Prefer entering NOTIFY_APPRISE_KEY and NOTIFY_APPRISE_TOKEN in DOCSight Settings.

  apprise:
    image: caronc/apprise:latest
    container_name: docsight-apprise
    restart: unless-stopped
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - apprise_config:/config

volumes:
  docsight_data:
  apprise_config:
```

Open the Apprise API UI at `http://localhost:8000`, create a persistent configuration, and add targets there. If you publish the Apprise port beyond a trusted host, bind it to localhost behind a reverse proxy or protect it with an API token. Then open DOCSight Settings > Notifications and enter the Apprise API URL, config key, optional API token, and optional tags.

Provider target examples managed in Apprise:

- Telegram: `tgram://BOT_TOKEN/CHAT_ID`
- Matrix: `matrixs://USER:PASSWORD@matrix.example.org/!room:example.org`
- ntfy: `ntfy://ntfy.sh/docsight-alerts`
- Gotify: `gotify://gotify.example.org/TOKEN`
- Email: `mailtos://USER:PASSWORD@smtp.example.org?to=admin@example.org`

Apprise is only an alert target. It does not replace [Home Assistant MQTT telemetry](Home-Assistant) or [PWA/Web Push behavior](PWA-and-Offline). See [Notifications](Notifications) for the responsibility split and privacy notes.

---

## Full Stack

Everything together: DOCSight + Speedtest Tracker + BNetzA sidecar + Apprise sidecar + community modules volume.

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
      - bnetz_data:/data/bnetz
      - ./modules:/modules          # community modules (optional)
    environment:
      - TZ=Europe/Berlin
      - BNETZ_WATCH_ENABLED=true
      - BNETZ_WATCH_DIR=/data/bnetz
      - SPEEDTEST_TRACKER_URL=http://speedtest:80
      - NOTIFY_APPRISE_ENABLED=true
      - NOTIFY_APPRISE_URL=http://apprise:8000
      # Configure remaining secrets via DOCSight Settings UI or .env file

  speedtest:
    image: lscr.io/linuxserver/speedtest-tracker:latest
    container_name: speedtest
    restart: unless-stopped
    ports:
      - "8999:80"
    volumes:
      - speedtest_data:/config
    environment:
      - TZ=Europe/Berlin
      - DB_CONNECTION=sqlite
      - APP_KEY=  # generate with: docker run --rm lscr.io/linuxserver/speedtest-tracker generate-key

  breitbandmessung:
    image: fabianbees/breitbandmessung:latest
    container_name: breitbandmessung
    restart: unless-stopped
    ports:
      - "5800:5800"
    volumes:
      - bnetz_data:/config/xdg/config/Breitbandmessung
    environment:
      - TZ=Europe/Berlin
      - TIME_START=13:00
      - TIME_END=22:30

  apprise:
    image: caronc/apprise:latest
    container_name: docsight-apprise
    restart: unless-stopped
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - apprise_config:/config

volumes:
  docsight_data:
  speedtest_data:
  bnetz_data:
  apprise_config:
```

---

## Tips

- **Secrets:** Prefer entering API tokens and passwords via the DOCSight Settings UI rather than environment variables. The UI encrypts them at rest.
- **Networking:** Services in the same compose file can reach each other by service name (e.g., `http://speedtest:80`). Use the internal port, not the published host port.
- **Community modules:** Add `- ./modules:/modules` to the DOCSight volumes to enable [community modules](Modules#installing-community-modules).
- **Smokeping / BQM:** These are external services with their own Docker setups. Configure them in DOCSight Settings by entering their URLs. See [Smokeping](Features-Smokeping) and [BQM](Features-BQM).
