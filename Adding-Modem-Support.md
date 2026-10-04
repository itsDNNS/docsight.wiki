# Adding Modem Support

DOCSight supports multiple cable modems through a class-based driver architecture. Here's how to add support for yours.

## Supported Modems

See [Supported Modems](Supported-Modems) for every built-in driver, its key, authentication method, and quirks.

## Architecture (v2)

DOCSight v2 uses a class-based driver model:

1. **`ModemDriver`** (`app/drivers/base.py`) -- Base class defining the required interface
2. **Driver implementations** (`app/drivers/*.py`) -- One file per modem, inherits from `ModemDriver`
3. **Driver registry** (`app/drivers/registry.py`) -- `DriverRegistry` class that maps driver keys to classes (built-in + module-contributed)
4. **Analyzer** (`app/analyzer.py`) -- Transforms raw driver output into standardized format

The analyzer, storage, web UI, MQTT, and all other components work with the standardized output and don't need to know which modem produced the data.

Built-in drivers separate transport from parsing: the driver handles requests, login, sessions, and TLS, then hands the raw payload to a pure **format profile** in `app/drivers/formats/` and declares the profiles it uses in a `FORMAT_FAMILIES` tuple. Format profiles return a `ParseResult(value, diagnostics)` and never depend on sessions, clocks, or Flask. See [Driver architecture](Architecture#driver-architecture) for the dependency rules and the driver-to-profile matrix. New built-in drivers should follow this split; community driver modules may parse inline.

## Creating a New Driver

### 1. Create the Driver Class

Create `app/drivers/your_modem.py`:

```python
"""Your Modem driver for DOCSight."""

import logging
import requests
from .base import ModemDriver

log = logging.getLogger("docsis.driver.your_modem")


class YourModemDriver(ModemDriver):
    """Driver for Your Modem DOCSIS 3.1 cable modem."""

    def __init__(self, url: str, user: str, password: str):
        super().__init__(url, user, password)
        self._session = requests.Session()

    def login(self) -> None:
        """Authenticate with the modem. Called before each poll cycle."""
        # Implement your auth flow here
        # Raise RuntimeError on failure
        pass

    def get_docsis_data(self) -> dict:
        """Retrieve DOCSIS channel data."""
        # Must return the format described below
        pass

    def get_device_info(self) -> dict:
        """Retrieve device model and firmware info."""
        return {
            "manufacturer": "Your Manufacturer",
            "model": "Your Model",
            "sw_version": "",
        }

    def get_connection_info(self) -> dict:
        """Retrieve internet connection info (speeds, type).

        Return empty dict if not available (standalone modems).
        """
        return {}
```

### 2. Return Format for `get_docsis_data()`

Your driver must return a dict with channel data. There are two supported formats:

**Format A: Pre-split by DOCSIS version (preferred for mixed-mode modems)**

Use this when your modem has both SC-QAM (DOCSIS 3.0) and OFDM/OFDMA (DOCSIS 3.1) channels. This ensures correct SNR interpretation (MSE for 3.0, MER for 3.1) and proper upstream power thresholds.

```python
{
    "channelDs": {
        "docsis30": [
            # SC-QAM downstream channels
            {"channelID": "1", "type": "qam_256", "frequency": "602 MHz",
             "powerLevel": 3.2, "mse": -37.5, "mer": 37.5,
             "latency": 0, "corrError": 150, "nonCorrError": 5},
        ],
        "docsis31": [
            # OFDM downstream channels
            {"channelID": "33", "type": "ofdm", "frequency": "763 MHz",
             "powerLevel": 5.1, "mse": None, "mer": 39.0,
             "latency": 0, "corrError": 0, "nonCorrError": 0},
        ],
    },
    "channelUs": {
        "docsis30": [
            # SC-QAM upstream channels
            {"channelID": "1", "type": "qam_64", "frequency": "37 MHz",
             "powerLevel": 42.0, "multiplex": ""},
        ],
        "docsis31": [
            # OFDMA upstream channels
            {"channelID": "5", "type": "ofdma", "frequency": "54 MHz",
             "powerLevel": 38.0, "multiplex": ""},
        ],
    },
}
```

**Format B: Flat lists with single DOCSIS version**

Use this only when all channels are the same DOCSIS version (e.g., pure DOCSIS 3.0 modem). The analyzer will place all channels into a single bucket.

```python
{
    "docsis": "3.0",  # or "3.1"
    "downstream": [
        {"channelID": "1", "type": "qam_256", "frequency": "602 MHz",
         "powerLevel": 3.2, "mse": -37.5, "mer": 37.5,
         "latency": 0, "corrError": 150, "nonCorrError": 5},
    ],
    "upstream": [
        {"channelID": "1", "type": "qam_64", "frequency": "37 MHz",
         "powerLevel": 42.0, "multiplex": ""},
    ],
}
```

**Key conventions:**
- Frequency as string with MHz unit (e.g. `"602 MHz"`)
- Power as float in dBmV
- SC-QAM downstream: set both `mse` (negative) and `mer` (positive)
- OFDM downstream: set `mse` to `None`, only `mer`
- Modulation normalized: `qam_256`, `qam_64`, `ofdm`, `ofdma`, `atdma`
- For mixed-mode modems, always use Format A to avoid incorrect DOCSIS version classification

### 3. Register the Driver

**Built-in drivers:** Add your driver in `app/drivers/__init__.py` with `driver_registry.register_builtin(...)`:

```python
driver_registry.register_builtin(
    "your_modem",
    "app.drivers.your_modem.YourModemDriver",
    "Your Modem",
    hints={"default_url": "http://YOUR.DEFAULT.IP", "default_user": "admin"},
)
```

**Community drivers:** You don't need to edit any DOCSight source files. Instead, package your driver as a module with `"contributes": {"driver": "driver.py:YourModemDriver"}` in `manifest.json`. See [Driver Modules](Modules#driver-modules) for details.

### 4. Add UI Defaults (optional)

Setup and Settings read the defaults from the `hints` you pass to `register_builtin(...)`; no template or JavaScript changes are needed:

| Hint | Effect |
|---|---|
| `default_url` | Prefilled modem URL |
| `default_user` | Prefilled user name and placeholder |
| `username_required: False` | Disables the user name field (password-only modems) |
| `credentials_required: False` | Hides URL, credentials, and the connection test (no-login modems) |
| `manufacturer`, `region` | Group and hint text in the searchable setup list on `main` |

### 5. Add Dependencies

If your driver needs additional Python packages (e.g. `beautifulsoup4` for HTML parsing), add them to `requirements.txt`.

### 6. Test and Verify

Add a redacted fixture and parser tests: a format case in `tests/drivers/driver_format_cases.py` for the profile, driver tests for login and session handling with synthetic credentials, and failure cases for missing or malformed rows. The fixture rules are described in [Developer Testing](Developer-Testing#driver-fixtures).

```bash
# Driver and format tests
python -m pytest tests/drivers tests/test_driver_registry.py -q

# Import check
python -c "from app.drivers.your_modem import YourModemDriver"

# Docker build
docker build -t docsight:test .
```

## Tips

- **Timeouts:** Some modems are slow (TC4400 takes ~20s). Set appropriate timeouts (default in other drivers: 10s).
- **Session management:** Invalidate session state on errors so the next poll cycle triggers a fresh login.
- **Only locked channels:** Skip channels that aren't in "Locked" state.
- **Frequency units:** Modems report frequencies in Hz, kHz, or MHz. Normalize to MHz in your driver.
- **Error handling:** Raise `RuntimeError` with descriptive messages. The polling loop catches these and retries on the next cycle.

## Reference Implementations

| Driver | Complexity | Good example for |
|---|---|---|
| `app/drivers/fritzbox.py` | Simple | Wrapping an existing module |
| `app/drivers/cm3500.py` | Medium | HTML scraping, HTTPS enforcement, mixed DOCSIS 3.0/3.1 |
| `app/drivers/tc4400.py` | Medium | HTML scraping, Basic Auth |
| `app/drivers/ch7465.py` | Medium | Session-based auth |
| `app/drivers/ultrahub7.py` | Complex | Encrypted auth, JSON API |
| `app/drivers/surfboard.py` | Medium | HNAP JSON API, HMAC-SHA256 auth, HTTPS enforcement |
| `app/drivers/vodafone_station.py` | Complex | Multi-variant auto-detection |

## Contributing a Driver via Module

Community modem driver support is restored on main and in images built from this fix. The tagged v2026-09-16.1 release does not include this restoration. You can add modem support without modifying DOCSight core. Use `from app.drivers.base import ModemDriver` in your module; relative imports can load sibling helpers.

1. Create a Python file with your `ModemDriver` subclass (same interface as above)
2. Create a `manifest.json` with `"type": "driver"` and `"contributes": {"driver": "yourfile.py:YourClass"}`
3. Test locally by mounting the module directory (see [Installing Community Modules](Modules#installing-community-modules))
4. Share via the [Community Module Registry](https://github.com/itsDNNS/docsight-modules)

The manifest ID is the modem selection key, for example `community.mymodem`. To explicitly override a built-in driver, use its exact key as the module ID. The override supplies its implementation and display name only within that application. Absent or empty hints inherit the built-in hints; nonempty hints replace the whole hint object. Constructors receive `(url, user, password)` without built-in-specific keyword arguments. Install under `/data/modules`; an old `/modules` mount requires `MODULES_DIR=/modules`. Restart after installation or changes to the enabled state, then select the driver in setup or modem settings. A disabled, removed or rejected override restores the original built-in implementation, name and hints after restart. An unavailable driver with its own key fails connection tests and polling safely. Both cases leave the saved selection intact.

Driver contributions cannot be combined with collectors or publishers, including under another module type; themes cannot contribute drivers. Modules execute trusted Python, and drivers receive modem credentials. These contribution rules are not a sandbox and cannot prevent malicious access or exfiltration. Install only code you trust.

See [Driver Modules](Modules#driver-modules) for full documentation.

## Wanted Drivers

| Modem | Notes |
|---|---|
| Other Sagemcom F@st variants | F@st 3896 (XMO), F3896LG (Liberty Global REST), and PYUR FAST3896-15 (`main`) are built in; other variants still need samples |
| SNMP generic driver | For modems exposing DOCSIS MIBs via SNMP |

Want to work on one of these? [Open an issue](https://github.com/itsDNNS/docsight/issues) to discuss the approach first!
