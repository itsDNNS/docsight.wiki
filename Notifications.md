# Notifications

DOCSight can send event alerts after its own monitoring pipeline has decided that a notification is needed. Severity filters, per-event toggles, cooldowns, health hysteresis, test delivery, and event context stay in DOCSight.

Notification targets are optional. You can use the simple direct webhook path, the native Discord webhook formatting, an Apprise API sidecar for broader provider fan-out, and PWA Web Push for browsers and installed apps that subscribe to this DOCSight instance.

## Delivery options

- **Direct webhook:** DOCSight posts its notification payload to one configured HTTP endpoint. This works for simple ntfy, Gotify, Discord, or custom webhook setups.
- **Discord webhook:** Discord webhook URLs are detected and formatted as Discord embeds.
- **Apprise API sidecar:** DOCSight posts to an [Apprise API](https://github.com/caronc/apprise-api) server. Apprise then routes the alert to provider-specific targets such as Telegram, Matrix, ntfy, Gotify, Slack, Pushover, or email. See [Apprise sidecar](#apprise-sidecar).
- **PWA Web Push:** DOCSight sends short push messages to browsers and installed PWAs that subscribed from Settings. See [PWA Web Push](#pwa-web-push).

Apprise and Web Push are not required for users who only want the direct webhook path. Configure all channels in **Settings > Notifications**; the matching environment variables are listed in [Configuration](Configuration#notifications).

## What stays in DOCSight

DOCSight remains responsible for deciding *when* to notify:

- event detection and severity decisions
- severity filter
- per-event notification toggles
- global and per-event cooldowns
- health hysteresis
- test notification payloads
- event-specific context

Apprise is responsible for deciding *where* the alert goes once DOCSight sends it to the sidecar. Web Push delivery goes to the push service of each subscribed browser.

The **test notification** action sends to all configured channels, including subscribed browsers when Web Push is configured. Save your changes before selecting **Send Test**. If you see **Unsaved changes**, no test notification was sent. Save or discard the changes, then select **Send Test** again.

### Severity filter and cooldowns

- **Minimum severity** sends only events at or above the selected level. The default is `warning`.
- **Default Cooldown** is the minimum number of seconds between two notifications of the same event type and severity. An empty field uses the default of 3600 seconds. `0` sends no notifications for event types without their own cooldown.
- **Per-event cooldowns** override the default for one event type and severity. An empty field uses the default cooldown, and a disabled event is never sent.

### Connection Monitor alerts

[Connection Monitor](Features-Connection-Monitor#events) events go through the same channels:

| Event | Severity |
|---|---|
| Packet loss warning | Warning |
| Target unreachable | Critical |
| Target recovered | Info |

To be notified when a target is reachable again, set the minimum severity to `info`; the default `warning` filters this message out. The cooldown applies per event type across all targets and is separate from the Connection Monitor's 5-minute limit for repeated packet loss warnings per target. Packet loss has its own row in the per-event cooldowns.

---

## Apprise sidecar

DOCSight still decides *when* to notify. Apprise decides *where* to deliver the alert.

### Docker Compose example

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

[Example Compose Stacks](Example-Compose-Stacks#with-apprise-notification-sidecar) has a variant that preconfigures the Apprise URL through environment variables.

### Setup

1. Start the Apprise API container next to DOCSight, for example with the Compose file above.
2. Open the Apprise API UI at `http://localhost:8000` on the Docker host.
3. Create a persistent Apprise configuration and add one or more notification targets there.
4. In DOCSight, open **Settings > Notifications** and configure:
   - **Enable Apprise:** on
   - **Apprise API URL:** `http://apprise:8000` when both services share the Compose network. If DOCSight runs outside that Compose network, publish Apprise deliberately, protect the endpoint, and use that protected host URL.
   - **Config key:** the Apprise persistent configuration key, if you created one
   - **API token:** optional Bearer token if your Apprise API deployment requires one
   - **Tags:** optional comma-separated Apprise tags for route selection
5. Click **Save**. The test notification uses the saved settings, not unsaved edits in the form.
6. Use the DOCSight test notification button to verify delivery.

If you publish the Apprise API port beyond a trusted host, bind it to localhost behind a reverse proxy or protect it with an API token.

If the config key is empty, DOCSight posts to Apprise's stateless `/notify` endpoint. That mode only works when your Apprise API server has stateless target URLs configured, for example through Apprise's `APPRISE_STATELESS_URLS` environment/config option.

With a config key, DOCSight posts to `/notify/{config_key}` and Apprise uses the persistent configuration stored under that key.

### Target examples

Provider credentials and provider-specific routing belong in Apprise, not in DOCSight, wherever possible. Examples of Apprise target URLs you can manage in Apprise:

- Telegram: `tgram://BOT_TOKEN/CHAT_ID`
- Matrix: `matrixs://USER:PASSWORD@matrix.example.org/!room:example.org`
- ntfy: `ntfy://ntfy.sh/docsight-alerts`
- Gotify: `gotify://gotify.example.org/TOKEN`
- Email: `mailtos://USER:PASSWORD@smtp.example.org?to=admin@example.org`

Check the upstream Apprise documentation for exact URL syntax and provider requirements.

### Responsibilities and privacy

- DOCSight sends only the notification payload it already builds for alert delivery: source, timestamp, severity, event type, message, and event details.
- DOCSight applies severity filters, per-event toggles, and cooldowns before Apprise delivery.
- Apprise may forward notification data to whichever providers you configure there. Review each provider's privacy expectations before adding it.
- DOCSight treats the Apprise URL, config key, API token, and tags as sensitive or secret-adjacent settings. Secret fields are masked in the UI and encrypted at rest where applicable.
- Failed Apprise delivery logs identify the Apprise channel and HTTP status without logging the full URL, config key, token, or provider credentials.

### Not Home Assistant or PWA push

Apprise delivery is only an alert target. It does not replace DOCSight's MQTT Auto-Discovery/Home Assistant telemetry integration. Keep using [Home Assistant](Home-Assistant) for sensors and dashboards.

Apprise also does not replace PWA Web Push. Browser push needs service worker handling, browser permissions, subscriptions, and click/deep-link behavior, which DOCSight provides itself; see the next section.

---

## PWA Web Push

DOCSight can send alerts to browsers that subscribe through the installed PWA or the Settings page. This is a local delivery channel in the same notification pipeline as direct webhooks and Apprise: DOCSight still applies severity filtering, per-event toggles, cooldowns, and test notifications before any push message is sent.

Web Push does not replace Apprise. Apprise is best when you want provider fan-out through Telegram, Matrix, ntfy, Gotify, email, or similar services. Web Push is for browser and app notifications on devices that have granted permission to this DOCSight instance.

### Requirements

- DOCSight must be served over HTTPS, or over `localhost` during local testing. Browsers require a secure context for Push API subscriptions. For HTTPS, see [Reverse Proxy](Reverse-Proxy).
- The browser must register DOCSight's service worker. The bundled service worker handles offline caching and push events.
- You need a VAPID key pair for this DOCSight instance.
- Each browser or device must subscribe explicitly from Settings. DOCSight does not request notification permission on page load.

### Configuration

Open **Settings > Notifications** and configure:

- **Enable PWA Web Push:** on
- **VAPID Public Key:** the browser-facing public key
- **VAPID Private Key:** the server-side private key, stored encrypted at rest
- **VAPID Subject:** a contact URI for push services, for example `mailto:admin@example.com`

After saving the VAPID settings, use **Subscribe this browser** on each browser or device that should receive alerts. Use **Unsubscribe this browser** to remove the current browser subscription.

You can also configure the same values through environment variables:

```dotenv
NOTIFY_PWA_PUSH_ENABLED=true
NOTIFY_PWA_PUSH_VAPID_PUBLIC_KEY=...
NOTIFY_PWA_PUSH_VAPID_PRIVATE_KEY=...
NOTIFY_PWA_PUSH_VAPID_SUBJECT=mailto:admin@example.com
```

Do not share or publish the private key.

### Delivery behavior

- Existing severity filters, per-event disables, and cooldowns are applied before Web Push delivery.
- The test notification route sends to all configured channels, including subscribed browsers when Web Push is configured.
- Push payloads are intentionally short and do not include raw event details. They include title, body, severity, event type, timestamp, and a local URL. Clicking the notification opens that DOCSight page.
- Expired browser subscriptions are removed when the push service returns a permanent gone/not-found response.

### Privacy and security

Browser push providers may see delivery metadata according to the browser vendor's push service. DOCSight keeps event selection local and sends only a minimal notification payload. The VAPID private key is a DOCSight secret, is masked in Settings, and is encrypted at rest in `/data/config.json`.

### Troubleshooting

- If the browser says Web Push is unsupported, check that you are using a browser with Push API support and that DOCSight is served from HTTPS or localhost.
- If the status says Web Push is not configured, save the enable toggle and both VAPID keys first.
- If permission was denied, change the browser/site notification permission manually and try subscribing again.
- If a device stops receiving alerts, unsubscribe and subscribe that browser again to refresh its endpoint.

### API endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/notifications/test` | Send a test notification to all configured channels |
| GET | `/api/notifications/pwa/status` | Web Push configuration state and public key for subscribing |
| POST | `/api/notifications/pwa/subscribe` | Store the current browser's push subscription |
| POST | `/api/notifications/pwa/unsubscribe` | Remove the current browser's push subscription |

## Related

- [Event Log](Features-Event-Log)
- [Configuration](Configuration#notifications)
- [PWA and Offline Mode](PWA-and-Offline)
- [Home Assistant](Home-Assistant)
