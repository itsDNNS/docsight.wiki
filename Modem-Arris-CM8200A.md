# Arris Touchstone CM8200A

## Overview

The Arris Touchstone CM8200A is a DOCSIS 3.1 cable modem based on Broadcom reference design, commonly deployed by North American ISPs. DOCSight supports it via the `cm8200` driver.

| Property | Value |
|---|---|
| **Driver Key** | `cm8200` |
| **Auth Method** | Base64 query string (IP-based session) |
| **DOCSIS Version** | 3.1 |
| **Default IP** | `192.168.100.1` |
| **HTTPS Required** | Yes |
| **Channels** | SC-QAM + OFDM (downstream), SC-QAM + OFDMA (upstream) |

## Setup

1. Set **Modem Type** to `Arris Touchstone CM8200A` in DOCSight settings
2. Enter the modem's admin password (default username: `admin`)
3. Default modem URL: `https://192.168.100.1`

## Known Observations

### Unusual Cookie Authentication

The CM8200A has a firmware quirk where the `Set-Cookie` header in login responses is malformed. The modem's own JavaScript (`main_arris.js`) works around this by writing the raw `Set-Cookie` string directly into the `Cookie` header.

The DOCSight driver replicates this behavior, producing a cookie that looks like:

```
Cookie: HttpOnly: true, Secure: true; credential={token}
```

This is intentional and matches how the modem's own web interface authenticates.

### Brute-Force Lockout

After too many failed login attempts, the modem locks out the IP for approximately **5 minutes**. There is no visible error message - the modem simply returns the login page instead of the status page. The driver detects this by checking response content length.

### Legacy TLS Support

The CM8200A's factory Broadcom certificate uses 1024-bit RSA keys, which modern TLS libraries reject by default. The driver includes a custom TLS adapter (`_LegacyTLSAdapter`) that lowers the security level to accommodate this.

### OFDM Channel Detection

The CM8200A labels OFDM downstream channels as "Other" in the modulation column, and OFDMA upstream channels as "OFDM Upstream". The driver maps these to the correct channel types.

### Issue Reference

See [Issue #168](https://github.com/itsDNNS/docsight/issues/168) for the original driver request.

## Bridge Mode

**Status:** Untested, likely compatible. Usually reachable at `192.168.100.1`.

## Related

- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)
