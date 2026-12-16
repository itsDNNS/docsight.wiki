# Supported Modems

DOCSight supports 22 built-in cable modem drivers plus a Generic Router mode. Each driver handles the modem's specific authentication protocol and data format. [Community driver modules](Modules#driver-modules) can add or override drivers.

The setup wizard asks for the connection type first and then offers a searchable modem list grouped by manufacturer, with typical providers or regions as hints. Search for the manufacturer, model, or provider printed on the label of your device, or click **Search my network for the modem** to let DOCSight suggest a model from the start page at a common local address (see [First-Time Setup](Installation#step-1-of-the-wizard-modem-connection)).

## Driver Overview

| Modem | Driver Key | DOCSIS | Auth | HTTPS | Quirks |
|---|---|---|---|---|---|
| [AVM FRITZ!Box](Modem-FRITZ!Box) | `fritzbox` | 3.0 + 3.1 | SID session | No | [+6 dB OFDMA offset](Modem-FRITZ!Box#docsis-31-upstream-power-6-db-offset) |
| [Technicolor TC4400](Modem-Technicolor-TC4400) | `tc4400` | 3.1 | HTTP Basic | No | [~20s response time](Modem-Technicolor-TC4400#slow-response-time) |
| [Vodafone Ultra Hub 7](Modem-Vodafone-Ultra-Hub-7) | `ultrahub7` | 3.1 | AES-CCM + PBKDF2 | No | [Duplicate session handling](Modem-Vodafone-Ultra-Hub-7#duplicate-session-handling) |
| [Vodafone Station](Modem-Vodafone-Station) | `vodafone_station` | 3.0 + 3.1 | Auto-detect (CGA/TG) | No | [Two hardware platforms](Modem-Vodafone-Station#two-completely-different-hardware-platforms) |
| [Compal CH7465](Modem-Compal-CH7465) | `ch7465` | 3.0 | XML + SHA-256 session | No | [Token refresh per request](Modem-Compal-CH7465#session-token-refresh-per-request) |
| [Compal CH7465 (Play)](Modem-Compal-CH7465) | `ch7465_play` | 3.0 | XML + plaintext session | No | [Separate firmware variant](Modem-Compal-CH7465#two-firmware-variants) |
| [Netgear CM1000](Modem-Netgear-CM1000) | `cm1000` | 3.1 | HTTP Basic + form fallback | No | [JavaScript values with HTML-table fallback](Modem-Netgear-CM1000#channel-data-formats) |
| [Netgear CM3000](Modem-Netgear-CM3000) | `cm3000` | 3.1 | Direct status page + form fallback | No | [JS variable parsing](Modem-Netgear-CM3000#javascript-variable-parsing) |
| [Arris CM3500B](Modem-Arris-CM3500B) | `cm3500` | 3.1 | Form POST | Yes | [Auto HTTPS upgrade](Modem-Arris-CM3500B#https-with-self-signed-certificate) |
| [Arris SURFboard](Modem-Arris-SURFboard) | `surfboard` | 3.1 | HNAP1 HMAC (SHA256/MD5 auto-detect) + HTML fallback | HTTPS preferred, HTTP fallback | [Single session per IP](Modem-Arris-SURFboard#single-session-per-ip) |
| Arris SURFboard SB8200 (CBN firmware) | `sb8200_cbn` | 3.1 | XML + AES-256-CBC login envelope | Yes | `SB8200v3` units serving the CBN web UI instead of HNAP1 |
| [Arris CM8200A](Modem-Arris-CM8200A) | `cm8200` | 3.1 | Base64 query string | Yes | [Malformed cookies](Modem-Arris-CM8200A#unusual-cookie-authentication) |
| Arris SB6183 | `sb6183` | 3.0 | None | No | Bonded-channel tables on `/RgConnect.asp`, product info on `/RgSwInfo.asp` |
| [Arris SB6141](Modem-Arris-SB6141) | `sb6141` | 3.0 | None | No | [Transposed tables](Modem-Arris-SB6141#transposed-html-tables) |
| [Arris SB6190](Modem-Arris-SB6190) | `sb6190` | 3.0 | Base64 CGI + CSRF nonce | Yes | [Legacy TLS cert](Modem-Arris-SB6190#https-with-legacy-tls-certificate) |
| [Hitron CODA-56](Modem-Hitron-CODA-56) | `hitron` | 3.1 | None | No | [Clean JSON API](Modem-Hitron-CODA-56#clean-json-api) |
| Hitron CODA-4680 | `hitron_coda_4680` | 3.1 | Form login | Legacy TLS supported | Backbone endpoints under `/1/Device/CM`; different payloads from the CODA-56 |
| [Sagemcom F@st 3896](Sagemcom-F@st-3896) | `sagemcom` | 3.1 | SHA-512 (XMO JSON-RPC) | No | [OFDMA power reporting](Sagemcom-F@st-3896#ofdma-upstream-power-reporting) |
| Sagemcom F3896LG (Virgin Media Hub 5, Ziggo) | `f3896lg` | 3.1 | None (read-only REST) | Yes, self-signed | Liberty Global `/rest/v1` firmware; OFDM/OFDMA power and MER reported ×10; no firmware version in the API |
| [PYUR FAST3896-15 (experimental)](Modem-PYUR-FAST3896-15) | `pyur_fast3896` | 3.1 | `/api/v1` session, SHA512-crypt challenge, password only | No | separate protocol from XMO and Liberty Global REST |
| Sercom DM1000 | `sercom_dm1000` | 3.1 | Form login (`/setup.cgi`), default user `technician` | No | JSON tables selected by a `todo` query parameter |
| [Technicolor CGM4981COM](Modem-Technicolor-CGM4981COM) | `cgm4981` | 3.1 | Form POST + DUKSID session cookie | No | Cox Panoramic Gateway PM8/XB8 |
| Generic (No DOCSIS) | `generic` | - | None | No | Placeholder for standalone features |

## Data Fetch Methods

Modems expose DOCSIS data in various formats. The driver handles all parsing.

| Method | Modems |
|---|---|
| JSON APIs | Ultra Hub 7, Vodafone Station (CGA), SURFboard primary HNAP path, Hitron CODA-56 and CODA-4680, Sagemcom XMO, F3896LG REST, PYUR `/api/v1`, Sercom DM1000 |
| HTML table scraping | TC4400, CM3500B, CM8200A, SB6141, SB6183, SB6190, CGM4981COM, SURFboard fallback |
| XML APIs | CH7465 (both variants), SB8200 (CBN firmware) |
| JavaScript variable extraction | CM1000, CM3000 |
| HTML + embedded JS arrays | Vodafone Station (TG) |
| Legacy module | FRITZ!Box |

## Channel Support

| Feature | DOCSIS 3.0 Modems | DOCSIS 3.1 Modems |
|---|---|---|
| SC-QAM Downstream | All | All |
| SC-QAM Upstream | All | All |
| OFDM Downstream | - | All 3.1 modems |
| OFDMA Upstream | - | All 3.1 modems |

DOCSIS 3.0 only: CH7465 (both variants), SB6141, SB6183, SB6190

The exact parser profile behind each driver is listed in the [driver-to-profile matrix](Architecture#driver-to-profile-matrix).

No OFDMA upstream: SB8200 (CBN firmware) - the observed firmware reports no active OFDMA rows, so the lane is left unsupported rather than guessed.

## No DOCSIS Channels

If a poll of a cable modem returns no downstream and no upstream channels, DOCSight treats it as a read error: *Modem reading failed: no DOCSIS channels found*. No snapshot is stored for that poll, so the reading is missing from the history instead of showing an empty line. Typical causes are a lost sync or channel data the modem no longer exposes, for example after a firmware update. Channels in one direction are enough for a snapshot. Generic Router mode is not affected.

**Test Connection** in the setup wizard applies the same check (see [First-Time Setup](Installation#step-1-of-the-wizard-modem-connection)).

## Don't See Your Modem?

- [Requesting Modem Support](Requesting-Modem-Support) - submit a request for a new driver
- [Adding Modem Support](Adding-Modem-Support) - developer guide for implementing drivers
