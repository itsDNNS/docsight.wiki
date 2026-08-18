# Supported Modems

DOCSight supports multiple built-in cable modem drivers plus a Generic Router mode. Each driver handles the modem's specific authentication protocol and data format.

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
| [Arris SB6141](Modem-Arris-SB6141) | `sb6141` | 3.0 | None | No | [Transposed tables](Modem-Arris-SB6141#transposed-html-tables) |
| [Arris SB6190](Modem-Arris-SB6190) | `sb6190` | 3.0 | Base64 CGI + CSRF nonce | Yes | [Legacy TLS cert](Modem-Arris-SB6190#https-with-legacy-tls-certificate) |
| [Hitron CODA-56](Modem-Hitron-CODA-56) | `hitron` | 3.1 | None | No | [Clean JSON API](Modem-Hitron-CODA-56#clean-json-api) |
| [Sagemcom F@st 3896](Sagemcom-F@st-3896) | `sagemcom` | 3.1 | SHA-512 (XMO JSON-RPC) | No | [OFDMA power reporting](Sagemcom-F@st-3896#ofdma-upstream-power-reporting) |
| [Technicolor CGM4981COM](Modem-Technicolor-CGM4981COM) | `cgm4981` | 3.1 | Form POST + DUKSID session cookie | No | Cox Panoramic Gateway PM8/XB8 |
| Generic (No DOCSIS) | `generic` | - | None | No | Placeholder for standalone features |

## Data Fetch Methods

Modems expose DOCSIS data in various formats. The driver handles all parsing.

| Method | Modems |
|---|---|
| JSON APIs | Ultra Hub 7, Vodafone Station (CGA), SURFboard primary HNAP path, Hitron, Sagemcom |
| HTML table scraping | TC4400, CM3500B, CM8200A, SB6141, SB6190, CGM4981COM, SURFboard fallback |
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

DOCSIS 3.0 only: CH7465 (both variants), SB6141, SB6190

No OFDMA upstream: SB8200 (CBN firmware) - the observed firmware reports no active OFDMA rows, so the lane is left unsupported rather than guessed.

## Don't See Your Modem?

- [Requesting Modem Support](Requesting-Modem-Support) - submit a request for a new driver
- [Adding Modem Support](Adding-Modem-Support) - developer guide for implementing drivers
