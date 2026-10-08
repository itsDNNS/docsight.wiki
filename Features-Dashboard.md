# Dashboard (Home)

Home is your primary view into your cable connection's health. It answers three questions in order: is the line within target, which channel deviates and by how much, and what changed recently. The layout adapts from phone screens to wide monitors.

> **Release status:** this page describes Home and navigation on `main` (`latest` image). The newest tagged release, `v2026-09-16.1` (`stable` image), still uses the earlier sidebar layout described in [Tagged release layout](#tagged-release-layout-v2026-09-161).

## Navigation

> **Main branch (`latest`)**

A task-based top bar replaces the former sidebar. On screens narrower than 1024 px the same entries move into a bottom bar, and groups open as sheets.

| Entry | Contains |
|---|---|
| **Overview** | Home |
| **Signal** | [Signal Trends](Features-Signal-Trends), [Channels](Features-Channel-Timeline), [Modulation Performance](Features-Modulation-Performance), [Segment Utilization](Features-Segment-Utilization) (FRITZ!Box only), [Correlation](Features-Correlation-Analysis) |
| **Connection** | [Speedtest](Features-Speedtest), [Connection Monitor](Features-Connection-Monitor), [Gaming Quality](Features-Gaming-Quality), [BQM](Features-BQM), [Smokeping](Features-Smokeping). Unconfigured integrations show a setup entry instead. |
| **Events** | [Event Log](Features-Event-Log), with a badge for unacknowledged warning and critical events of the last 24 hours |
| **Cases** | [Incident Journal](Features-Incident-Journal), [Evidence Journey](Features-Evidence-Journey), [Before/After Comparison](Features-Before-After-Comparison), [BNetzA](Features-BNetzA), community module views, the incident report, and [AI Export](Features-LLM-Export) |
| **More** (menu icon) | [Glossary](Features-Glossary), Support, bug report, the dark mode toggle, the version and update hint, and logout |

Next to the entries, the top bar has **Search** (see [Search, shortcuts, and links](#search-shortcuts-and-links)), the **Notices** bell, and a gear icon for [Settings](Configuration#settings-sections), which uses the same top bar. On Home, it also shows the poll countdown and the refresh button.

Entries appear only when the matching module or integration is available. Correlation appears once Speedtest Tracker, BQM, or the Connection Monitor is set up. Segment Utilization appears for FRITZ!Box modems with the feature enabled.

The navigation is keyboard accessible: arrow keys move within an open group, `Home`/`End` jump to the first or last entry, and `Escape` closes the group and returns focus. Switching views updates the page title, moves focus to the view heading, and announces the change to screen readers.

## Home layout

> **Main branch (`latest`)**

From top to bottom, Home shows:

1. **Notice line:** one slim line for the most important unread notice, with **Open notices**. An urgent warning sits above everything; other notices, such as the Desktop Preview hint, follow the key figures when the line status is shown.
2. **Context row:** demo badge, ISP name, modem model, hardware and software version, uptime, reboot reason, DOCSIS status, channel count, a **DOCSIS basics** glossary hint, booked speed, WAN addresses when the modem reports them, the [Gaming Quality](Features-Gaming-Quality) grade, the poll countdown, and the refresh button.
3. **Line status** (see below).
4. **Key figures.**
5. **Setup checklist** until the optional sources are set up (see below).
6. **24 h signal trend** for downstream power, upstream power, and SNR.
7. **Findings & recommendation** next to **Recent events**.
8. **Source row** for other measurement sources.
9. Cards contributed by modules.

### Notices and setup checklist

The **Notices** bell in the top bar opens the notice center. It lists every notice bundled with your DOCSight version, unread ones first, and its badge counts the unread ones. **Mark as read** (the check mark) or **Mark all read** clears them; read notices stay listed. Notices are local: DOCSight does not fetch them from a server, and read state is stored in your configuration.

After setup, Home shows **Get more out of DOCSight** with up to four items: speed tests, the [Connection Monitor](Features-Connection-Monitor), [notifications](Notifications), and an automatic [backup](Backup-and-Restore#scheduled-automatic-backups). Each item reflects the saved settings and links to its settings section with **Set up**; items for modules that are turned off are left out. The checklist disappears once every item is done or when you hide it with the close button, and it never shows in Demo Mode.

### Line status

The line status puts every current channel on one strip per direction:

- **Headline:** the overall health word (Good, Tolerated, Marginal, Critical) with a four-step scale, and **X / Y channels within target**.
- **Strips:** one segment per downstream or upstream channel, colored by its own rating. OFDM and OFDMA channels come first, then SC-QAM channels in channel order. The legend below each strip counts channels per state and per channel family (SC-QAM, OFDM, OFDMA).
- **No OFDMA placeholder:** when the upstream has no DOCSIS 3.1/4.0 OFDMA channel, a dashed, empty placeholder segment and the note *may depend on your plan or equipment* show that the line runs on SC-QAM only.
- **Callout:** for each direction, the worst deviating channel is explained at its segment: direction, channel number, family, and modulation (segment labels name the modulation as well). A rating caused by the modulation itself says *Modulation below target* with the lowest modulation rated good, for example *Target ≥ 1024QAM*. For power and SNR/MER deviations, a ruler shows the good and tolerated target bands, the measured value, the distance to the target (for example *2.3 dB below target*), and the target range. The bands come from the same threshold profile the analyzer used to rate the channel. Further deviating channels are listed as **+N more**.
- **Actions:** **View DS/US channel N** opens the worst channel in the [Channels](Features-Channel-Timeline) timeline; **All channels** opens the Channels status matrix. The Channels timeline also opens with this channel when you switch to it without picking one. With no deviation, the line says *No deviation · all channels within target* and offers Signal Trends instead.

Select any segment to open that channel's **last 24 hours** as a status track directly below the strip. The arrow buttons in the detail step to the neighboring channel; `Escape` or the close button dismisses it. On the strip itself, the arrow keys, `Home`, and `End` move between segments. A status row in the detail opens the channel's charts.

### Key figures

| Figure | Shows | Opens |
|---|---|---|
| **Downstream** | Average downstream power, plus SC-QAM SNR and OFDM MER averages when present | Channels status matrix |
| **Upstream** | Average upstream power with minimum and maximum | Channels status matrix |
| **Errors** | Uncorrectable error share for channels with comparable counters, or the uncorrectable count, plus correctable and uncorrectable totals. Modems that report no counters show *Not reported by this modem*. | Signal Trends |
| **Last speedtest** | Download/upload, ping, and the share of your booked download speed | Speedtest view, or the setup dialog when Speedtest Tracker is not configured |

### Error counter coverage

Modems do not always report both correctable (FEC) and uncorrectable (CRC) counters for every downstream channel. DOCSight therefore keeps two views separate:

- **Raw totals** include every channel that reports the respective counter.
- **Uncorrectable error share** is calculated only from channels that report both counter types, so its numerator and denominator describe the same channel set.

A missing counter is treated as unknown, not as zero. If no channel reports both counter types, the share is unavailable while any reported raw totals remain visible.

### Findings, recent events, and sources

- **Findings & recommendation** leads with the most important active issue and a recommended action. **Finding details** expands every active issue with an explanation and next step. Tolerated deviations and healthy lines get a short reassurance instead.
- **Recent events** lists the three newest non-operational events. **All events** opens the [Event Log](Features-Event-Log).
- **Source row** links to other measurement sources that are set up: the latest Speedtest result, a [Connection Monitor](Features-Connection-Monitor) summary such as *2/3 OK · 9.3 ms* (or *Off · Turn on in Settings* / *Starting · Collecting first measurements…*), and the latest BNetzA campaign with its share of the booked download speed and verdict.

### Speed colors

Speed figures compare the latest result with your booked speed (from modem connection info or the manual setting in Settings):

- Green: ≥ 80% of booked speed
- Yellow: 50–80% of booked speed
- Red: < 50% of booked speed

## Search, shortcuts, and links

> **Main branch (`latest`)**

**Search** in the top bar, or `Ctrl`+`K` (`⌘`+`K` on a Mac), opens one search for views and actions from the navigation, current channels, [Settings](Configuration#settings-sections) sections, and [Glossary](Features-Glossary) terms. Arrow keys move through the results and `Enter` opens one. It works on Home and in Settings.

Keyboard shortcuts work whenever no text field has the focus:

| Keys | Opens |
|---|---|
| `Ctrl`+`K` / `⌘`+`K` | Search |
| `g` then `o` | Home (Overview) |
| `g` then `s` | The first entry under **Signal** |
| `g` then `c` | The first entry under **Connection** |
| `g` then `e` | Event Log |
| `g` then `v` | The first entry under **Cases** |
| `?` | The list of shortcuts |

Views keep their range and filters in the address, so a reload, a bookmark, or a shared link reopens the same view. Examples:

| Link | Opens |
|---|---|
| `#trends?range=7d` | [Signal Trends](Features-Signal-Trends#time-ranges) for 7 days; `&end=…` for a past window |
| `#correlation?range=1d` | [Correlation Analysis](Features-Correlation-Analysis) with the same range and window end |
| `#connection-monitor?range=1d` | [Connection Monitor](Features-Connection-Monitor) with that range tab |
| `#events?severity=warning&device=1&operational=shown` | [Event Log](Features-Event-Log) with these filters |
| `#comparison?preset=last_this_week` | [Before/After Comparison](Features-Before-After-Comparison) with that comparison |
| `#speedtest?range=30` | [Speedtest](Features-Speedtest) history for 30 days |
| `#modulation?dir=ds&days=30` | [Modulation Performance](Features-Modulation-Performance) for downstream, 30 days |
| `#segment-utilization?range=7d` | [Segment Utilization](Features-Segment-Utilization) for 7 days |
| `#smokeping?range=7d` | [Smokeping](Features-Smokeping) graphs for that range |
| `#glossary?term=snr_mer` | A [Glossary](Features-Glossary) article |

## Generic Router mode

When DOCSight runs with the **Generic Router** driver (fiber, DSL, satellite, or mobile), Home adapts automatically:

- The DOCSIS sections are replaced with a "Generic Router Mode" placeholder explaining that DOCSIS channel data is not available.
- Non-DOCSIS cards still render below it: **Speedtest** (if configured), **BNetzA** (if enabled), and module-contributed cards.
- The context row and refresh button remain.

This lets users on non-cable connections use DOCSight's speed tests, Connection Monitor, incident journal, BNetzA integration, and other features without a DOCSIS modem.

## Empty states

> **Main branch (`latest`)**

Views without content share one empty state: an icon, a title, one sentence on why the view is empty, one primary action, and an optional **What does this view show?** glossary link. The three common cases are:

| Case | Title | Action |
|---|---|---|
| Nothing measured yet | *No measurements yet* | **Check modem connection** |
| The selected period is empty | *No data in this period* | **Show {range}**, switching to the longest available range |
| Loading failed | *Could not load the data* | **Try again** |

Module views (Speedtest, BQM, Smokeping, Connection Monitor, Modulation, Segment Utilization, Before/After, Evidence Journey, Incident Journal) and Gaming Quality use the same pattern with view-specific wording and actions.

## Dates, times, and numbers

> **Main branch (`latest`)**

Timestamps, chart axes, settings, setup, and event values are formatted in the selected DOCSight UI language. Times are shown and charted in the time zone configured in DOCSight, not the browser's time zone, so a browser in another zone still sees the line's local timeline. See [Configuration](Configuration#timezone).

## Tagged release layout (v2026-09-16.1)

![Former sidebar layout of the dashboard](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/dashboard-dark.png)

*Screenshot of the former sidebar layout used up to the `v2026-09-16.1` release, captured with synthetic demo data. It does not show the `main` navigation or Home described above.*

The `v2026-09-16.1` release (`stable`) still uses:

- a left sidebar with Monitoring, Evidence, Analysis, External, Documentation, and Extensions groups, and a mobile menu;
- a **hero card** with health status, insights, the context row, and the 24 h signal trend;
- **metric cards** per channel family (DS power SC-QAM/OFDM, DS SNR SC-QAM, DS MER OFDM, US power SC-QAM/OFDMA), an errors card, a speed card, and a Connection Monitor card;
- downstream and upstream **channel tables** on the dashboard, grouped by DOCSIS version.

Error counter coverage, speed colors, and Generic Router mode work the same way in both layouts.

## PWA support

DOCSight is installable as a Progressive Web App. Add it to your home screen for a standalone app experience on supported browsers.

Offline support is intentionally conservative. DOCSight can keep the Home shell available from cache and shows a clear offline banner, but it does not reuse stale live/API data as if it were current modem state. See [PWA and Offline Mode](PWA-and-Offline).
