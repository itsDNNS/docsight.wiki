# Installation Guide

For detailed platform-specific instructions, see **[INSTALL.md](https://github.com/itsDNNS/docsight/blob/main/INSTALL.md)** in the repository.

This page covers the essentials.

## Requirements

- Docker (or any OCI-compatible container runtime)
- A DOCSIS cable modem or router with web interface
- Tested with AVM FRITZ!Box 6690 Cable

## Docker Run

```bash
docker run -d \
  --name docsight \
  -p 8765:8765 \
  -v docsight_data:/data \
  ghcr.io/itsdnns/docsight:latest
```

Then open `http://localhost:8765`.

## Docker Compose

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:latest
    container_name: docsight
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
    environment:
      - TZ=Europe/Berlin
    restart: unless-stopped

volumes:
  docsight_data:
```

## Supported Platforms

The Docker image supports:
- **amd64** (most PCs, servers, NAS)
- **arm64** (Raspberry Pi 4/5, Apple Silicon)
- **armv7** (Raspberry Pi 3, older ARM devices)

## Synology NAS

1. Open **Container Manager** (or Docker package)
2. Go to **Registry** → Search `ghcr.io/itsdnns/docsight`
3. Download the `latest` tag
4. Create a container with port 8765 and a volume mapped to `/data`
5. Open `http://your-nas-ip:8765`

For detailed NAS instructions with screenshots, see [INSTALL.md](https://github.com/itsDNNS/docsight/blob/main/INSTALL.md).

## Updating

```bash
docker pull ghcr.io/itsdnns/docsight:latest
docker restart docsight
```

Your data persists in the Docker volume across updates.
