# Arris / Motorola SB6141

## Overview

The Arris (Motorola) SB6141 is a legacy DOCSIS 3.0 cable modem. DOCSight supports it via the `sb6141` driver. This driver may also work with similar models (SB6121, SB6183) that use the same web interface format. The SB6190 has its own dedicated driver -- see [Arris SB6190](Modem-Arris-SB6190).

| Property | Value |
|---|---|
| **Driver Key** | `sb6141` |
| **Auth Method** | None (no authentication) |
| **DOCSIS Version** | 3.0 |
| **Default IP** | `192.168.100.1` |
| **Channels** | SC-QAM (downstream + upstream) |

## Setup

1. Set **Modem Type** to `Arris/Motorola SB6141` in DOCSight settings
2. No password needed - the modem has no authentication
3. Default modem IP: `192.168.100.1`

## Known Observations

### Transposed HTML Tables

Unlike most modems where each row is a channel, the SB6141 uses **transposed tables**: each row is a metric (frequency, power, SNR, etc.) and each column is a channel. The driver handles this layout by reading columns instead of rows.

### Combined Upstream Modulation Format

The modem reports upstream modulation in a bracket-prefixed format with multiple entries separated by `<br>` tags:

```
[3] QPSK [3] 64QAM
```

The driver extracts the last (highest) modulation value.

### Separate Error Count Table

Error counts (correctable and uncorrectable) are in a separate "Signal Status (Codewords)" table, not in the main channel table. The driver matches error data to channels by column position.

### No DOCSIS 3.1 Support

The SB6141 is DOCSIS 3.0 only - no OFDM or OFDMA channels are available.

### Issue Reference

See [Issue #174](https://github.com/itsDNNS/docsight/issues/174) for the original driver request.

## Bridge Mode

**Status:** Untested, likely compatible. Usually reachable at `192.168.100.1`.

## Related

- [Adding Modem Support](Adding-Modem-Support)
- [Reference Values](Reference-Values)
- [Bridge Mode Compatibility](Bridge-Mode-Compatibility)
