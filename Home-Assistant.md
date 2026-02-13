# Home Assistant Integration

DOCSight can publish all channel data to Home Assistant via MQTT Auto-Discovery. This is entirely optional and not required to use DOCSight.

## Setup

1. Make sure you have an MQTT broker running (e.g., Mosquitto)
2. In DOCSight Settings, expand the **MQTT Broker** section
3. Enter your broker host, port, and credentials
4. **Topic Prefix**: This controls where DOCSight publishes measurement data (e.g. `docsight/health`, `docsight/channel/ds_ch1`). The default is `docsight`. You can change it to anything you like, but it has nothing to do with the HA discovery prefix (see below).
5. Save. DOCSight immediately starts publishing.
6. In Home Assistant, the sensors appear automatically under the `docsight` device.

## How it works

DOCSight publishes two types of MQTT messages:

| Type | Topic Pattern | Purpose |
|---|---|---|
| **Discovery configs** | `homeassistant/sensor/docsight/…/config` | Tells HA which sensors exist and where to find their data |
| **Sensor data** | `{topic_prefix}/health`, `{topic_prefix}/channel/…` | The actual measurement values |

The discovery prefix is currently hardcoded to `homeassistant`, which is the Home Assistant default. If you changed your HA discovery prefix, DOCSight won't work out of the box yet (configurable discovery prefix is planned).

## Important

- The **Topic Prefix** in DOCSight Settings is **not** the HA discovery prefix. It only controls where your data gets published.
- Your Home Assistant MQTT integration must use the default discovery prefix `homeassistant` for auto-discovery to work.
- If you see data in your MQTT broker (e.g. via MQTT Explorer) but HA doesn't detect the sensors, the discovery prefix mismatch is the most likely cause.

## Sensors

### Per-Channel Sensors (~37 DS + 4 US)

Each DOCSIS channel gets its own sensor:

- `sensor.docsight_ds_ch{id}` — State: Power (dBmV)
  - Attributes: frequency, modulation, snr, errors, docsis_version, health
- `sensor.docsight_us_ch{id}` — State: Power (dBmV)
  - Attributes: frequency, modulation, multiplex, docsis_version, health

### Summary Sensors (14)

| Sensor | Unit | Description |
|---|---|---|
| `docsight_health` | | Overall health (good/marginal/poor) |
| `docsight_health_details` | | Detail text |
| `docsight_ds_total` | | Number of downstream channels |
| `docsight_ds_power_min` | dBmV | Minimum downstream power |
| `docsight_ds_power_max` | dBmV | Maximum downstream power |
| `docsight_ds_power_avg` | dBmV | Average downstream power |
| `docsight_ds_snr_min` | dB | Minimum downstream SNR |
| `docsight_ds_snr_avg` | dB | Average downstream SNR |
| `docsight_ds_correctable_errors` | | Total correctable errors |
| `docsight_ds_uncorrectable_errors` | | Total uncorrectable errors |
| `docsight_us_total` | | Number of upstream channels |
| `docsight_us_power_min` | dBmV | Minimum upstream power |
| `docsight_us_power_max` | dBmV | Maximum upstream power |
| `docsight_us_power_avg` | dBmV | Average upstream power |

## Troubleshooting

### Sensors don't appear in HA
1. Check that your MQTT broker is reachable (use the "Test Connection" button in DOCSight Settings)
2. Verify data is being published (use MQTT Explorer or `mosquitto_sub -t '#' -v`)
3. Make sure your HA MQTT integration uses the default discovery prefix `homeassistant`
4. The DOCSight Topic Prefix should be something simple like `docsight` (the default)
5. Restart DOCSight after changing MQTT settings

### Sensors appear but show "unavailable"
- DOCSight may not be polling yet. Wait for the next poll cycle or trigger a manual poll from the dashboard.
- Check DOCSight logs for MQTT connection errors.

## Example Automations

### Alert on health degradation
```yaml
automation:
  - alias: "DOCSight Health Alert"
    trigger:
      - platform: state
        entity_id: sensor.docsight_health
        to: "poor"
    action:
      - service: notify.mobile_app
        data:
          title: "Internet Health: Poor"
          message: "{{ states('sensor.docsight_health_details') }}"
```

### Track upstream power over time
Add `sensor.docsight_us_power_avg` to a History Graph card in your HA dashboard.
