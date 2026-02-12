# Reference Values

## DOCSight Thresholds

DOCSight uses the following thresholds to evaluate your connection health. These are based on general DOCSIS best practices and are intentionally **conservative**. The goal is to alert you early so you can start monitoring before a problem becomes critical.

| Metric | 🟢 Good | 🟡 Marginal | 🔴 Poor | Source |
|---|---|---|---|---|
| DS Power | -7 to +7 dBmV | ±7 to ±10 dBmV | > ±10 dBmV | DOCSIS best practice |
| US Power | 35 to 49 dBmV | 50 to 54 dBmV | > 54 dBmV | DOCSIS best practice |
| SNR / MER | > 30 dB | 25 to 30 dB | < 25 dB | DOCSIS best practice |
| Uncorrectable Errors | Low / stable | Increasing | > 10,000 | Empirical |

These values are defined in `app/analyzer.py` and apply uniformly regardless of modulation. This is a simplification (see below).

### Why Conservative?

DOCSight is designed to warn you before your ISP would acknowledge a problem. If DOCSight shows "Marginal," that doesn't mean your ISP has to fix something immediately. It means: keep an eye on this, and if it gets worse, you'll have the data to prove it.

## Vodafone Germany (VFKD) Guidelines

The [Inoffizielles Vodafone-Kabel-Forum](https://www.vodafonekabelforum.de) maintains a detailed [FAQ on modem signal values](https://www.vodafonekabelforum.de/viewtopic.php?t=39941) based on Vodafone's internal service guidelines. These are the official thresholds Vodafone technicians use to evaluate cable connections.

Unlike DOCSight's simplified model, Vodafone's guidelines **differentiate by modulation** and use a **5-tier system**:

### Downstream Power Level (dBmV)

| Tier | 256QAM (DOCSIS 3.0) | 64QAM (DOCSIS 3.0) | 1024QAM (DOCSIS 3.1) |
|---|---|---|---|
| ✅ Regelkonform | -3.9 to 13.0 | -9.9 to 7.0 | -1.9 to 15.0 |
| ⚠️ Tolerierte Abweichung | -5.9 to -4.0 / 13.1 to 18.0 | -11.9 to -10.0 / 7.1 to 12.0 | -3.9 to -2.0 / 15.1 to 20.0 |
| 🔧 Beseitigung Monatsfrist | -7.9 to -6.0 / 18.1 to 20.0 | -13.9 to -12.0 / 12.1 to 14.0 | -5.9 to -4.0 / 20.1 to 22.0 |
| 🔴 Sofortige Beseitigung | < -8.0 / > 20.0 | < -14.0 / > 14.0 | < -6.0 / > 22.0 |

### Upstream Power Level (dBmV)

| Tier | 64QAM (DOCSIS 3.0) | 128QAM (DOCSIS 3.1) |
|---|---|---|
| ✅ Regelkonform | 41.1 to 47.0 | 44.1 to 47.0 |
| ⚠️ Tolerierte Abweichung | 38.1 to 41.0 / 47.1 to 50.0 | 41.1 to 44.0 / 47.1 to 50.0 |
| 🔧 Beseitigung Monatsfrist | 35.1 to 38.0 / 50.1 to 53.0 | 38.1 to 41.0 / 50.1 to 53.0 |
| 🔴 Sofortige Beseitigung | < 35.0 / > 53.0 | < 38.0 / > 53.0 |

### SNR / MER (dB)

| Tier | 256QAM | 1024QAM | 4096QAM |
|---|---|---|---|
| ✅ Regelkonform | > 33.1 | > 37.1 | > 45.1 |
| ⚠️ Tolerierte Abweichung | 31.1 to 33.0 | 35.1 to 37.0 | 43.1 to 45.0 |
| 🔧 Beseitigung Monatsfrist | 29.1 to 31.0 | 33.1 to 35.0 | 41.1 to 43.0 |
| 🔴 Sofortige Beseitigung | < 29.0 | < 33.0 | < 41.0 |

> **Source:** [FAQ zur Interpretation der Pegelwerte](https://www.vodafonekabelforum.de/viewtopic.php?t=39941) im Inoffiziellen Vodafone-Kabel-Forum. These values reflect Vodafone Germany's internal service guidelines and may differ from other ISPs.

## How They Compare

| | DOCSight | Vodafone (256QAM) |
|---|---|---|
| DS Power "okay" | -7 to +7 dBmV | -3.9 to 13.0 dBmV |
| DS Power "warning" | ±7 to ±10 dBmV | Toleriert bis ±18/20 dBmV |
| US Power "okay" | 35 to 49 dBmV | 41.1 to 47.0 dBmV |
| SNR "okay" | > 30 dB | > 33.1 dB |

DOCSight warns earlier on downstream power (our range is narrower). Vodafone's US power "regelkonform" range is actually tighter than ours. SNR is similar, though Vodafone differentiates by modulation level.

In practice: **If Vodafone says "regelkonform" and DOCSight says "Marginal," your values are technically within spec but not ideal.** If both say there's a problem, you have a strong case.

## Community Resources

The **[Inoffizielles Vodafone-Kabel-Forum](https://www.vodafonekabelforum.de)** is the go-to community for cable internet questions in Germany. The forum has years of collective knowledge about DOCSIS, signal analysis, and dealing with ISPs. If you're troubleshooting cable internet issues, it's an invaluable resource alongside DOCSight.

Key threads:
- [FAQ zur Interpretation der Pegelwerte](https://www.vodafonekabelforum.de/viewtopic.php?t=39941) — Complete guide to reading modem signal values
- [Übersicht Modemwerte](https://www.vodafonekabelforum.de/viewtopic.php?t=32353) — Community-collected modem values for comparison
- [vCMTS Harmonics](https://www.vodafonekabelforum.de/viewtopic.php?t=45992) — Discussion about Harmonics vCMTS issues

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
