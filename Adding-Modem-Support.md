# Adding Modem Support

DOCSight currently supports AVM FRITZ!Box Cable routers. Here's how to add support for another cable modem.

## Architecture

DOCSight uses a driver model. The modem driver is responsible for:
1. Logging in to the modem's web interface
2. Fetching DOCSIS channel data
3. Returning it in a standardized format

The analyzer, storage, web UI, and all other components work with the standardized format and don't need to know which modem produced the data.

## Creating a New Driver

### 1. Create a New Module

Create `app/your_modem.py` with these required functions:

```python
def login(url, username, password):
    """Authenticate with the modem. Return a session/token or raise an exception."""
    pass

def get_docsis_data(session, url):
    """Fetch DOCSIS channel data. Return dict matching the standard format."""
    pass

def get_device_info(session, url):
    """Fetch device info (model, firmware, etc.). Return dict."""
    pass
```

### 2. Standard Data Format

`get_docsis_data()` must return a dict with this structure:

```python
{
    "ds_channels": [
        {
            "channel_id": 1,
            "frequency": "602 MHz",
            "power": 3.2,          # dBmV
            "snr": 37.5,           # dB
            "modulation": "256QAM",
            "correctable_errors": 150,
            "uncorrectable_errors": 5,
            "docsis_version": "3.0",
        },
        # ... more channels
    ],
    "us_channels": [
        {
            "channel_id": 1,
            "frequency": "37 MHz",
            "power": 42.0,         # dBmV
            "modulation": "64QAM",
            "multiplex": "ATDMA",
            "docsis_version": "3.0",
        },
        # ... more channels
    ],
}
```

### 3. Register the Driver

Update `app/main.py` to select the modem driver based on configuration (e.g., a new `modem_type` setting).

### 4. Add Tests

Create `tests/test_your_modem.py` with unit tests for parsing and edge cases. Mock the HTTP responses.

## Reference Implementations

- `app/fritzbox.py` — The FRITZ!Box driver (current production driver)
- [arris-tg3442de-exporter](https://github.com/icaruseffect/arris-tg3442de-exporter) — Python exporter for ARRIS TG3442DE (Vodafone Station), useful reference for another modem's web interface scraping

## Wanted Drivers

- **Vodafone Station / CommScope**: The most common ISP-provided cable modem in Germany
- **Arris / Technicolor / Sagemcom**: Cover the long tail of ISP-provided hardware
- **SNMP generic driver**: For modems that expose DOCSIS MIBs via SNMP
