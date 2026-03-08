# Arris CM3500B

## Overview

The Arris CM3500B is a EuroDOCSIS 3.1 cable modem. DOCSight supports it via the `cm3500` driver.

| Property | Value |
|---|---|
| **Driver Key** | `cm3500` |
| **Auth Method** | Form POST (IP-based session) |
| **DOCSIS Version** | 3.1 / EuroDOCSIS 3.0 |
| **Default IP** | `192.168.100.1` |
| **HTTPS Required** | Yes |
| **Channels** | SC-QAM + OFDM (downstream), ATDMA + OFDMA (upstream) |

## Setup

1. Set **Modem Type** to `Arris CM3500B` in DOCSight settings
2. Enter the modem's admin password (default username: `admin`)
3. Default modem URL: `https://192.168.100.1`

**Important:** The CM3500B requires HTTPS. If you enter an HTTP URL, the driver automatically upgrades it to HTTPS.

## Known Observations

### HTTPS with Self-Signed Certificate

The CM3500B only serves its web interface over HTTPS with a self-signed certificate. The driver disables SSL verification to handle this.

### HTML Table Identification by Heading

DOCSIS data is presented in HTML tables on `/cgi-bin/status_cgi`. The driver identifies channel types by the `<h4>` heading preceding each table:

- "Downstream QAM" - SC-QAM downstream
- "Downstream OFDM" - OFDM downstream
- "Upstream QAM" - ATDMA upstream
- "Upstream OFDM" - OFDMA upstream

### Auto-Assigned OFDM/OFDMA Channel IDs

OFDM and OFDMA channels don't always have explicit channel IDs in the HTML. The driver auto-assigns IDs starting at 200 for these channels.

## Bridge Mode

**Status:** Untested, likely compatible.

## Related

- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)
