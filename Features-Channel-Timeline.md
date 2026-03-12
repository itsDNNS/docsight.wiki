# Channel Timeline & Compare

The Channels view has two modes: **Timeline** (single channel history) and **Compare** (multi-channel overlay). Switch between them using the tabs at the top.

![Channel Timeline](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/channel-timeline.png)

---

## Timeline Mode

Track individual channel metrics over time. Select any downstream or upstream channel to see its historical performance.

### Downstream Channels

For DS channels, you get:
- **Power & SNR chart** (dual-axis line chart)
- **Error History** (correctable + uncorrectable errors as bar chart)
- **Modulation badge** showing current modulation (e.g. 256QAM)

### Upstream Channels

For US channels, you get:
- **Power chart** with VFKD reference zones
- **Modulation timeline** showing modulation changes over time

> US channels don't report error counters on the Fritz!Box, so no error chart is shown.

### Modulation Timeline

When a channel's modulation changes, the timeline shows each change as a color-coded segment:

| Color | Meaning |
|-------|---------|
| 🟢 Green | Upgrade (e.g. 16QAM -> 64QAM) |
| 🔴 Red | Downgrade (e.g. 64QAM -> 16QAM) |
| 🔵 Cyan | Stable / initial value |

This makes it easy to spot when your ISP's CMTS is struggling with your return path.

---

## Compare Mode

Compare channels side by side with color-coded overlay charts. Useful for spotting patterns across channels (e.g. all channels dropping power at the same time) or identifying a single problematic channel.

### How to Use

1. **Select direction** -- Choose Downstream or Upstream using the toggle. Only channels of the selected direction are available.
2. **Add channels** -- Either:
   - Use the dropdown to select individual channels (up to 6), then click **Add**
   - Click **All Downstream** / **All Upstream** to load every channel at once
3. **Selected channels** appear as colored chips below the controls. When using the all-channel preset, a single summary chip is shown (e.g. "All Downstream (32)"). Click the X to clear.
4. **Clear** -- Reset the selection and charts.
5. **Choose time range** -- 1d, 3d, 7d (default), or 30d.

### All-Channel Presets

The **All Downstream** and **All Upstream** buttons load every channel of the selected direction in one click. This is useful for getting a full picture of your modem's signal health across all bonded channels.

When many channels are shown, per-point markers are automatically hidden to keep the charts readable. Colors are generated using golden-angle spacing to maximize visual separation between channels.

### Charts

**Downstream channels** show:
- **Power** -- One line per channel with DOCSIS reference zones
- **SNR** -- One line per channel (dashed) with reference zones
- **Errors** -- Solid lines for uncorrectable errors, dashed for correctable (per channel)
- **Modulation** -- Stepped lines showing QAM level changes

**Upstream channels** show:
- **Power** -- One line per channel with reference zones
- **Modulation** -- Stepped lines showing QAM level changes

### Limits

- Manual selection: up to **6 channels** via the dropdown
- All-channel presets: up to **64 channels** (API limit)
- Direction (DS/US) must be selected first; changing direction clears the selection
- Error charts use lines (not bars) in Compare mode for readability

---

## Time Ranges

Both modes share the same time range options:
- **1 Day** -- detailed intraday view
- **3 Days** -- short-term trends
- **7 Days** -- weekly overview (default)
- **30 Days** -- monthly perspective

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/channels` | List all current DS and US channels |
| `GET /api/channel-history?channel_id=X&direction=ds\|us&days=7` | Per-channel time series data |
| `GET /api/channel-compare?channels=1,2,3&direction=ds\|us&days=7` | Multi-channel time series for overlay comparison (max 64) |

*Timeline added in v2026-02-13.2. Compare added in v2026-02-19.1. All-channel presets added in v2026-03-12.*
