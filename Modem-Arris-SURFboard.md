# Arris SURFboard (S33 / S34 / SB8200)

## Overview

The Arris SURFboard series includes popular DOCSIS 3.1 cable modems in North America. DOCSight supports the S33, S34, and SB8200 via the `surfboard` driver.

| Property | Value |
|---|---|
| **Driver Key** | `surfboard` |
| **Auth Method** | HNAP1 HMAC with SHA256/MD5 auto-detection handshake |
| **DOCSIS Version** | 3.1 |
| **Default IP** | `192.168.100.1` |
| **HTTPS** | HTTPS preferred; HTTP fallback supported |
| **Channels** | SC-QAM + OFDM (downstream), SC-QAM + OFDMA (upstream) |

## Setup

1. Set **Modem Type** to `Arris SURFboard (S33/S34/SB8200)` in DOCSight settings
2. Enter the modem's admin password (default username: `admin`)
3. Default modem URL: `https://192.168.100.1`

## Known Observations

### HNAP1 Authentication Protocol

The SURFboard uses the HNAP1 (Home Network Administration Protocol) with a two-phase HMAC-SHA256 handshake:

1. **Phase 1:** Request challenge - modem returns Challenge, Cookie, and PublicKey
2. **Key derivation:** PrivateKey = HMAC-SHA256(PublicKey + password, Challenge)
3. **Phase 2:** Login with derived LoginPassword
4. **Subsequent requests:** Every API call includes an `HNAP_AUTH` header with HMAC-SHA256(PrivateKey, timestamp + SOAP action)

### Single Session Per IP

The modem only allows **one active session per IP address**. If DOCSight tries to authenticate while a previous session is still active (e.g., the web UI is open), the modem returns a RELOAD response.

The driver handles this by waiting 10-20 seconds for the old session to expire before retrying.

### Data Format

Channel data is returned in a custom delimited format: pipes (`|+|`) separate channels and carets (`^`) separate fields within a channel. OFDM channels are identified by the "OFDM" string in the modulation field.

### HTTPS with Self-Signed Certificate

Like many cable modems, the SURFboard uses HTTPS with a self-signed certificate. The driver includes a custom TLS adapter to handle this.

## Bridge Mode

**Status:** Untested, likely compatible. Usually reachable at `192.168.100.1`.

## Related

- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)
