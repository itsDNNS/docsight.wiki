# Channels: Status, Timeline & Compare

The Channels view has three modes, selected with the tabs at the top:

- **Status** -- a channel status matrix: every current channel over time at a glance (`main` only)
- **Timeline** -- the history of a single channel
- **Compare** -- several channels overlaid in one chart

> **Main branch (`latest`):** the Status mode is new on `main`, and Channels opens in it by default. In the `v2026-09-16.1` release, Channels opens in Timeline mode and has only Timeline and Compare.

---

## Status mode

> **Main branch (`latest`)**

The status matrix gives every current downstream and upstream channel one row of **48 time cells** across the selected range. Each cell carries the **worst rating** any snapshot in that interval had (good, tolerated, marginal, critical, or no data), so a short dip stays visible even in a 90-day view. The cell length is shown above the matrix, for example *One cell = 30 min*.

- **Deviating channels** -- channels that are not good now, or that deviated at any point in the range -- get their own row, ordered by current severity and then by the number of deviating cells.
- **All other channels** share one aggregated row, labeled *All N channels* or *N more channels*, with the note *Within target throughout* or *Worst state per interval*.
- A channel that is still deviating shows a **since** bracket from the start of its current deviation run, for example *since 18:40*.
- The right-hand column shows each channel's **current value** and, for power and SNR/MER deviations, the distance to its target, or *within target now*.
- Selecting a row opens that channel in **Timeline** mode with the same range.

The current channel set comes from the newest snapshot in the range; channels that only appear in older snapshots are not listed. If the range contains no snapshots, the view says *No channel snapshots in this time range yet.*

The same status track appears elsewhere:

- On **Home**, selecting a channel segment in the line status shows that channel's last 24 hours. See [Dashboard](Features-Dashboard#line-status).
- In [Correlation Analysis](Features-Correlation-Analysis), *Channel status in this period* shows the matrix for the selected range.
- In the [Incident Journal](Features-Incident-Journal) case timeline, *Channel status during this case* shows the matrix for the case period. For closed cases, the right-hand column shows the state *At the end of the period*.

---

## Timeline mode

![Channel timeline in the former sidebar layout](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/channel-timeline.png)

*Screenshot of the former sidebar layout, captured with synthetic demo data; the range tabs have changed since then.*

Track individual channel metrics over time. Select any downstream or upstream channel to see its historical performance.

### Downstream channels

For DS channels, you get:
- **Power & SNR chart** (dual-axis line chart)
- **Error history** (correctable + uncorrectable errors)
- **Modulation chart** showing modulation changes over time

### Upstream channels

For US channels, you get:
- **Power chart** with reference zones
- **Modulation chart** showing modulation changes over time

> Upstream channels usually do not report error counters, so no error chart is shown.

When [Weather](Features-Weather) data is available, a temperature overlay can be toggled on the timeline and compare charts. On `main`, it starts hidden.

> **Main branch (`latest`):**
> - Opening Timeline mode without a channel in the link selects the channel the [line status](Features-Dashboard#line-status) on Home points at, the worst one right now, instead of showing an empty prompt.
> - The power chart places its points on a time axis, so a pause in polling shows as a gap. Click a point to open the [snapshot](Features-Signal-Trends#snapshot-of-a-point) taken closest to that time.
> - On FRITZ!Box modems, corrected upstream OFDMA power shows a **+6 dB** hint; see [FRITZ!Box](Modem-FRITZ!Box#docsis-31-upstream-power-6-db-offset).
> - On phones, press and hold a chart to read its values.

---

## Compare mode

Compare channels side by side with color-coded overlay charts. Useful for spotting patterns across channels (e.g. all channels dropping power at the same time) or identifying a single problematic channel.

### How to use

1. **Select direction** -- Choose Downstream or Upstream using the toggle. Only channels of the selected direction are available.
2. **Add channels** -- Either:
   - Use the dropdown to select individual channels (up to 6), then click **Add**
   - Click **All Downstream** / **All Upstream** to load every channel at once
3. **Selected channels** appear as colored chips below the controls. When using the all-channel preset, a single summary chip is shown (e.g. "All Downstream (32)"). Click the X to clear.
4. **Clear** -- Reset the selection and charts.
5. **Choose a time range** (see [Time ranges](#time-ranges)).

### All-channel presets

The **All Downstream** and **All Upstream** buttons load every channel of the selected direction in one click. When many channels are shown, per-point markers are hidden to keep the charts readable, and colors use golden-angle spacing to maximize visual separation between channels.

### Charts

**Downstream channels** show:
- **Power** -- One line per channel with DOCSIS reference zones
- **SNR** -- One line per channel with reference zones
- **Errors** -- Solid lines for uncorrectable errors, dashed for correctable (per channel)
- **Modulation** -- Stepped lines showing QAM level changes

**Upstream channels** show:
- **Power** -- One line per channel with reference zones
- **Modulation** -- Stepped lines showing QAM level changes

### Direction memory

When switching between Downstream and Upstream, your channel selections are preserved per direction, so you do not have to re-select channels every time you toggle direction.

### Limits

- Manual selection: up to **6 channels** via the dropdown
- All-channel presets: up to **64 channels** (API limit)

---

## Time ranges

All three modes offer **1h**, **6h**, **1d** (default), **2d**, **3d**, **7d**, **30d**, and **90d**.

## Channel identity

Some modems report the same channel number for more than one channel, or no usable number at all. DOCSight therefore addresses channels with an opaque **selector** derived from the channel number and frequency. Links and the API accept the selector; the plain channel number remains supported where it identifies one channel uniquely.

## URL persistence

All modes store their state in the URL hash, so you can bookmark or share a specific view. The URL updates automatically as you interact with the controls.

```
#channels?mode=status&range=1d
#channels?mode=timeline&dir=ds&channel=42&range=7d
#channels?mode=timeline&dir=ds&selector=<selector>&range=1d
#channels?mode=compare&dir=us&range=30d&channels=1,2,3
#channels?mode=compare&dir=ds&range=7d&selectors=<selector>,<selector>
#channels?mode=compare&dir=ds&range=7d&preset=all
```

| Parameter | Values | Default |
|-----------|--------|---------|
| `mode` | `status` (`main` only), `timeline`, `compare` | `status` on `main`, `timeline` in `v2026-09-16.1` |
| `dir` | `ds`, `us` | - |
| `channel` / `selector` | Channel number / exact channel selector | - |
| `channels` / `selectors` | Comma-separated channel numbers / selectors | - |
| `preset` | `all` | - |
| `range` | `1h`, `6h`, `1d`, `2d`, `3d`, `7d`, `30d`, `90d` | `1d` |

Older links with `days=N` are still accepted. Opening `#channels` without parameters resets all selections to defaults.

---

## Empty states

The views show context-specific messages instead of blank areas, for example:

| Situation | Message |
|-----------|---------|
| **Status, no snapshots in range** | "No channel snapshots in this time range yet." |
| **Timeline, no channel selected** | "Select a channel above to view its signal history." |
| **Timeline, no data for range** | "No data in this period" with an action to show the longest range |
| **Compare, no channels added** | "Add channels above to see their signal side by side." with **Choose channels** |
| **Compare, no data for selection** | "No data for the selected channels in this time range." |

## API endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/channels` | List all current DS and US channels |
| `GET /api/channel-history?selector=X&direction=ds\|us&range=1d` | Per-channel time series. Legacy `channel_id=N` and `days=N` remain supported. |
| `GET /api/channel-compare?selectors=X,Y&direction=ds\|us&range=7d` | Multi-channel time series for overlay comparison (max 64). Legacy `channels=1,2,3` and `days=N` remain supported. |
| `GET /api/channel-status?range=1d` | Status matrix (`main` only). Alternatively `start=` and optional `end=` as local `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS` in the configured time zone; at most 366 days. |

*Timeline added in v2026-02-13.2. Compare added in v2026-02-19.1. All-channel presets added in v2026-03-12. URL persistence, empty states, and direction memory added in v2026-03-13. The status matrix is available on `main` after v2026-09-16.1.*
