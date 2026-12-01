# Running without Docker

DOCSight can be run directly on any system with Python 3.13+, without Docker or containers. This is useful for home servers, Raspberry Pis, or setups where Docker is not available or desired.

> **Note:** The Docker-based installation is recommended for most users as it handles dependencies and updates automatically. This guide is for advanced users who prefer a native setup.

## Prerequisites

- Python **3.13 or newer** (`python3 --version`)
- `pip` (usually bundled with Python)
- `git`
- Network access to your modem (FritzBox, Vodafone Station, etc.)

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/itsDNNS/docsight.git
cd docsight
```

---

## Step 2: Install Dependencies

It is strongly recommended to use a virtual environment to keep DOCSight's dependencies isolated from your system Python:

```bash
python3 -m venv .venv
source .venv/bin/activate       # Linux / macOS
# .venv\Scripts\activate        # Windows (PowerShell)

pip install -r requirements.txt
```

---

## Step 2b: Build Native Helpers (optional)

DOCSight ships two small Rust programs for ICMP-based features (traceroute, connection monitoring). In Docker these are built and installed automatically. For bare-metal Linux installs you need to build them yourself.

**Prerequisites:** Rust 1.85 or newer (`cargo --version`, for example from [rustup.rs](https://rustup.rs) or your distribution's `cargo` package) and `gcc` as the linker. On Debian/Ubuntu, the image libraries below are also needed when `pip` has to build Python dependencies from source.

```bash
# Install build dependencies if needed (Debian/Ubuntu)
sudo apt install gcc libffi-dev libjpeg62-turbo-dev zlib1g-dev

# Build the helpers
cargo build --release --locked --manifest-path tools/network-helpers/Cargo.toml

# Install them owned by root with the setuid bit (required for raw socket access)
sudo install -o root -g root -m 4755 \
  tools/network-helpers/target/release/docsight-icmp-helper \
  tools/network-helpers/target/release/docsight-traceroute-helper \
  /usr/local/bin/
```

> **Why setuid?** ICMP raw sockets require elevated privileges. The setuid bit allows DOCSight to run these specific binaries with the necessary permissions while the main process runs as a normal user. Each helper opens its sockets and then drops root for good before it resolves a host name or reads a reply.

> **Skip this step?** DOCSight works fine without these binaries. Traceroute and ICMP probe features will be unavailable, but everything else (modem polling, speedtest, dashboard, etc.) works normally.

---

## Step 3: Set Up a Data Directory

DOCSight stores its configuration and database in a data directory. By default it uses `/data`, but you can point it anywhere:

```bash
mkdir -p ~/docsight-data
export DATA_DIR=~/docsight-data
```

> **Tip:** Add this `export` line to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to make it permanent.

---

## Step 4: Start DOCSight

```bash
python3 -m app.main
```

Then open `http://localhost:8765` in your browser and follow the setup wizard.

> **Port:** DOCSight listens on port `8765` by default. To use another port, set the `WEB_PORT` environment variable (or `web_port` in `config.json`) and restart DOCSight; the setup wizard and Settings have no port field.

---

## Step 5: Run as a systemd Service (optional)

To have DOCSight start automatically on boot, create a systemd service unit.

Create `/etc/systemd/system/docsight.service` (adjust paths as needed):

```ini
[Unit]
Description=DOCSight DOCSIS Monitor
After=network.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/path/to/docsight
Environment="DATA_DIR=/home/YOUR_USERNAME/docsight-data"
ExecStart=/path/to/docsight/.venv/bin/python3 -m app.main
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Then enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now docsight
sudo systemctl status docsight
```

View logs with:

```bash
journalctl -u docsight -f
```

---

## Updating

A plain `git pull` follows the `main` branch, which matches the `latest` Docker image and can contain unreleased changes:

```bash
cd /path/to/docsight
source .venv/bin/activate
git pull
pip install -r requirements.txt
sudo systemctl restart docsight   # if running as a service
```

To stay on tagged releases instead, which matches the `stable` Docker image, check out a release tag from the [releases page](https://github.com/itsDNNS/docsight/releases):

```bash
git fetch --tags
git checkout v2026-10-08.1        # replace with the release you want
pip install -r requirements.txt
```

Create a [backup](Backup-and-Restore) before switching from `main` back to an older release tag.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `ModuleNotFoundError` | Make sure the virtual environment is activated: `source .venv/bin/activate` |
| Port 8765 already in use | Change the web port in the setup wizard, or set a different port before first start by editing `~/docsight-data/config.json` |
| Cannot reach modem | Ensure DOCSight runs on the same network as the modem; check firewall rules |
| `PermissionError` on data dir | Make sure the user running DOCSight has read/write access to `DATA_DIR` |
| `Traceroute helper not found` | Compile and install the native helpers, see [Step 2b](#step-2b-compile-native-helpers-optional) |

---

## Environment Variables

All settings can also be configured via environment variables instead of the setup wizard. Key variables:

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `/data` | Directory for config and database |
| `MODEM_TYPE` | `fritzbox` | Modem driver (`fritzbox`, `vodafone_station`, ...) |
| `MODEM_URL` | `http://192.168.178.1` | URL of your modem's admin interface |
| `MODEM_USER` | _(empty)_ | Modem login username |
| `MODEM_PASSWORD` | _(empty)_ | Modem login password |
| `POLL_INTERVAL` | `900` | Polling interval in seconds |

See [Configuration](Configuration) for the full list.
