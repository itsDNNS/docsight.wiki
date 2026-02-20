# Running without Docker

DOCSight can be run directly on any system with Python 3.12+, without Docker or containers. This is useful for home servers, Raspberry Pis, or setups where Docker is not available or desired.

> **Note:** The Docker-based installation is recommended for most users as it handles dependencies and updates automatically. This guide is for advanced users who prefer a native setup.

## Prerequisites

- Python **3.12 or newer** (`python3 --version`)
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

> **Port:** DOCSight listens on port `8765` by default. You can change this in the setup wizard (Settings → Web Port).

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

To update DOCSight to the latest version:

```bash
cd /path/to/docsight
source .venv/bin/activate
git pull
pip install -r requirements.txt
sudo systemctl restart docsight   # if running as a service
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `ModuleNotFoundError` | Make sure the virtual environment is activated: `source .venv/bin/activate` |
| Port 8765 already in use | Change the web port in the setup wizard, or set a different port before first start by editing `~/docsight-data/config.json` |
| Cannot reach modem | Ensure DOCSight runs on the same network as the modem; check firewall rules |
| `PermissionError` on data dir | Make sure the user running DOCSight has read/write access to `DATA_DIR` |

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
