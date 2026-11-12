# Reference Values

## DOCSight Thresholds

DOCSight uses **modulation-aware thresholds** based on the official Vodafone Kabel Deutschland (VFKD) service guidelines. Each channel is assessed individually based on its actual modulation.

Since v2026-02-28.6, thresholds are managed as **[modules](#regional-threshold-profiles)** — the built-in VFKD profile is active by default, and community members can contribute regional profiles for other ISPs.

### Downstream Power Level (dBmV)

| Tier | 64QAM | 256QAM | 1024QAM | 4096QAM (OFDM) |
|---|---|---|---|---|
| ✅ Good | -10.0 to 7.0 | -4.0 to 13.0 | -2.0 to 15.0 | -2.0 to 15.0 |
| ⚠️ Warning band | -12.0 to 12.0 | -6.0 to 15.0 | -4.0 to 16.0 | -4.0 to 16.0 |
| 🔴 Critical outside | < -14.0 / > 16.0 | < -8.0 / > 16.0 | < -6.0 / > 16.0 | < -6.0 / > 16.0 |

> **SC-QAM vs OFDM:** 64QAM and 256QAM are SC-QAM channels (DOCSIS 3.0, 8 MHz each). 1024QAM and 4096QAM are typically OFDM channels (DOCSIS 3.1, up to 192 MHz). Power thresholds for 4096QAM are the same as 1024QAM since OFDM power measurement follows the same per-subcarrier rules.

### Upstream Power Level (dBmV)

| Tier | SC-QAM (EuroDOCSIS 3.0) | OFDMA (DOCSIS 3.1) |
|---|---|---|
| ✅ Good | 41.1 to 47.0 | 17.0 to 47.0 |
| 🟡 Tolerated | 37.1 to 41.0 / 47.1 to 51.0 | 47.1 to 48.0 |
| ⚠️ Warning | below 37.1 / 51.1 to 53.0 | below 17.0 / 48.1 to 50.0 |
| 🔴 Critical | above 53.0 | above 50.0 |

> **Low upstream power is never critical.** The Vodafone specification defines no absolute lower upstream limit, so low SC-QAM power is rated at most as a warning.
>
> **Low OFDMA power is not rated.** The specification gives no OFDM level range (table 9: "N/A"), and DOCSIS 3.1 only defines what a modem can transmit. On OFDMA, line quality shows through the OFDMA profile modulation and through sudden power changes in the event log. Values below 17.0 dBmV (DOCSIS 3.1 P1.6min) are rated as a warning because no modem transmits that low. The OFDMA upper limits are DOCSight conventions.
>
> **FRITZ!Box DOCSIS 3.1 upstream:** the FRITZ!Box shows DOCSIS 3.1 upstream power about 6 dB lower than other modems. DOCSight's FRITZ!Box driver adds 6 dB, see [FRITZ!Box](Modem-FRITZ!Box#docsis-31-upstream-power-6-db-offset).

### SNR / MER (dB)

| Tier | 64QAM | 256QAM | 1024QAM | 4096QAM (OFDM) |
|---|---|---|---|---|
| ✅ Good | ≥ 27.0 | ≥ 33.0 | ≥ 39.0 | ≥ 40.0 |
| ⚠️ Warning minimum | 25.0 | 31.0 | 37.0 | 38.0 |
| 🔴 Critical below | < 23.0 | < 29.0 | < 36.0 | < 36.0 |

> **Note:** Fritz!Box shows MSE as negative values. DOCSight uses the absolute value for comparison.
>
> **4096QAM SNR:** The CableLabs DOCSIS 3.1 PHY specification (Table 46) defines a minimum MER of 39 dB for 4096-QAM. DOCSight uses 40 dB as the "good" threshold to provide a comfortable operating margin above the spec minimum.

### Regional Threshold Profiles

Since v2026-02-28.6, thresholds are managed through the **module system**. The built-in VFKD profile ships as `docsight.thresholds_vfkd` (registered from `app/threshold_profiles.py`) and is active by default. You can switch profiles in **Settings > Extensions**, where threshold profiles form a single choice.

**Using a different profile:**

1. Download or create a threshold module (see [TEMPLATE-THRESHOLDS](https://github.com/itsDNNS/docsight-modules/tree/main/TEMPLATE-THRESHOLDS))
2. Mount it into DOCSight: `-v ./your-profile:/data/modules/your-profile` (or set `MODULES_DIR` for another module path)
3. Restart and select it in Settings > Extensions — the previous profile is deactivated

Only one threshold profile can be active at a time. In **Settings > Extensions**, threshold profiles are radio buttons, and the selected one is the active profile.

**Contributing regional profiles:** If your ISP uses different thresholds (e.g., Vodafone NRW/BW, Comcast, Virgin Media), consider contributing a profile to the [Community Module Registry](https://github.com/itsDNNS/docsight-modules). See [#121](https://github.com/itsDNNS/docsight/issues/121) for ongoing discussion about regional values.

If no threshold module is loaded, DOCSight falls back to hardcoded VFKD defaults.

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
