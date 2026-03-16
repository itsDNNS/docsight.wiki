# Smart Capture

Smart Capture automatically triggers speedtests when DOCSight detects signal degradation, capturing real performance data at the exact moment problems occur.

> **Availability:** Requires [Speedtest Tracker](Features-Speedtest) integration. Enable in Settings > Smart Capture.

![Smart Capture Settings](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/smart-capture-settings.png)

## Why This Matters

Signal degradation is often fleeting. Your downstream SNR drops for ten minutes during peak hours, or your modem briefly falls back to a lower QAM level. By the time you notice and manually run a speedtest, conditions have already recovered. Smart Capture solves this timing problem by firing a speedtest automatically the moment degradation is detected, so you get performance evidence that matches the signal event.

## How It Works

1. **Event detection** -- DOCSight's event detector spots a signal change (modulation downgrade, SNR drop, error spike, or health state change)
2. **Trigger matching** -- Smart Capture checks whether the event matches any enabled trigger
3. **Guardrail evaluation** -- Flapping detection, cooldowns, and hourly limits are checked to prevent excessive testing
4. **Action firing** -- If all guardrails pass, the Speedtest Tracker adapter triggers a new speedtest
5. **Result linking** -- When the speedtest completes, Smart Capture matches the result back to the triggering event

The entire chain runs automatically. Each execution is logged with its status, so you can see exactly what happened and why.

## Trigger Events

| Trigger | Description | Default |
|---|---|---|
| **Modulation downgrade** | Fires when QAM level drops on any channel (e.g. 256QAM to 64QAM). Only downgrades with severity warning or critical. | Enabled |
| **SNR degradation** | Fires when signal-to-noise ratio drops below warning threshold | Disabled |
| **Error spike** | Fires when uncorrectable errors jump significantly between polls | Disabled |
| **Health change** | Fires when connection health degrades to marginal or critical | Disabled |

Only modulation downgrade is enabled by default. The other triggers can produce more frequent events depending on your line quality, so enable them gradually and monitor the execution history.

## Guardrails

Smart Capture includes rate limiting to prevent excessive speedtest triggers:

| Guardrail | Default | Description |
|---|---|---|
| **Global cooldown** | 300s (5 min) | Minimum time between any two Smart Capture actions. Set to 0 to disable. |
| **Per-trigger cooldown** | 900s (15 min) | Minimum time between actions from the same trigger type. Set to 0 to disable. |
| **Max actions per hour** | 4 | Hard limit on total speedtest triggers per hour |
| **Flapping detection** | 3 events in 3600s | Blocks all triggers if more than 3 trigger matches occur within one hour. Prevents runaway testing during sustained instability. |

Guardrails are evaluated in order: flapping detection first, then global cooldown, per-trigger cooldown, and hourly limit. If any guardrail blocks, the execution is logged as `suppressed` with the reason.

## Execution History

The settings panel shows a table of recent executions with timestamp, trigger type, status, and details. Statuses:

| Status | Meaning |
|---|---|
| **Pending** | Trigger matched and guardrails passed, waiting for adapter |
| **Fired** | Speedtest was successfully triggered |
| **Completed** | Speedtest result was matched back to this execution |
| **Suppressed** | A guardrail blocked execution (reason shown in details) |
| **Expired** | No result was matched within the time window, or the adapter was unavailable |

## Correlation Integration

When a speedtest is triggered by Smart Capture, a `smart_capture_triggered` event appears in the [Event Log](Features-Event-Log). The triggering signal event and the resulting speedtest are linked, so you can trace the full chain: signal degradation, trigger, speedtest result.

Smart Capture entries also appear in the [Correlation Analysis](Features-Correlation-Analysis) timeline alongside signal snapshots and speedtest results.

## Setup

1. **Configure Speedtest Tracker** -- Smart Capture needs a working [Speedtest Tracker integration](Speedtest-Tracker-Setup) to fire speedtests
2. **Enable Smart Capture** -- Go to Settings > Smart Capture and toggle "Enable Smart Capture"
3. **Choose triggers** -- Enable the signal events you want to react to
4. **Adjust guardrails** -- The defaults work well for most setups. Lower the cooldowns if you want more aggressive capture, raise them if your line is noisy.

## Environment Variables

All Smart Capture settings can be configured via environment variables. These override values from `config.json`.

| Variable | Default | Description |
|---|---|---|
| `SC_ENABLED` | `false` | Enable Smart Capture |
| `SC_TRIGGER_MODULATION` | `true` | Trigger on QAM modulation downgrades |
| `SC_TRIGGER_SNR` | `false` | Trigger on SNR degradation |
| `SC_TRIGGER_ERROR_SPIKE` | `false` | Trigger on uncorrectable error spikes |
| `SC_TRIGGER_HEALTH` | `false` | Trigger on health state changes |
| `SC_GLOBAL_COOLDOWN` | `300` | Minimum seconds between any two captures |
| `SC_TRIGGER_COOLDOWN` | `900` | Minimum seconds between same-trigger captures |
| `SC_MAX_ACTIONS_PER_HOUR` | `4` | Maximum speedtest triggers per hour |
| `SC_FLAPPING_WINDOW` | `3600` | Time window in seconds for flapping detection |
| `SC_FLAPPING_THRESHOLD` | `3` | Trigger matches within flapping window before blocking |

## Related

- [Speedtest Integration](Features-Speedtest)
- [Speedtest Tracker Setup](Speedtest-Tracker-Setup)
- [Event Log](Features-Event-Log)
- [Correlation Analysis](Features-Correlation-Analysis)
