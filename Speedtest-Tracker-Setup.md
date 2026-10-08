# Speedtest Tracker Setup

## Prerequisites

You need a running [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker) instance. This is a separate Docker container that runs periodic speed tests.

## Getting Your API Token

1. Open your Speedtest Tracker web UI
2. Go to **Settings** → **API**
3. Create a new API token
4. Copy the token

## Connecting to DOCSight

1. Open DOCSight Settings (`/settings`)
2. Expand the **Speedtest Tracker** section (under **Measurement sources** on `main`)
3. Enter:
   - **URL**: Your Speedtest Tracker URL (for example `http://192.168.1.10:8999` or `https://192.168.1.10:8443`)
   - **API Token**: The token you copied
   - **Insecure TLS**: Leave disabled by default. Enable it only when your HTTPS Speedtest Tracker instance uses a self-signed certificate that DOCSight cannot verify.
4. Click **Test Connection** to verify the URL, token, and TLS setting.
5. Save

DOCSight immediately starts pulling results. The latest result appears on Home, and the full Speedtest view becomes available in the navigation (**Connection > Speedtest** on `main`).

## Troubleshooting

**No data showing?**
- Check that the URL is reachable from the DOCSight container (use the container's network, not `localhost`)
- Verify the API token is correct
- Make sure Speedtest Tracker has at least one completed test

**HTTPS with a self-signed certificate fails?**
- Keep normal certificate verification enabled for public or trusted certificates.
- If your local Speedtest Tracker HTTPS endpoint uses a self-signed certificate, enable **Insecure TLS** in the Speedtest Tracker settings or set `SPEEDTEST_TLS_INSECURE=true`.
- The setting applies to connection tests, result sync, manual runs, and Smart Capture triggered runs.

**Stale data?**
- DOCSight caches results in SQLite. New results are fetched incrementally on each page load.
- Use the manual poll button on the dashboard to trigger a fresh fetch.
