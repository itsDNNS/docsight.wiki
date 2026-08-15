# Installation Guide

Get DOCSight running in under 10 minutes. No programming knowledge required.

> **No Docker?** If you prefer a native Python setup (e.g. on a home server or Raspberry Pi), see the **[Running without Docker](Running-without-Docker)** guide.

## Table of Contents

- [Step 1: Install Docker](#step-1-install-docker)
- [Step 2: Start DOCSight](#step-2-start-docsight)
- [Step 3: First-Time Setup](#step-3-first-time-setup)
- [Updating DOCSight](#updating-docsight)
- [Doctor diagnostics](#doctor-diagnostics)
- [Troubleshooting](#troubleshooting)
- [Uninstalling](#uninstalling)

---

## Step 1: Install Docker

Docker runs applications in isolated "containers" -- think of it as a lightweight virtual machine. DOCSight runs inside one of these containers.

**Already have Docker?** [Skip to Step 2 →](#step-2-start-docsight)

<details>
<summary><h3>🪟 Windows</h3></summary>

1. Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
2. Run the installer and follow the prompts
3. When asked, enable **WSL 2** (recommended) or Hyper-V
4. Restart your computer when prompted
5. Open Docker Desktop -- wait until the status indicator turns green ("Engine running")

> **Requirements:** Windows 10 (64-bit, version 2004+) or Windows 11. Docker Desktop is free for personal use.

To verify: Open **PowerShell** or **Command Prompt** and type:
```
docker --version
```
You should see something like `Docker version 27.x.x`.

</details>

<details>
<summary><h3>🍎 macOS</h3></summary>

1. Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
   - **Apple Silicon (M1/M2/M3/M4):** Download the "Apple Silicon" version
   - **Intel Mac:** Download the "Intel chip" version
2. Open the `.dmg` file and drag Docker to your Applications folder
3. Open Docker from Applications -- allow it when macOS asks for permissions
4. Wait until the whale icon in the menu bar stops animating ("Engine running")

To verify: Open **Terminal** and type:
```
docker --version
```

</details>

<details>
<summary><h3>🐧 Linux</h3></summary>

Most Linux distributions have Docker in their package manager.

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install docker.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```
Log out and back in for the group change to take effect.

**Arch / CachyOS / Manjaro:**
```bash
sudo pacman -S docker docker-compose
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```
Log out and back in.

**Fedora:**
```bash
sudo dnf install docker docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```
Log out and back in.

To verify:
```bash
docker --version
```

</details>

<details>
<summary><h3>📦 Synology NAS (DSM 7.2+)</h3></summary>

1. Open **Package Center** on your Synology NAS
2. Search for **Container Manager** and click **Install**
3. Once installed, open **Container Manager** from the main menu

That's it! You'll use Container Manager in Step 2.

> **Older DSM (< 7.2)?** Look for "Docker" instead of "Container Manager" in Package Center.

</details>

<details>
<summary><h3>🟠 Unraid</h3></summary>

Docker is built into Unraid. To enable it:

1. Go to **Settings → Docker** in the Unraid WebGUI
2. Set **Enable Docker** to **Yes**
3. Click **Apply**

You'll use the Unraid Docker UI in Step 2.

</details>

---

## Step 2: Start DOCSight

Choose the method that fits your setup. All methods create the same container.

<details>
<summary><h3>💻 Terminal (Windows, Mac, Linux)</h3></summary>

Open a terminal:
- **Windows:** PowerShell or Command Prompt
- **Mac:** Terminal (Applications → Utilities)
- **Linux:** Your terminal emulator

Run this command:

```bash
docker run -d \
  --name docsight \
  --restart unless-stopped \
  -p 8765:8765 \
  -v docsight_data:/data \
  ghcr.io/itsdnns/docsight:latest
```

> **Windows PowerShell?** Replace the backslashes `\` with backticks `` ` `` or put everything on one line:
> ```
> docker run -d --name docsight --restart unless-stopped -p 8765:8765 -v docsight_data:/data ghcr.io/itsdnns/docsight:latest
> ```

What these flags mean:

| Flag | What it does |
|---|---|
| `-d` | Runs in the background |
| `--name docsight` | Names the container "docsight" |
| `--restart unless-stopped` | Auto-starts after reboot |
| `-p 8765:8765` | Makes the web UI available on port 8765 |
| `-v docsight_data:/data` | Stores your config and history permanently |

**Open DOCSight:** Go to **http://localhost:8765** in your browser.

</details>

<details>
<summary><h3>📄 Docker Compose (recommended for advanced users)</h3></summary>

Create a `docker-compose.yml` file:

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:latest
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - TZ=Europe/Berlin  # fallback; timezone is configurable via the web UI

volumes:
  docsight_data:
```

Start it:

```bash
docker compose up -d
```

**Open DOCSight:** Go to **http://localhost:8765** in your browser.

</details>

<details>
<summary><h3>📦 Synology Container Manager (DSM 7.2+)</h3></summary>

1. Open **Container Manager** on your Synology NAS
2. Go to **Project** in the left sidebar
3. Click **Create**
4. Set **Project name** to `docsight`
5. Under **Path**, choose or create a persistent project directory that you can find and back up later, such as `docker/docsight` on the desired volume
6. Set **Source** to **"Create compose.yml"**
7. Paste this into the editor:

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:latest
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - ./data:/data
    cap_add:
      - NET_RAW
    environment:
      - TZ=Europe/Berlin  # fallback; timezone is configurable via the web UI
```

8. Click **Next**, then **Done**

The container will download and start automatically. DOCSight stores its configuration and monitoring history in the `data` directory inside the selected project directory. Because this is a host directory rather than a project-created Docker volume, the data remains when the project or container is recreated.

**Open DOCSight:** Go to **http://YOUR-NAS-IP:8765** in your browser (e.g. `http://192.168.1.10:8765`).

> **Tip:** You can find your NAS IP address in **Control Panel → Network → Network Interface**.

</details>

<details>
<summary><h3>📦 Synology Container Manager (DSM < 7.2)</h3></summary>

Older DSM versions don't have the Project feature. Use the Container UI instead:

1. Open **Docker** (or **Container Manager**) on your NAS
2. Go to **Registry** → Search for `ghcr.io/itsdnns/docsight` → **Download** the `latest` tag
3. Go to **Image** → Select `ghcr.io/itsdnns/docsight:latest` → Click **Launch**
4. Set **Container Name** to `docsight`
5. Check **Enable auto-restart**
6. Click **Advanced Settings**:
   - **Port Settings:** Add Local Port `8765` → Container Port `8765` (TCP)
   - **Volume:** Add folder or volume mapped to `/data`
7. Click **Apply**, then **Next**, then **Done**

**Open DOCSight:** Go to **http://YOUR-NAS-IP:8765** in your browser.

</details>

<details>
<summary><h3>🟠 Unraid</h3></summary>

1. Go to the **Docker** tab in the Unraid WebGUI
2. At the bottom, click **Add Container**
3. Fill in:

| Field | Value |
|---|---|
| **Name** | `docsight` |
| **Repository** | `ghcr.io/itsdnns/docsight:latest` |
| **Network Type** | `bridge` |

4. Click **Add another Path, Port, Variable, Label or Device** and add:

**Port mapping:**
| Field | Value |
|---|---|
| **Config Type** | Port |
| **Container Port** | `8765` |
| **Host Port** | `8765` |
| **Connection Type** | TCP |

**Volume mapping:**
| Field | Value |
|---|---|
| **Config Type** | Path |
| **Container Path** | `/data` |
| **Host Path** | `/mnt/user/appdata/docsight` |

5. Click **Apply**

**Open DOCSight:** Go to **http://YOUR-UNRAID-IP:8765** in your browser.

</details>

<details>
<summary><h3>🦭 Podman (Quadlet / systemd)</h3></summary>

Podman is a daemonless container engine popular on Fedora, RHEL, and similar distributions. DOCSight runs as a **systemd Quadlet** — a single unit file that Podman converts into a proper service.

See the dedicated **[Podman Quadlet Setup](Podman-Quadlet)** guide for full instructions.

Quick start (rootless):

```bash
mkdir -p ~/.config/containers/systemd/
cat > ~/.config/containers/systemd/docsight.container << 'EOF'
[Unit]
Description=DOCSight DOCSIS Monitoring
After=network-online.target

[Container]
Image=ghcr.io/itsdnns/docsight:latest
ContainerName=docsight
PublishPort=8765:8765
Volume=docsight_data:/data
Environment=TZ=Europe/Berlin  # fallback; timezone is configurable via the web UI

[Service]
Restart=always

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now docsight
```

**Open DOCSight:** Go to **http://localhost:8765** in your browser.

</details>

<details>
<summary><h3>🐳 Portainer</h3></summary>

1. Open your Portainer web UI
2. Go to **Stacks** → **Add stack**
3. Name it `docsight`
4. In the **Web editor**, paste:

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:latest
    container_name: docsight
    restart: unless-stopped
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data

volumes:
  docsight_data:
```

5. Click **Deploy the stack**

**Open DOCSight:** Go to **http://YOUR-HOST-IP:8765** in your browser.

</details>

---

## Step 3: First-Time Setup

When you open DOCSight for the first time, a setup wizard guides you through the configuration.

![Setup Wizard](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/setup.png)

### Connect Your Router

| Field | What to enter |
|---|---|
| **Modem URL** | Your router's web address (e.g. `http://192.168.178.1` for FRITZ!Box) |
| **Username** | Your router login username |
| **Password** | Your router login password |

Click **Test Connection** to verify. If it works, you're almost done.

> **💡 Modem-Specific Tips**
>
> <details>
> <summary><strong>Vodafone Station (CGA / TG)</strong></summary>
>
> - **Default IP:** `http://192.168.0.1` (CGA variants). TG variants may differ depending on ISP provisioning.
> - **Username:** Always `admin`
> - **Auto-Detection:** DOCSight automatically detects whether your Vodafone Station is a CGA (Compal, JSON API) or TG (Arris/Technicolor, AES-CCM encrypted API) variant. Just select `vodafone_station` as modem type.
>
> </details>

> **💡 Tip: Create a dedicated user for DOCSight**
>
> Instead of your main admin account, create a separate user on your router. This is more secure and lets you revoke access without changing your admin password.
>
> <details>
> <summary><strong>How to do this on a FRITZ!Box</strong></summary>
>
> 1. Open `http://fritz.box` and log in as admin
> 2. Go to **System** → **FRITZ!Box Users** → **Add User**
> 3. Set username (e.g. `docsight`) and a password
> 4. Enable **only** "Access to FRITZ!Box settings" (disable everything else)
> 5. Click **Apply**
>
> Use this new username and password in DOCSight. DOCSight only reads data and never modifies any router settings.
> </details>

### General Settings

| Field | Description | Default |
|---|---|---|
| **ISP Name** | Your internet provider (shown in reports) | -- |
| **Poll Interval** | How often to read data (in seconds) | `900` (15 min) |
| **History Days** | How long to keep data (0 = forever) | `0` |

### Optional: MQTT for Home Assistant

If you use Home Assistant, DOCSight can send per-channel sensor data via MQTT:

| Field | Description |
|---|---|
| **MQTT Host** | Your broker address (e.g. `192.168.1.10`) |
| **MQTT Port** | `1883` (default) |
| **MQTT User/Password** | If your broker requires authentication |

### Optional: Speedtest Tracker

If you run a self-hosted [Speedtest Tracker](https://github.com/alexjustesen/speedtest-tracker), DOCSight can pull your speed test results and display them alongside your DOCSIS data:

| Field | Description |
|---|---|
| **Speedtest Tracker URL** | Your instance URL (e.g. `http://192.168.1.10:8999`) |
| **API Token** | Generate one in Speedtest Tracker under Settings → API |

### Done!

Click **Complete Setup**. DOCSight starts monitoring immediately. Your dashboard will show data after the first poll (default: 15 minutes).

> **PWA:** DOCSight works as a Progressive Web App. On your phone or tablet, use your browser's "Add to Home Screen" option for a native app experience with offline access to your most recent data.

> **Want to add integrations?** See [Example Compose Stacks](Example-Compose-Stacks) for ready-made compose files that include Speedtest Tracker, BNetzA sidecar, MQTT, and more.

---

## Updating DOCSight

Your configuration and history are stored in the named volume or bind mount attached at `/data`. Recreating the container keeps this data as long as you retain the same storage. For additional safety, create a [backup](Backup-and-Restore) before updating.

### Terminal (Docker CLI)

```bash
docker pull ghcr.io/itsdnns/docsight:latest
docker stop docsight
docker rm docsight
docker run -d --name docsight --restart unless-stopped -p 8765:8765 -v docsight_data:/data ghcr.io/itsdnns/docsight:latest
```

### Docker Compose

```bash
docker compose pull
docker compose up -d
```

### Synology Container Manager Project (DSM 7.2 and newer)

The Synology installation described above runs DOCSight as a **Project**. Updating the image and rebuilding the project are separate steps. Synology documents these actions in its [Image](https://kb.synology.com/en-global/DSM/help/ContainerManager/docker_image?version=7) and [Project](https://kb.synology.com/en-global/DSM/help/ContainerManager/docker_project?version=7) guides.

Container Manager may not show **Image** → **Action** → **Update** for images pulled from GHCR by a Compose project. This is a known Container Manager/GHCR limitation; it does not necessarily mean that your update interval or a DOCSight setting is wrong.

Optional rollback preparation (requires SSH): before any Synology update, if the project's `image:` line still uses `ghcr.io/itsdnns/docsight:latest`, create this local tag **before** downloading the update:

```bash
DOCKER=/var/packages/ContainerManager/target/usr/bin/docker
sudo "$DOCKER" image tag ghcr.io/itsdnns/docsight:latest docsight:rollback
```

#### When Image → Update is available

1. Open **Container Manager** → **Image**.
2. Select `ghcr.io/itsdnns/docsight:latest`.
3. In the **Tag** column, choose **Action** → **Update** (or **Update available**) and confirm. This downloads the current image but does not replace the running container yet.
4. Open **Project** → select **docsight**.
5. Choose **Action** → **Stop**. In a German DSM interface, this action is labelled **Beenden**.
6. Choose **Action** → **Build**. In a German DSM interface, this action is labelled **Erstellen**.
7. When the build finishes, choose **Action** → **Start** (**Starten** in German).
8. Complete the shared post-update checks below.

#### When Image → Update is missing

First check the project's Compose file to see how `/data` is mounted.

> [!WARNING]
> **Named-volume installations:** if the left side of the `/data` mount is a Docker volume name rather than a host path such as `./data` or `/volume1/...`, do not use **Project → Clean** or **Project → Delete** for an update. Synology may remove the project-created volume, including all DOCSight configuration and monitoring history. Use the safe SSH update below instead; no data migration is required for updates.

A legacy named-volume installation typically looks like this:

```yaml
services:
  docsight:
    volumes:
      - docsight_data:/data

volumes:
  docsight_data:
```

**Installations using a bind mount such as `./data:/data`:** use this UI-only fallback. The new-installation example above qualifies because the left side of the mount is a host path, not a Docker volume name.

1. Download a current [DOCSight backup](Backup-and-Restore) and keep it outside the project directory.
2. **Only when `/data` uses a verified bind mount such as `./data:/data`:** open **Project** → select **docsight** → **Action** → **Clean**.
3. Open **Image** and delete the old `ghcr.io/itsdnns/docsight:latest` image if it is still listed.
4. Return to **Project** → select **docsight** → **Action** → **Build**.
5. When the build finishes, choose **Action** → **Start**.
6. Complete the post-update checks below, including verifying your settings and historical measurements.

This fallback is safe only for the bind mount because **Clean** removes project-created Docker volumes, but it does not remove the host `data` directory inside the selected project directory.

Because this fallback deletes the old image, image rollback is unavailable unless you created the optional SSH rollback tag first. The downloaded DOCSight backup protects your data; it is not a copy of the old image.

#### Safe SSH update

Use this route for an existing named-volume installation when **Image** → **Update** is missing. Run it from the project directory shown in the project settings. The commands use the project name `docsight` from this guide; if you chose another name, replace `docsight` after `-p` with that exact project name.

```bash
cd <PROJECT-DIRECTORY>
sudo /var/packages/ContainerManager/target/usr/bin/docker compose -p docsight up -d --pull always --force-recreate
```

This pulls the current image and recreates the container while retaining the existing `/data` bind mount or named volume.

> [!IMPORTANT]
> If DOCSight appears empty after recreation, stop and verify the exact project name after `-p`. The old named volume should still exist.

If the installed Compose version does not recognize `--pull`, use:

```bash
sudo /var/packages/ContainerManager/target/usr/bin/docker compose -p docsight pull
sudo /var/packages/ContainerManager/target/usr/bin/docker compose -p docsight up -d --force-recreate
```

After either SSH route, complete the shared post-update checks below.

#### Post-update checks

After the update:

1. Confirm that the project and the `docsight` container show **Running**.
2. Open **Container** → **docsight** → **Log** and check for startup errors.
3. Open DOCSight and verify that your settings and historical measurements are still present.

#### Rollback

If the new container does not start, restore the `docsight:rollback` image created before the update and recreate the project without pulling:

```bash
DOCKER=/var/packages/ContainerManager/target/usr/bin/docker
sudo "$DOCKER" image tag docsight:rollback ghcr.io/itsdnns/docsight:latest
cd <PROJECT-DIRECTORY>
sudo "$DOCKER" compose -p docsight up -d --pull never --force-recreate
```

If the installed Compose version does not recognize `--pull`, omit `--pull never`; Compose uses the locally retagged image by default. If you skipped the optional rollback tag, use a known previous release tag instead. Do not guess a tag.

If the update migrated the database, the previous image may not start against the newer data. In that case, restore `/data` from your [backup](Backup-and-Restore) as well.

After a successful update, remove the optional rollback tag when you no longer need it:

```bash
sudo /var/packages/ContainerManager/target/usr/bin/docker image rm docsight:rollback
```

### Older Synology Docker package (DSM before 7.2)

Older installations created through the standalone Container UI do not have the **Project** workflow. Download the current image, then recreate the container with the same `/data` volume or bind mount, port mapping, environment variables, network, restart policy, and any advanced settings you changed. Record these settings before removing the old container. The **Terminal (Docker CLI)** procedure above is the most predictable update path for these systems.

### Unraid

1. Go to the **Docker** tab
2. Click the **docsight** icon → **Check for Updates**
3. If an update is available, click **Update**

### Portainer

1. Open the **docsight** stack
2. Click **Editor** → **Update the stack**
3. Enable **Re-pull image and redeploy**
4. Click **Update**

---

<details>
<summary><h2>Doctor diagnostics</h2></summary>

If setup or collection does not behave as expected, run the local doctor inside the same container before collecting manual environment details:

```bash
docker exec docsight python -m app.doctor
docker exec docsight python -m app.doctor --json > docsight-doctor.json
```

The command is passive and redacted by default. It checks local runtime, config, storage, database, secret-file state, and optional integration configuration without contacting your modem, DNS, MQTT broker, webhook targets, Apprise sidecar, or other third-party services.

See [Doctor Diagnostics](Doctor-Diagnostics) for the full checklist and redaction notes.

</details>

---

<details>
<summary><h2>Troubleshooting</h2></summary>

<details>
<summary><strong>"I can't open http://localhost:8765"</strong></summary>

- **Is the container running?** Open a terminal and run `docker ps`. You should see a container named `docsight` with status "Up".
- **On a NAS or remote machine?** Use the machine's IP address instead of `localhost` (e.g. `http://192.168.1.10:8765`).
- **Firewall blocking the port?** On Linux, check `sudo ufw status` or `sudo firewall-cmd --list-ports`.
- **Docker Desktop not running?** On Windows/Mac, make sure Docker Desktop is open and the engine is running (green indicator).

</details>

<details>
<summary><strong>"Test Connection fails in setup"</strong></summary>

- **Can you open the router URL yourself?** Try opening `http://192.168.178.1` (or your modem URL) in your browser. If that doesn't work either, the URL is wrong.
- **Credentials correct?** Use the exact same username and password you use to log into your router's web interface.
- **Docker on a different network?** If DOCSight runs on a remote server or VPN, it might not be able to reach your router. DOCSight must be on the same local network as your modem.

</details>

<details>
<summary><strong>"Port 8765 is already in use"</strong></summary>

Change the host port to any free port (e.g. 9876):

**Docker CLI:**
```bash
docker run -d --name docsight --restart unless-stopped -p 9876:8765 -v docsight_data:/data ghcr.io/itsdnns/docsight:latest
```

**Docker Compose / Portainer:**
```yaml
ports:
  - "9876:8765"  # change only the first number
```

Then open `http://localhost:9876` instead.

</details>

<details>
<summary><strong>"Container keeps restarting"</strong></summary>

Check the logs:
```bash
docker logs docsight --tail 30
```

Common causes:
- Port conflict (see above)
- Corrupt config: restore a current [DOCSight backup](Backup-and-Restore). Starting fresh requires intentionally removing the storage mounted at `/data` and deletes all stored data; follow the **Uninstalling** section and verify the storage type first.

</details>

<details>
<summary><strong>"Dashboard shows no data"</strong></summary>

- **Just installed?** Wait for the first poll cycle (default: 15 minutes). Check the timer in the top bar.
- **Poll manually:** Click the refresh button (🔄) on the dashboard to trigger an immediate data fetch.
- **Check logs:** `docker logs docsight --tail 10` should show successful poll entries.

</details>

<details>
<summary><strong>"My modem/router is not supported"</strong></summary>

DOCSight supports the following DOCSIS cable modems:

- **AVM FRITZ!Box** (Cable models with DOCSIS)
- **Vodafone Station CGA6444VF / CGA4322DE** (JSON API, double PBKDF2 auth)
- **Vodafone Station TG3442DE** (Arris, AES-CCM encrypted auth)
- **Compal CH7465 / Unitymedia Connect Box** (DOCSIS 3.0, XML API)
- **Technicolor TC4400** (standalone DOCSIS 3.1 modem)
- **Vodafone Ultra Hub 7** (Sercomm DOCSIS 3.1 router)

**Not on cable?** Select **Generic Router** in the setup wizard. This works with any router (fiber, DSL, satellite, Starlink) and lets you use speedtest tracking, the incident journal, BNetzA integration, and other features without DOCSIS data. No credentials needed.

**Have a DOCSIS modem that's not listed?** Community-contributed driver modules can add support for new hardware. Check the [Community Module Registry](https://github.com/itsDNNS/docsight-modules) for available drivers, or see [Adding Modem Support](Adding-Modem-Support) to build your own.

</details>

</details>

---

<details>
<summary><h2>Uninstalling</h2></summary>

### Stop and remove the container

```bash
docker stop docsight
docker rm docsight
```

### Delete all data (config + history)

```bash
docker volume rm docsight_data
```

### Unraid

Click the **docsight** icon → **Remove**. Check **Also remove image** if you want to free disk space.

### Synology

Before removing data, download a current [DOCSight backup](Backup-and-Restore) and keep it outside the project directory.

Go to **Container Manager** → **Project** → select **docsight** → **Action** → **Delete** to remove the project.

- **New bind-mount installs (`./data:/data`):** Project deletion does not necessarily remove the host folder. Only if you intend to erase all DOCSight configuration and history, use File Station to verify the selected project directory and delete its `data` folder.
- **Legacy named-volume installs (`docsight_data:/data`):** Only if you intend to erase all DOCSight configuration and history, verify the associated named volume in Container Manager and remove it if it still exists.

### Portainer

Open the **docsight** stack → **Delete this stack**.

</details>
