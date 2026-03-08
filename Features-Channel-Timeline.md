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

Compare up to **6 channels** side by side with color-coded overlay charts. Useful for spotting patterns across channels (e.g. all channels dropping power at the same time) or identifying a single problematic channel.

### How to Use

1. **Select direction** -- Choose Downstream or Upstream using the toggle. Only channels of the selected direction are available.
2. **Add channels** -- Use the dropdown to select a channel, then click **Add**. Each channel gets a unique color.
3. **Selected channels** appear as colored chips below the controls. Click the X on a chip to remove it.
4. **Choose time range** -- 1d, 3d, 7d (default), or 30d.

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

- Maximum **6 channels** can be compared at once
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
| `GET /api/channel-compare?channels=1,2,3&direction=ds\|us&days=7` | Multi-channel time series for overlay comparison (max 6) |

*Timeline added in v2026-02-13.2. Compare added in v2026-02-19.1*
