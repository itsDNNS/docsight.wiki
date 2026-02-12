# Reference Values

These are the standard DOCSIS thresholds DOCSight uses to evaluate your connection health.

## Signal Levels

| Metric | 🟢 Good | 🟡 Marginal | 🔴 Poor |
|---|---|---|---|
| DS Power | -7 to +7 dBmV | ±7 to ±10 dBmV | > ±10 dBmV |
| US Power | 35 to 49 dBmV | 50 to 54 dBmV | > 54 dBmV |
| SNR / MER | > 30 dB | 25 to 30 dB | < 25 dB |
| Uncorrectable Errors | Low / stable | Increasing | > 10,000 or rapidly growing |

## What These Mean

### Downstream Power
The signal strength from your ISP to your modem. Values close to 0 dBmV are ideal. Too high or too low means the signal has to travel too far or passes through damaged/corroded cable.

### Upstream Power
How hard your modem has to "shout" to reach the CMTS. Higher values mean more effort required, which reduces signal quality. If your modem maxes out at 54+ dBmV, it's struggling.

### SNR (Signal-to-Noise Ratio)
The ratio between useful signal and background noise. Higher is better. Below 25 dB, your modem can't reliably decode data and has to fall back to lower modulation (fewer "lanes"), reducing your speed.

### Uncorrectable Errors
Packets that couldn't be repaired by error correction. These directly cause:
- Buffering during video streaming
- Lag spikes in gaming
- Web pages loading slowly or timing out
- VoIP call dropouts

A few hundred are normal over time. Thousands in a short period indicate a real problem.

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
