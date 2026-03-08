# Vodafone Ultra Hub 7

## Overview

The Vodafone Ultra Hub 7 (manufactured by Sercomm) is a DOCSIS 3.1 cable modem/gateway. DOCSight supports it via the `ultrahub7` driver.

| Property | Value |
|---|---|
| **Driver Key** | `ultrahub7` |
| **Auth Method** | AES-CCM encryption + PBKDF2 |
| **DOCSIS Version** | 3.1 |
| **Default IP** | `192.168.1.1` |
| **Channels** | SC-QAM + OFDM (downstream), ATDMA + OFDMA (upstream) |

## Setup

1. Set **Modem Type** to `Vodafone Ultra Hub 7` in DOCSight settings
2. Enter the modem's admin password (no username needed)
3. Default modem IP: `192.168.1.1`

## Known Observations

### Encrypted Authentication

The Ultra Hub 7 uses a multi-step encrypted login:

1. Fetch CSRF token and router ID from the API
2. Fetch the `X_VODAFONE_WebUISecret` salt
3. Derive an AES-128 key using PBKDF2-HMAC-SHA256 (1000 iterations)
4. Encrypt the password with AES-CCM (8-byte tag)
5. Submit the encrypted payload to the login endpoint

This is one of the most complex authentication flows among supported modems.

### Duplicate Session Handling

The modem only allows one active web session. If another session is already active (e.g., someone has the web UI open), the driver detects the `X_INTERNAL_Is_Duplicate` flag, clears its cookies, and retries login with `Push=true` to force-close the stale session.

### Clean JSON API

Unlike many modems that embed data in HTML tables, the Ultra Hub 7 provides clean JSON endpoints for DOCSIS data (`/api/docsis/downstream/list.jst` and `/api/docsis/upstream/list.jst`).

## Bridge Mode

**Status:** Untested, likely compatible.

## Related

- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)
