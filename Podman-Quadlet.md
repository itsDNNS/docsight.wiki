# Running DOCSight as a Podman Quadlet

[Podman](https://podman.io/) is a daemonless container engine popular on Fedora, RHEL, and related distributions. **Quadlets** are systemd unit files that describe a container — Podman generates a `.service` unit from them automatically, so DOCSight starts and restarts like any other systemd service.

This is the recommended approach for running DOCSight on Podman-based systems.

## Prerequisites

- Podman 4.4 or newer (quadlet support was added in 4.4)
- systemd as your init system
- The `ghcr.io/itsdnns/docsight:stable` image (pulled automatically on first start). Use `:latest` instead for unreleased changes from `main`; see [Image tags](Installation#image-tags-stable-or-latest).

Check your Podman version:
```bash
podman --version
```

## Create the Quadlet File

Quadlet files live in one of two locations depending on whether you want to run as root or as a regular user:

| Mode | Directory |
|---|---|
| Rootless (recommended) | `~/.config/containers/systemd/` |
| Root | `/etc/containers/systemd/` |

Create the directory if it doesn't exist:
```bash
mkdir -p ~/.config/containers/systemd/
```

Create the file `~/.config/containers/systemd/docsight.container`:

```ini
[Unit]
Description=DOCSight DOCSIS Monitoring
After=network-online.target

[Container]
Image=ghcr.io/itsdnns/docsight:stable
ContainerName=docsight
PublishPort=8765:8765
Volume=docsight_data:/data
Environment=TZ=Europe/Berlin

[Service]
Restart=always
TimeoutStartSec=60

[Install]
WantedBy=default.target
```

Adjust `TZ=Europe/Berlin` to your timezone if needed.

## Enable and Start

Reload the systemd user daemon so it picks up the new quadlet file:

```bash
systemctl --user daemon-reload
```

Start DOCSight:

```bash
systemctl --user start docsight
```

Enable auto-start on login/boot:

```bash
systemctl --user enable docsight
```

To start services on boot even without logging in (lingering):

```bash
loginctl enable-linger $USER
```

## Check Status

```bash
systemctl --user status docsight
```

View logs:

```bash
journalctl --user -u docsight -f
```

## Open DOCSight

Go to **http://localhost:8765** in your browser. On first launch, the setup wizard walks you through connecting your modem.

## Updating

Pull the newest image for your tag and restart the service:

```bash
podman pull ghcr.io/itsdnns/docsight:stable
systemctl --user restart docsight
```

Your configuration and history are stored in the `docsight_data` volume and survive updates.

## Using a Persistent Volume

By default, Podman creates a named volume `docsight_data` automatically. To check where it lives:

```bash
podman volume inspect docsight_data
```

If you prefer to bind-mount a specific directory on your host:

```ini
[Container]
...
Volume=/home/youruser/docsight-data:/data
```

Create the directory first: `mkdir -p ~/docsight-data`

## Docker Compose Alternative

If you prefer `podman-compose` over quadlets, DOCSight works with the standard `docker-compose.yml` from the [Installation Guide](Installation). Run:

```bash
podman-compose up -d
```

Note: `podman-compose` is a separate package (`pip install podman-compose` or via your package manager).

## Troubleshooting

**Container fails to start**

Check the journal for errors:
```bash
journalctl --user -u docsight --no-pager | tail -20
```

**Port 8765 already in use**

Change the host port in the quadlet file:
```ini
PublishPort=9876:8765
```
Then access DOCSight at `http://localhost:9876`.

**Image not found**

Pull it manually first:
```bash
podman pull ghcr.io/itsdnns/docsight:stable
```

**Rootless networking issues**

If DOCSight cannot reach your modem (on the same LAN), check that Podman's rootless network mode allows LAN access. On some systems you may need to add:
```ini
[Container]
...
Network=host
```
Note: `Network=host` bypasses port mapping, so DOCSight will be available directly on port `8765`.
