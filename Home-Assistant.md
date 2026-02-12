# Home Assistant Integration

DOCSight can publish all channel data to Home Assistant via MQTT Auto-Discovery. This is entirely optional and not required to use DOCSight.

## Setup

1. Make sure you have an MQTT broker running (e.g., Mosquitto)
2. In DOCSight Settings, expand the **MQTT Broker** section
3. Enter your broker host, port, and credentials
4. Save. DOCSight immediately starts publishing.
5. In Home Assistant, the sensors appear automatically under the `docsight` device.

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
