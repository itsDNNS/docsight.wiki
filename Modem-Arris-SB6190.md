# Arris SB6190

## Overview

The Arris SB6190 is a DOCSIS 3.0 cable modem with 32 downstream and 4 upstream channels. DOCSight supports it via the `sb6190` driver. Unlike the older SB6141 which has an open status page, the SB6190 requires HTTPS authentication via a CGI-based login.

| Property | Value |
|---|---|
| **Driver Key** | `sb6190` |
| **Auth Method** | Base64 CGI POST with CSRF nonce |
| **DOCSIS Version** | 3.0 |
| **Default IP** | `192.168.100.1` |
| **HTTPS Required** | Yes |
| **Channels** | SC-QAM (downstream + upstream) |

## Setup

1. Set **Modem Type** to `Arris SB6190` in DOCSight settings
2. Enter the modem's admin password (default username: `admin`)
3. Default modem URL: `https://192.168.100.1`

> If you configure `http://` instead of `https://`, the driver automatically upgrades the URL to HTTPS.

## Known Observations

### HTTPS with Legacy TLS Certificate

The SB6190 ships with a self-signed certificate using a 1024-bit DH key that modern TLS libraries reject by default. The driver includes a custom TLS adapter that lowers the security level to accommodate this. All communication stays on your local network.

### CGI-Based Authentication

The SB6190's login page uses a JavaScript-driven flow that URL-encodes the full `username=...` and `password=...` strings before Base64 encoding them, along with a random CSRF nonce. The driver replicates this exact encoding, which differs from typical Base64-credential schemes.

The login endpoint is `/cgi-bin/adv_pwd_cgi`. After authentication, the driver verifies that the authenticated status page is actually returned (contains channel tables) before proceeding.

### Standard HTML Tables

Unlike the SB6141 which uses transposed tables (metrics as rows, channels as columns), the SB6190 uses a conventional layout where each row is one channel. This makes parsing more straightforward.

### No DOCSIS 3.1 Support

The SB6190 is DOCSIS 3.0 only - no OFDM or OFDMA channels are available.

### Issue Reference

See [Issue #192](https://github.com/itsDNNS/docsight/issues/192) for the original driver request. Community-contributed by [@jordanruthe](https://github.com/jordanruthe).

## Bridge Mode

**Status:** Untested, likely compatible. Usually reachable at `192.168.100.1`.

## Related

- [Arris SB6141](Modem-Arris-SB6141) -- older model without authentication
- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)
