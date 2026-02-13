# Adding Modem Support

DOCSight currently supports AVM FRITZ!Box Cable routers. Here's how to add support for another cable modem.

## Architecture

DOCSight uses a driver model with two layers:

1. **Modem driver** (`app/fritzbox.py`) — Handles authentication and raw data fetching from the modem's web interface
2. **Analyzer** (`app/analyzer.py`) — Transforms raw modem data into a standardized format, assesses channel health

The analyzer, storage, web UI, and all other components work with the standardized output format and don't need to know which modem produced the data.

## Creating a New Driver

### 1. Create a New Module

Create `app/your_modem.py` with these required functions:

```python
def login(url: str, username: str, password: str) -> str:
    """Authenticate with the modem.
    Return a session token/SID or raise an exception."""
    pass

def get_docsis_data(url: str, session: str) -> dict:
    """Fetch raw DOCSIS channel data from the modem.
    Return a dict that the analyzer can process."""
    pass

def get_device_info(url: str, session: str) -> dict:
    """Fetch device info. Return dict with model and sw_version."""
    return {
        "model": "Your Modem Name",
        "sw_version": "1.0.0",
        # optional:
        "uptime_seconds": 123456,
    }
```

### 2. Raw Data Format

`get_docsis_data()` must return a dict that the analyzer can parse. The FRITZ!Box driver returns data structured like this:

```python
{
    "channelDs": {
        "docsis30": [
            {
                "channelID": 1,
                "frequency": "602 MHz",
                "powerLevel": "3.2",       # string, dBmV
                "mse": "-37.5",            # string, negative dB (DS only)
                "modulation": "256QAM",
                "corrErrors": 150,
                "nonCorrErrors": 5,
            },
            # ... more channels
        ],
        "docsis31": [
            {
                "channelID": 33,
                "frequency": "174 MHz",
                "powerLevel": "-1.2",
                "mer": "35.0",             # string, positive dB (3.1 uses MER)
                "modulation": "1024QAM",
                "corrErrors": 0,
                "nonCorrErrors": 0,
            },
        ],
    },
    "channelUs": {
        "docsis30": [
            {
                "channelID": 1,
                "frequency": "37 MHz",
                "powerLevel": "42.0",
                "modulation": "64QAM",
                "multiplex": "ATDMA",
            },
        ],
        "docsis31": [
            {
                "channelID": 5,
                "frequency": "17 MHz",
                "powerLevel": "36.0",
                "modulation": "16QAM",
                "multiplex": "OFDMA",
            },
        ],
    },
}
```

If your modem provides data in a different structure, you have two options:

**Option A (preferred):** Transform the data in your driver to match this format, so the existing analyzer works unchanged.

**Option B:** Extend `analyzer.py` with a parser for your modem's raw format. This requires more work but may be necessary if the modem's data model is fundamentally different.

### 3. Analyzer Output Format (Reference)

For reference, the analyzer produces this standardized format from the raw data:

```python
{
    "ds_channels": [
        {
            "channel_id": 1,
            "frequency": "602 MHz",
            "power": 3.2,               # float, dBmV
            "snr": 37.5,                # float, dB (absolute)
            "modulation": "256QAM",
            "correctable_errors": 150,
            "uncorrectable_errors": 5,
            "docsis_version": "3.0",     # "3.0" or "3.1"
            "health": "Good",           # Good/Marginal/Poor/Critical
            "health_detail": {...},
        },
    ],
    "us_channels": [
        {
            "channel_id": 1,
            "frequency": "37 MHz",
            "power": 42.0,
            "modulation": "64QAM",
            "multiplex": "ATDMA",
            "docsis_version": "3.0",
            "health": "Good",
            "health_detail": {...},
        },
    ],
}
```

### 4. Register the Driver

Update `app/main.py` to select the modem driver based on configuration (e.g., a `modem_type` setting in config.json).

### 5. Add Tests

Create `tests/test_your_modem.py` with unit tests for login, parsing, and edge cases. Mock all HTTP responses. See `tests/test_fritzbox.py` for the pattern.

## Reference Implementations

- `app/fritzbox.py` — The FRITZ!Box driver (current production driver)
- `app/analyzer.py` — Analyzer that transforms raw data into the standard format (lines 153–233)

## Wanted Drivers

| Modem | Issue | Notes |
|---|---|---|
| **Vodafone Station** (CommScope/Arris TG3442DE) | [#14](https://github.com/itsDNNS/docsight/issues/14) | Most common ISP modem in Germany. [PR #13](https://github.com/itsDNNS/docsight/pull/13) in progress |
| **Technicolor TC4400** | [#24](https://github.com/itsDNNS/docsight/issues/24) | Popular standalone DOCSIS 3.1 modem. `help wanted` |
| **Arris / Sagemcom** | — | Cover the long tail of ISP hardware |
| **SNMP generic driver** | — | For modems that expose DOCSIS MIBs via SNMP |

## Future: Collector Architecture

In DOCSight v2.0 ([Milestone](https://github.com/itsDNNS/docsight/milestone/1)), modem drivers will be integrated into a unified Collector interface ([#23](https://github.com/itsDNNS/docsight/issues/23)). The driver functions described above will remain the same — the Collector wraps them with a standardized `collect()` method.
