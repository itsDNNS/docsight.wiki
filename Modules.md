# Module System

> Since v2026-02-28 — DOCSight is modular. Every major feature is a self-contained module that can be enabled, disabled, or replaced.

## What Are Modules?

Modules are self-contained feature packages that plug into DOCSight without touching core code. Each module lives in its own directory with a `manifest.json` that tells DOCSight what the module provides — API endpoints, data collectors, settings panels, translations, and more.

DOCSight discovers modules automatically on startup. Drop a folder in the right place, restart, and it's live. No config files to edit, no code to change.

**There are two kinds:**

| | Built-in Modules | Community Modules |
|---|---|---|
| **Ship with DOCSight** | Yes — inside the Docker image | No — you add them yourself |
| **Location** | `app/modules/` (read-only) | `/data/modules/` (persistent data volume) |
| **Badge in Settings** | "Built-in" | "Community" |
| **Updates** | With DOCSight releases | Independent, from module author |

## Built-in Modules

These ship with every DOCSight installation:

| Module | What It Does | Type |
|--------|-------------|------|
| **Backup** | Scheduled backups, one-click download, restore from setup wizard | Integration |
| **BNetzA** | Import official German broadband measurement protocols (PDF/CSV) | Integration |
| **BQM** | ThinkBroadband broadband quality monitoring with calendar view | Integration |
| **Incident Journal** | Document ISP issues with icons, attachments, incident groups, and export | Analysis |
| **MQTT** | Home Assistant auto-discovery with per-channel sensors | Integration |
| **Reports** | Generate complaint letters and technical PDF reports | Analysis |
| **DE · TKG Compensation** | Calculate a prospective German § 58 TKG claim from user-confirmed complete-outage days or missed appointments ([details](Features-TKG-Compensation)) | Analysis |
| **Smokeping** | Live latency graphs from your Smokeping instance | Integration |
| **Speedtest** | Speed test history from Speedtest Tracker | Integration |
| **Modulation Performance** | Per-protocol-group modulation health index with intraday channel drill-down ([details](Features-Modulation-Performance)) | Analysis |
| **Evidence Journey** | Check which evidence is ready for a case or time window and hand it to the report ([details](Features-Evidence-Journey)) | Analysis |
| **Built-in themes** | Graphite (default), Classic, Ocean, Tribu, and 11 more ([details](Themes)) | Theme |
| **VFKD Thresholds** | Signal thresholds based on the official [Vodafone pNTP Interface Specification v1.06](https://www.vodafone.de/media/downloads/pdf/VF-DOCSIS-Interface-Specification-v1.06.pdf) ([details](Reference-Values)) | Analysis |
| **Before/After Comparison** | Compare connection quality before and after a fix or ISP visit | Analysis |
| **Connection Monitor** | Latency, packet loss, outage, and traceroute monitoring | Monitoring |
| **Weather** | Correlate signal quality with outdoor temperature via Open-Meteo | Integration |

**Core features** like the Dashboard, Signal Trends, Channel Timeline, Event Log, Correlation Analysis, and DOCSIS signal analysis are part of the core and always available — they cannot be disabled.

## Theme Modules

Themes are a special module type that customize DOCSight's visual appearance with CSS design tokens for a dark and a light mode. A theme module declares `"type": "theme"` and `"contributes": {"theme": "theme.json"}`; theme modules may not contribute collectors, routes, publishers, or drivers. Only one theme is active at a time, and switching themes in **Settings > Appearance** applies instantly without a restart.

See **[Themes](Themes)** for the built-in themes, light/dark/system mode, contrast checks, and the complete `theme.json` format.

## Managing Modules

### Viewing Installed Modules

Go to **Settings > Extensions** to see installed modules and their status.

### Enabling / Disabling

Each module card has an enable/disable toggle. A toggle saves at once and only itself, so other unsaved edits stay pending. Changes to non-theme modules require a container restart to take effect; a banner will remind you.

**Disabling a module:**
- Removes its navigation entry, API endpoints, and settings panel (a built-in module's settings card stays in place with a link to **Extensions**)
- Does **not** delete any stored data (safe to re-enable later)
- Core features are unaffected

### Module Settings

Modules that have configuration options get a settings panel. The built-in modules' panels sit in the matching topic section (for example the Connection Monitor under **Measurement sources** and MQTT under **Access and integrations**), and community modules get their own entries under **Modules** in the section index. See [Settings Sections](Configuration#settings-sections).

Not all modules have settings. For example, the Incident Journal, Evidence Journey, and Before/After Comparison work out of the box without any configuration.

## Installing Community Modules

Community modules extend DOCSight with features built by other users. They are **not** reviewed or maintained by the DOCSight team unless marked as verified.

### From Settings (recommended)

> Since v2026-03-16.3

1. Go to **Settings > Extensions**
2. Scroll down to **Community Modules** and click **Browse**
3. Find the module you want and click **Install**
4. Restart the container when prompted

Installed modules are disabled by default. After restart, enable them via the toggle in Settings > Extensions.

Available modules are fetched from the [docsight-modules registry](https://github.com/itsDNNS/docsight-modules). If the registry cannot be loaded, **Settings > Extensions** shows *Failed to load registry.* instead of an empty list; **Refresh** tries again.

### Updating Community Modules

When the registry lists a newer version of an installed module, its card in **Settings > Extensions** shows both versions, for example `v3.3.0 → v3.3.4`, and an **Update** button next to **Uninstall**. Click it twice to confirm, then restart DOCSight.

The update keeps the module's folder, its settings and whether it is on or off. DOCSight downloads the new version from the address in the registry, checks it like a new install and only then replaces the old files; if anything fails, the installed version stays as it was. Only plain dotted versions count (`1.1` and `1.1.0` are the same). A module folder that is a link, for example to your own checkout, is not replaced.

### Manual Installation

If you prefer to install modules manually or want to use modules not in the registry:

**Step 1:** Add a volume mount to your `docker-compose.yml`:

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    volumes:
      - docsight_data:/data
      - ./modules:/data/modules
    ports:
      - "8765:8765"
```

The standard persistent module path is `/data/modules`. For an existing `/modules` mount, explicitly set `MODULES_DIR=/modules`.

**Step 2:** Clone or download a community module into the `modules/` directory:

```bash
mkdir -p modules
cd modules
git clone https://github.com/author/docsight-mymodule mymodule
```

The directory name doesn't matter -- DOCSight reads the `manifest.json` inside it.

**Step 3:** Restart DOCSight:

```bash
docker compose restart docsight
```

**Step 4:** Go to **Settings > Extensions**. Your new module should appear with a "Community" badge.

If something went wrong, check the container logs:

```bash
docker compose logs docsight | grep -i module
```

DOCSight never crashes due to a broken module. If a manifest is invalid or the module fails to load, it's logged and skipped — everything else keeps running.

### Finding Community Modules

Browse the **[Community Module Registry](https://github.com/itsDNNS/docsight-modules)** for available modules. The registry lists each module with its description, author, repository link, and whether it's been verified by the DOCSight team.

### Updating a Community Module

```bash
cd modules/mymodule
git pull
docker compose restart docsight
```

### Removing a Community Module

```bash
rm -rf modules/mymodule
docker compose restart docsight
```

The module disappears from Settings and all its routes/settings are removed. Any data the module stored in its own SQLite tables remains in the data volume but is inert.

## Building Your Own Module

Want to build a module? The **[Community Module Registry](https://github.com/itsDNNS/docsight-modules)** has everything you need:

- **[Starter template](https://github.com/itsDNNS/docsight-modules/tree/main/TEMPLATE)** — copy, rename, customize
- **[Manifest reference](https://github.com/itsDNNS/docsight-modules#manifest-reference)** — all required and optional fields
- **[Contribution types](https://github.com/itsDNNS/docsight-modules#contribution-types)** — routes, collectors, publishers, settings, i18n, tabs, cards, static assets
- **[Testing locally](https://github.com/itsDNNS/docsight-modules#testing-locally)** — how to develop and test with Docker
- **[Submission process](https://github.com/itsDNNS/docsight-modules#submitting-a-module)** — get your module listed in the registry

### Quick Overview

A module is a directory with at least these two files:

```
my-module/
├── manifest.json    # What the module is and what it provides
└── __init__.py      # Python package marker (can be empty)
```

The `manifest.json` declares everything:

```json
{
  "id": "community.mymodule",
  "name": "My Module",
  "description": "What this module does",
  "version": "1.0.0",
  "author": "your-github-username",
  "minAppVersion": "2026.2",
  "type": "integration",
  "contributes": {
    "routes": "routes.py",
    "i18n": "i18n/"
  }
}
```

**Module types:** `driver` (modem support), `integration` (external services), `analysis` (data visualization), `theme` (UI customization)

**What modules can contribute:**

| Contribution | What It Does |
|-------------|-------------|
| `routes` | Flask Blueprint with API endpoints and pages; protect each route with `@require_auth`, otherwise DOCSight requires a sign-in for it |
| `collector` | Scheduled data collection (runs in polling loop) |
| `publisher` | Data export to external services (e.g., MQTT) |
| `settings` | Configuration panel in Settings (see [Module Settings](#module-settings)) |
| `i18n` | Translation files: `en.json` plus optional `<lang>.json` per language, with English as the fallback |
| `static` | CSS and JavaScript (auto-loaded if named `style.css` / `main.js`) |
| `tab` | Dashboard tab |
| `card` | Dashboard card widget |
| `theme` | UI theme with design tokens (`theme.json`) — only one active at a time |
| `thresholds` | Signal threshold profile (only one active at a time — see [Reference Values](Reference-Values#regional-threshold-profiles)) |
| `driver` | Modem/router hardware driver (extends `ModemDriver`) — see [Driver Modules](#driver-modules) |

**Scripts in modules:** put a module's JavaScript in `static/main.js`. URLs from `module_static_url()` carry the module's `version`, so raise it in `manifest.json` whenever the module's files change; otherwise browsers keep the cached copy. Files a module loads by itself without that version, such as imports, come from the network first. DOCSight loads it with `defer` on the dashboard and on the settings page, so check which page's elements exist before using them. Pass server-side values (translations, settings) in a `<script type="application/json">` block or in `data-*` attributes. Templates must not contain inline `<script>` code, event attributes such as `onclick` or `javascript:` links: DOCSight's Content-Security-Policy only allows scripts from DOCSight itself (`script-src 'self'`). For modules written before this rule, DOCSight checks the templates of enabled community modules at startup. If one still has inline JavaScript, inline scripts stay allowed, the log names the module, and [Doctor](Doctor-Diagnostics) shows a warning until the module is updated.

**Writing HTML from JavaScript:** DOCSight enforces Trusted Types: browsers that support them block every HTML string that reaches `innerHTML`, `outerHTML`, `insertAdjacentHTML` or another HTML sink such as `DOMParser` or `document.write` without going through DOCSight's policy. A script URL set at runtime, such as `script.src`, has to go through `docsightScriptURL()`, and code built from strings (`eval`, `new Function`) stays blocked. In a module, escape outside values with `escapeHtml()` and wrap the markup in `docsightHTML()`, for example `el.innerHTML = docsightHTML(html)`. A module that also supports older DOCSight versions, which lack `docsightHTML`, can write `(window.docsightHTML || String)(html)`. Prefer `textContent` and `replaceChildren()` where no markup is needed.

Once all of a module's HTML goes through `docsightHTML()` (and any script URL it sets through `docsightScriptURL()`), declare it with `"trustedTypes": true` in `manifest.json`. While an enabled community module runs JavaScript (a `.js` or `.mjs` file, a `<script>` tag in a template other than a JSON data block, or inline code) or serves its own routes without this declaration, DOCSight only reports Trusted Types violations in the browser console instead of blocking them, the log names the module, and [Doctor](Doctor-Diagnostics) shows a warning. DOCSight decides this at startup, so restart it after updating or disabling a module. Modules without JavaScript and without routes need no declaration. DOCSight v2026-11-22.1 and older refuse manifests with this field, so set `minAppVersion` to the first release that supports it.

## Driver Modules

Driver modules declare `"contributes": {"driver": "driver.py:ClassName"}` in their manifest. The class must extend `ModemDriver` from `app/drivers/base.py` and implement four methods: `login()`, `get_docsis_data()`, `get_device_info()`, and `get_connection_info()`.

### How Driver Modules Work

A driver module contains:

```
my-driver/
├── manifest.json    # Module metadata with "contributes": {"driver": "..."}
├── driver.py        # ModemDriver subclass
└── __init__.py      # Python package marker (can be empty)
```

The `manifest.json` for a driver looks like:

```json
{
  "id": "community.mymodem",
  "name": "My Modem Driver",
  "description": "DOCSIS driver for My Modem brand",
  "version": "1.0.0",
  "author": "your-github-username",
  "minAppVersion": "2026.3",
  "type": "driver",
  "contributes": {
    "driver": "driver.py:MyModemDriver"
  }
}
```

The entry point must use a plain module-local Python filename. Inherit the constructor `(url, user, password)` or provide a compatible one. Relative imports such as `from .helper import parse_channels` work within the module directory.

The manifest `id` is the modem selection key, for example `community.example`. IDs use lowercase letters, digits, dots and underscores, start with a letter and must fit the browser's 128-character driver-key limit. Use a unique community prefix for new modem support. To explicitly override a built-in driver, use its exact key as the module ID, for example `fritzbox`. No separate override field is needed. The enabled module supplies the implementation and displayed name for that key within its application; the global built-in catalog is unchanged. If `hints` is omitted or empty, the built-in hints are inherited. Nonempty module hints replace the complete built-in hint object rather than merging with it. Community constructors receive only `(url, user, password)`, without built-in-specific keyword arguments. Only enabled modules whose complete contribution plan validates are registered. Restart after installing, enabling or disabling a module. The driver then appears in Settings > Extensions with a Community badge and in the setup/settings modem choices. In the searchable setup list, drivers are grouped by the built-in `manufacturer` hint; community drivers cannot set that hint and therefore appear under **Other**, unless they override a built-in key and inherit its hints. Select it and save the connection settings. If an override is disabled, removed or rejected, a newly started application uses the original built-in implementation, name and hints for that key. If an unavailable module has its own key with no built-in fallback, connection tests and polling fail safely. The saved selection is retained in both cases.

Driver contributions cannot be combined with collectors or publishers, even under another module type. Themes cannot contribute drivers. These are contribution rules, not a sandbox: community modules execute trusted Python in the DOCSight process and drivers receive modem credentials. Install only code you trust; these rules do not prevent malicious code from accessing data or the network.

Optional `hints` can contain boolean `needs_user`, `needs_password`, `username_required`, `credentials_required`, and string or null `default_url`, `default_user`, `url_hint`, `user_hint`, `password_hint`. A nonempty `default_url` must be an HTTP(S) URL without embedded credentials. Invalid hints reject the module before they can break setup/settings initialization.

### Creating a Driver Module

1. Create a Python file with a class that extends `ModemDriver`
2. Implement the four required methods (see [Adding Modem Support](Adding-Modem-Support) for the return format)
3. Write a `manifest.json` with `"type": "driver"` and `"contributes": {"driver": "yourfile.py:YourClass"}`
4. Install as a [community module](#installing-community-modules)

The built-in `GenericDriver` (`app/drivers/generic.py`) is a minimal reference implementation. For a full DOCSIS driver example, study any of the [built-in drivers](Adding-Modem-Support#reference-implementations).

### Reference Implementations

Study the built-in modules for real-world examples:

| Start With | If You Want To Build | Complexity |
|------------|---------------------|------------|
| [Reports](https://github.com/itsDNNS/docsight/tree/main/app/modules/reports) | Routes-only module (API endpoints, no config) | Minimal |
| [Journal](https://github.com/itsDNNS/docsight/tree/main/app/modules/journal) | Routes + JavaScript + i18n | Medium |
| [Weather](https://github.com/itsDNNS/docsight/tree/main/app/modules/weather) | Full module: collector + routes + settings + i18n | Full |
| [MQTT](https://github.com/itsDNNS/docsight/tree/main/app/modules/mqtt) | Publisher pattern (data export) | Medium |
| [VFKD Thresholds](https://github.com/itsDNNS/docsight/blob/main/app/threshold_profiles.py) | Threshold profile (data-only, registered from the built-in profile registry) | Minimal |

## Architecture

For the technically curious — here's how the module system works under the hood.

### Discovery Flow

```
Startup
  ├── Scan app/modules/     (built-in, inside Docker image)
  ├── Scan /data/modules/  (community, persistent data volume)
  │
  ├── For each directory with manifest.json:
  │     ├── Validate manifest (required fields, ID format, type)
  │     ├── Check for duplicates (first found wins)
  │     ├── Check disabled list (from config.json)
  │     └── Create ModuleInfo
  │
  └── For each enabled module:
        ├── Register config defaults (bool/int auto-detected)
        ├── Merge i18n translations (namespaced under module ID)
        ├── Load Flask Blueprint (routes)
        ├── Mount static files at /modules/<id>/static/
        ├── Resolve template paths (settings, tab, card)
        ├── Load Collector class (instantiated later in polling loop)
        ├── Load Publisher class (instantiated later)
        └── Resolve Driver class (applied to the app registry after complete preflight)
```

### Error Isolation

Contribution resolution failures reject the complete module plan and allow other modules to load. This error handling is not isolation from arbitrary trusted Python code:

- **Invalid manifest** → logged, skipped, discovery continues
- **Import error in routes/collector** → module marked with error, other modules unaffected
- **Runtime crash in collector** → base class catches it, applies exponential backoff

The Settings > Extensions page shows error states so you can diagnose issues.

### ID Format

Module IDs must match `^[a-z][a-z0-9_.]+$`:
- `docsight.*` — reserved for built-in modules
- `community.*` — recommended for community modules
- `username.*` — also valid (use your GitHub username)

### Config Integration

Modules declare config defaults in their manifest:

```json
"config": {
  "mymodule_enabled": false,
  "mymodule_interval": 300
}
```

These are auto-registered in DOCSight's config system:
- Boolean values → `BOOL_KEYS` (checkbox parsing)
- Integer values → `INT_KEYS` (number parsing)
- Saved to `config.json` alongside core config
- Accessible via `get_config_manager()` in routes

### API

The module management API (used by the Settings UI):

| Method | Endpoint | What It Does |
|--------|----------|-------------|
| `GET` | `/api/modules` | List all modules with status |
| `POST` | `/api/modules/<id>/enable` | Enable a disabled module |
| `POST` | `/api/modules/<id>/disable` | Disable an enabled module |
| `GET` | `/api/modules/registry` | List installable community modules |
| `POST` | `/api/modules/install` | Install a module from the registry |
| `POST` | `/api/modules/update` | Update an installed module to the registry version (signed-in session only) |
| `POST` | `/api/modules/uninstall` | Uninstall an installed module |

Both enable/disable return `{"success": true, "restart_required": <bool>}`. Non-theme module changes only take effect after a container restart; theme changes apply immediately (`restart_required: false`).
