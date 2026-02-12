# Reference Values

## DOCSight Thresholds

Since v2026-02-12.9, DOCSight uses **modulation-aware thresholds** based on the official Vodafone Kabel Deutschland (VFKD) service guidelines. Each channel is assessed individually based on its actual modulation.

All thresholds are defined in `app/thresholds.json` and can be customized for your ISP.

### Downstream Power Level (dBmV)

| Tier | 256QAM (DOCSIS 3.0/3.1) | 64QAM (DOCSIS 3.0/3.1) | 1024QAM (DOCSIS 3.1) |
|---|---|---|---|
| ✅ Regelkonform | -3.9 to 13.0 | -9.9 to 7.0 | -1.9 to 15.0 |
| ⚠️ Tolerierte Abweichung | -5.9 to -4.0 / 13.1 to 18.0 | -11.9 to -10.0 / 7.1 to 12.0 | -3.9 to -2.0 / 15.1 to 20.0 |
| 🔧 Beseitigung Monatsfrist | -7.9 to -6.0 / 18.1 to 20.0 | -13.9 to -12.0 / 12.1 to 14.0 | -5.9 to -4.0 / 20.1 to 22.0 |
| 🔴 Sofortige Beseitigung | < -8.0 / > 20.0 | < -14.0 / > 14.0 | < -6.0 / > 22.0 |

### Upstream Power Level (dBmV)

| Tier | EuroDOCSIS 3.0 | DOCSIS 3.1 |
|---|---|---|
| ✅ Regelkonform | 41.1 to 47.0 | 44.1 to 47.0 |
| ⚠️ Tolerierte Abweichung | 37.1 to 41.0 / 47.1 to 51.0 | 41.1 to 44.0 / 47.1 to 48.0 |
| 🔧 Beseitigung Monatsfrist | 35.1 to 37.0 / 51.1 to 53.0 | 38.1 to 41.0 / 48.1 to 50.0 |
| 🔴 Sofortige Beseitigung | < 35.0 / > 53.0 | < 38.0 / > 50.0 |

> ⚠️ **Fritz!Box DOCSIS 3.1 Upstream Bug**: Fritz!Box displays DOCSIS 3.1 upstream power 6 dB lower than the actual value. DOCSight's `thresholds.json` already accounts for this offset.

### SNR / MER (dB)

| Tier | 64QAM | 256QAM | 1024QAM |
|---|---|---|---|
| ✅ Regelkonform | > 27.0 | > 33.0 | > 39.0 |
| ⚠️ Tolerierte Abweichung | 26.0 to 27.0 | 32.0 to 33.0 | 38.0 to 39.0 |
| 🔧 Beseitigung Monatsfrist | 24.0 to 26.0 | 30.0 to 32.0 | 36.0 to 38.0 |
| 🔴 Sofortige Beseitigung | < 24.0 | < 30.0 | < 36.0 |

> **Note:** Fritz!Box shows MSE as negative values. DOCSight uses the absolute value for comparison.

### Customizing Thresholds

All values live in `app/thresholds.json`. To adjust for your ISP:

1. Mount the file or edit it inside the container
2. Modify the values for your modulation type
3. Restart the container

If the file is missing or corrupt, DOCSight falls back to hardcoded defaults (256QAM VFKD values).

### Where Do These Values Come From?

DOCSight's thresholds are based on the **Vodafone Kabel Deutschland (VFKD) service guidelines**, as documented in the [Inoffizielles Vodafone-Kabel-Forum FAQ](https://www.vodafonekabelforum.de/viewtopic.php?t=39941). These are the same thresholds Vodafone technicians use to evaluate cable connections.

The VFKD guidelines are consistent with (but more specific than) the CableLabs EuroDOCSIS specifications:
- [EuroDOCSIS 3.0 Physical Layer Specification](https://www.cablelabs.com/wp-content/uploads/specdocs/CM-SP-PHYv3.0-I12-150305.pdf) (CM-SP-PHYv3.0-I12-150305)
- [DOCSIS 3.1 Physical Layer Specification](https://www.cablelabs.com/specifications/CM-SP-PHYv3.1)

## Modulation Quality

Higher modulation = more data per signal = more speed. Downgrades indicate signal problems.

| Modulation | Typical Use | Quality |
|---|---|---|
| 4096QAM | DOCSIS 3.1 OFDM | Excellent |
| 1024QAM | DOCSIS 3.1 | Very good |
| 256QAM | DOCSIS 3.0 DS standard | Good |
| 64QAM | DOCSIS 3.0 US standard | Normal (upstream) |
| 16QAM | Fallback | Degraded |
| 4QAM / QPSK | Emergency fallback | Critical |

## Community Resources

The **[Inoffizielles Vodafone-Kabel-Forum](https://www.vodafonekabelforum.de)** is the go-to community for cable internet questions in Germany. Key threads:

- [FAQ zur Interpretation der Pegelwerte](https://www.vodafonekabelforum.de/viewtopic.php?t=39941) — Complete guide to reading modem signal values
- [Übersicht Modemwerte](https://www.vodafonekabelforum.de/viewtopic.php?t=32353) — Community-collected modem values for comparison
