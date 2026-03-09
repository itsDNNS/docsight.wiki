# Netgear CM3000 (Nighthawk)

## Overview

The Netgear CM3000 is a DOCSIS 3.1 cable modem from the Nighthawk series, commonly deployed in North America. DOCSight supports it via the `cm3000` driver.

| Property | Value |
|---|---|
| **Driver Key** | `cm3000` |
| **Auth Method** | HTTP Basic Auth |
| **DOCSIS Version** | 3.1 |
| **Default IP** | `192.168.100.1` |
| **Channels** | SC-QAM + OFDM (downstream), ATDMA + OFDMA (upstream) |

## Setup

1. Set **Modem Type** to `Netgear CM3000` in DOCSight settings
2. Enter the modem's admin password (default username: `admin`)
3. Default modem IP: `192.168.100.1`

## Known Observations

### JavaScript Variable Parsing

The CM3000 has no JSON API or structured HTML tables. DOCSIS data is embedded as **pipe-delimited JavaScript variables** inside `/DocsisStatus.htm`. For example:

```
function InitDsTableTagValue() {
    var tagValueList = '1|Locked|256QAM|33|699.0|2.3|38.1|12345|0|...';
}
```

The driver extracts these strings using regex and parses the pipe-separated fields. Five separate JS functions provide data for:

- SC-QAM downstream channels (9 fields per channel)
- ATDMA upstream channels (7 fields)
- OFDM downstream channels (11 fields)
- OFDMA upstream channels (6 fields)
- System info including uptime

### Stale TCP Connection Recovery

After container restarts or network interruptions, the first connection attempt may fail due to stale TCP state. The driver automatically retries with a fresh session.

## Bridge Mode

**Status:** Untested, likely compatible.

## Related

- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)

### First Poll Cache Bug (Fixed in v2026-03-09.1)

Earlier versions had a bug where the first poll after setup returned 0 channels. The status page HTML was cached during login but consumed by device info extraction before channel parsing ran. This caused the dashboard to show "Generic Router Mode" until the second poll cycle (15 minutes later). Fixed by keeping the cache for the entire collect cycle.

If you experience this issue, update to the latest image.
