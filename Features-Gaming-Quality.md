# Gaming Quality Index

The Gaming Quality Index is a heuristic summary of the latest complete [Speedtest Tracker](Features-Speedtest) result. It rates latency, jitter, and packet loss on a 0–100 scale and shows an A–F grade. It does not measure performance to game servers and does not predict how individual games will behave.

> **Changed in `v2026-09-16.1`:** earlier releases mixed DOCSIS health and SNR headroom into a weighted score and showed per-genre game predictions. The index is now based only on measured network values, and DOCSIS health does not contribute. Use [Signal Trends](Features-Signal-Trends) and the [line status on Home](Features-Dashboard#line-status) for cable signal health.

## How it works

Each component is scored from the latest Speedtest result:

| Component | Measured value | Score |
|---|---|---|
| **Latency** (ping) | ms | < 20 ms = 100, 20–50 = 80, 50–80 = 60, 80–120 = 30, > 120 = 0 |
| **Jitter** | ms | < 5 ms = 100, 5–15 = 80, 15–30 = 60, 30–50 = 30, > 50 = 0 |
| **Packet loss** | % | 0% = 100, < 0.5% = 80, < 1% = 60, < 2% = 30, ≥ 2% = 0 |

The overall score is the **lowest** of the three component scores: good latency cannot compensate for packet loss or unstable response times.

All three measurements must be present, finite, and non-negative, and packet loss must not exceed 100%. If any measurement is missing, DOCSight shows no score or grade instead of treating the missing value as zero. Results stored by older versions as `0` cannot be distinguished from real zero measurements and are not rewritten.

### Grades

| Grade | Score | Label |
|---|---|---|
| **A** | 90–100 | Excellent |
| **B** | 75–89 | Good |
| **C** | 50–74 | Fair |
| **D** | 25–49 | Poor |
| **F** | 0–24 | Bad |

## Where it appears

- **Gaming Quality view** (**Connection > Gaming Quality**): the grade, the score, the timestamp of the Speedtest result it is based on, and a score breakdown per component with the measured value. Without any Speedtest result, the view says *Speedtest data missing* and offers **Set up Speedtest Tracker**. If the latest result lacks latency, jitter or packet loss, the view names the missing values instead; some Speedtest servers do not report every value.
- **Home context row:** a **Gaming** badge with the grade. Green for A/B, orange for C, red for D/F; hover to see the numeric score.

## Enabling the Gaming Quality Index

The Gaming Quality Index is **enabled by default** (always on in Demo Mode). To disable it:

1. Go to **Settings > Extensions**
2. Turn off **Gaming Quality Index**
3. The switch saves at once; there is nothing else to save.

Or via environment variable:

```
GAMING_QUALITY_ENABLED=false
```

## Home Assistant

Two MQTT sensors are published automatically:

| Sensor | Description |
|---|---|
| `sensor.docsight_gaming_quality_score` | Numeric score (0–100, unit: %) |
| `sensor.docsight_gaming_quality_grade` | Letter grade (A/B/C/D/F) |

These sensors are available regardless of the web UI toggle. When no complete Speedtest result is available, DOCSight clears the retained score and grade messages instead of publishing a stale or zero value.

### Example automation

```yaml
automation:
  - alias: "Gaming Quality Alert"
    trigger:
      - platform: numeric_state
        entity_id: sensor.docsight_gaming_quality_score
        below: 50
    action:
      - service: notify.mobile_app
        data:
          title: "Gaming Quality: Poor"
          message: "Score dropped to {{ states('sensor.docsight_gaming_quality_score') }}/100 ({{ states('sensor.docsight_gaming_quality_grade') }})"
```

## API

`GET /api/gaming-score` returns `enabled`, `score`, `grade`, `has_speedtest`, `components` (each with `score`, measured `value`, and `unit`), and the `raw` measured values. Without a complete Speedtest result, `score` and `grade` are `null` and `components` is empty. The former `weight`, DOCSIS/SNR components, and `genres` fields have been removed.
