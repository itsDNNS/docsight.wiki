# Roadmap and Release History

This page records what DOCSight has shipped, grouped by release theme, plus any changes that are on `main` but not yet in a tagged release. It does not track future work: ideas and plans are discussed in [GitHub Discussions: Ideas](https://github.com/itsDNNS/docsight/discussions/categories/ideas) and in [issues](https://github.com/itsDNNS/docsight/issues). Detailed notes for every version are in [GitHub Releases](https://github.com/itsDNNS/docsight/releases).

## Unreleased on main

Changes merged into `main` after `v2026-11-29.1` are listed here until the next release. They are available in images built from `main` (`latest`); see [Image tags](Installation#image-tags-stable-or-latest).

- The Windows desktop app lets you type the backup folder or pick any folder on a local drive; the folder browser lists subfolders by name again ([#1255](https://github.com/itsDNNS/docsight/pull/1255)) -- see [Backup & Restore](Backup-and-Restore)
- The password-free desktop app only answers requests addressed to this computer, and other websites can no longer change DOCSight through your browser ([#1256](https://github.com/itsDNNS/docsight/pull/1256)) -- see [Windows Desktop Preview](Windows-Desktop-Preview)
- Each Connection Monitor target has its own TCP port in Settings; the global TCP port setting, which had no effect, is gone ([#1259](https://github.com/itsDNNS/docsight/pull/1259)) -- see [Connection Monitor](Features-Connection-Monitor#targets)
- BNetzA measurements without a verdict in the protocol, such as CSV imports, show *Not assessed* instead of *No deviation*, and the PDF link only appears when a protocol PDF is stored ([#1260](https://github.com/itsDNNS/docsight/pull/1260)) -- see [BNetzA](Features-BNetzA)
- Settings can restore a backup on a running installation, after a confirmation; before, only the first-run setup offered restore ([#1263](https://github.com/itsDNNS/docsight/pull/1263)) -- see [Backup & Restore](Backup-and-Restore#on-an-existing-instance)
- Gaming Quality names the values missing from the latest Speedtest result instead of asking to set up Speedtest Tracker ([#1261](https://github.com/itsDNNS/docsight/pull/1261)) -- see [Gaming Quality](Features-Gaming-Quality)
- The complaint dialog lists only what the letter and PDF actually contain ([#1262](https://github.com/itsDNNS/docsight/pull/1262)) -- see [Filing a Complaint](Filing-a-Complaint)
- Settings > About offers the redacted diagnostics report as a download, and the report now also hides the modem user name, the weather location, the push contact and your home directory in error messages ([#1265](https://github.com/itsDNNS/docsight/pull/1265), [#1266](https://github.com/itsDNNS/docsight/pull/1266)) -- see [Doctor Diagnostics](Doctor-Diagnostics)
- The expanded speedtest row shows the latency under load, ping range and server first and the line at test time as one line of context; everything else is folded away ([#1273](https://github.com/itsDNNS/docsight/pull/1273)) -- see [Speedtest](Features-Speedtest)
- **Breaking for scripts:** without an admin password, changes over plain HTTP need the header `X-DOCSight-Request: 1` or an API token, so other websites can no longer change DOCSight through your browser; DOCSight's own pages send it ([#1272](https://github.com/itsDNNS/docsight/pull/1272)) -- see [API Reference](API-Reference#without-an-admin-password)
- The complaint PDF also holds the period's speedtests, the chosen BNetzA measurement, a Connection Monitor summary per target and the journal entries; the case PDF gets the Connection Monitor summary ([#1271](https://github.com/itsDNNS/docsight/pull/1271)) -- see [Filing a Complaint](Filing-a-Complaint)
- Settings > About can run the diagnostics check and list what needs attention; with automatic backups off, the doctor no longer warns about the default backup folder ([#1270](https://github.com/itsDNNS/docsight/pull/1270)) -- see [Doctor Diagnostics](Doctor-Diagnostics#in-the-web-interface)
- Installed community modules can be updated from Settings > Extensions when the registry lists a newer version; the module keeps its folder, settings and on/off state ([#1269](https://github.com/itsDNNS/docsight/pull/1269)) -- see [Modules](Modules#updating-community-modules)
- Settings can delete the modem history before a chosen day, for example readings from before a router restart; speedtests, BNetzA measurements, the journal and incident periods are kept ([#1268](https://github.com/itsDNNS/docsight/pull/1268)) -- see [Configuration](Configuration#deleting-older-history)
- The Docker image is tested with the Python version it ships (3.15) and must start before it is published; native installs need Python 3.13 or newer ([#1267](https://github.com/itsDNNS/docsight/pull/1267)) -- see [Running without Docker](Running-without-Docker)
- On phones the offline notice is one short line, and the top bar and toasts no longer cover it ([#1257](https://github.com/itsDNNS/docsight/pull/1257))
- Modules and themes install only from their registry entry and need a browser session; `REVERSE_PROXY=false/0` now turns proxy mode off, and over plain HTTP the proxy must pass the original `Host` header ([#1289](https://github.com/itsDNNS/docsight/pull/1289)) -- see [Reverse Proxy](Reverse-Proxy) and [API Reference](API-Reference#modules-and-themes)
- BQM and Smokeping graphs and web push requests no longer follow redirects or reach local hosts, uploads and backup archives are bounded, the backup folder must lie in `/backup`, `/data` or the data directory outside the desktop app, and the diagnostics report hides IPv6 addresses and coordinates ([#1290](https://github.com/itsDNNS/docsight/pull/1290)) -- see [Backup & Restore](Backup-and-Restore#security)
- Logging out or an expired session drops the dashboard cached for offline use, and customer numbers with spaces are redacted again in the export preview ([#1291](https://github.com/itsDNNS/docsight/pull/1291)) -- see [PWA and Offline](PWA-and-Offline#offline-behavior)
- Settings, passwords, polling and notifications are safe against simultaneous requests; channel swaps at an unchanged count show which channels left and joined ([#1292](https://github.com/itsDNNS/docsight/pull/1292))
- The before/after comparison counts uncorrectable errors as growth within each period, the snapshot API leaves out the raw modem payload, and several drivers and parsers reject malformed values instead of storing them ([#1293](https://github.com/itsDNNS/docsight/pull/1293)) -- see [Before/After Comparison](Features-Before-After-Comparison)
- Segment saturation events are stored once with their full start and end, and are deleted with the samples after 365 days ([#1294](https://github.com/itsDNNS/docsight/pull/1294)) -- see [Segment Utilization](Features-Segment-Utilization#data-retention)
- Under the hood, the test suite is about 1,450 cases smaller without losing coverage, and logout is listed as an intentionally public route ([#1257](https://github.com/itsDNNS/docsight/pull/1257), [#1258](https://github.com/itsDNNS/docsight/pull/1258))

## v2026-11-29.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-29.1)

- Trusted Types are enforced; community modules that run JavaScript or serve routes without declaring `"trustedTypes": true` keep report-only mode, and Doctor names them ([#1252](https://github.com/itsDNNS/docsight/pull/1252))
- Community module updates show up right away instead of the copies cached for offline use ([#1253](https://github.com/itsDNNS/docsight/pull/1253))

## v2026-11-22.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-22.1)

- Missing readings stay missing: unreported power, SNR or error counters show a dash instead of 0, MQTT sends "unknown" and the API returns `null`
- On/off values in `config.json` and environment variables are read by their meaning (`on`, `true`, `yes`, `1`)
- Community modules need a sign-in for their routes unless they declare `require_auth`, and connection tests ask for the password again after an address change ([#1148](https://github.com/itsDNNS/docsight/pull/1148))
- BNetzA protocols imported from now on can get different verdicts than before; a CSV measurement imported earlier keeps a false 0 for a direction that was not measured until it is imported again
- The one-click demo opens within a few seconds ([#1235](https://github.com/itsDNNS/docsight/pull/1235))

## v2026-11-18.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-18.1)

- API tokens are limited to what integrations need: reading data, triggering a poll or speedtest, acknowledging events and writing journal entries; backups, restores, settings and module management need a browser sign-in -- see [API Reference](API-Reference#authentication)
- A restore keeps the API tokens of the running installation, so revoked tokens cannot return with an old backup

## v2026-11-15.2

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-15.2)

- DOCSight always asks for an admin password; it can be set within 15 minutes after start, and `AUTH_DISABLED=true` keeps an installation open on purpose -- see [Configuration](Configuration)
- Restoring a backup always requires signing in, also during the first setup

## v2026-11-15.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-15.1)

- Low upstream transmit power alone is rated at most Marginal instead of Critical
- Stricter Content Security Policy, deferred scripts, a layout that no longer jumps, and gzip-compressed responses
- Better keyboard, touch and screen reader access to explanations, dialogs and forms
- Hitron CODA-4582/4680 detection and login errors, and the Vodafone Station TG login are fixed

## v2026-11-02.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-02.1)

- Security updates for PDF handling (pypdf) and image processing (Pillow)
- The setup wizard asks for the poll interval in seconds, as DOCSight always used it
- DOCSIS terms are translated correctly in all languages

## v2026-10-14.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-10-14.1)

- The Speedtest history uses the shared chart engine: points on a time axis, *No data* bands for long pauses, ping on its own axis, and press-and-hold values on phones ([#1063](https://github.com/itsDNNS/docsight/pull/1063)) -- see [Speedtest](Features-Speedtest)
- README, screenshots and the product page show the current interface ([#1062](https://github.com/itsDNNS/docsight/pull/1062), [#1068](https://github.com/itsDNNS/docsight/pull/1068))

## v2026-10-08.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-10-08.1)

An all-new look and feel: task-based navigation, a calm Home, the Graphite theme, time travel in the charts, and guided cases.

**Navigation and Home**
- Task-based top navigation with a mobile bottom bar replaces the sidebar ([#905](https://github.com/itsDNNS/docsight/pull/905)); view changes are announced with titles, headings, and focus ([#888](https://github.com/itsDNNS/docsight/pull/888))
- Calm Home with a per-channel line status, key figures, findings, recent events, and a source row; connection status comes first, a channel's last 24 hours open from its segment, and a placeholder marks a missing OFDMA upstream ([#906](https://github.com/itsDNNS/docsight/pull/906), [#911](https://github.com/itsDNNS/docsight/pull/911), [#912](https://github.com/itsDNNS/docsight/pull/912), [#915](https://github.com/itsDNNS/docsight/pull/915), [#916](https://github.com/itsDNNS/docsight/pull/916)) -- see [Dashboard](Features-Dashboard)
- Meaningful Connection Monitor states on Home ([#886](https://github.com/itsDNNS/docsight/pull/886))
- Shared empty states that explain why a view is empty, also in module views ([#928](https://github.com/itsDNNS/docsight/pull/928), [#931](https://github.com/itsDNNS/docsight/pull/931))
- Search with keyboard shortcuts in the top bar ([#1015](https://github.com/itsDNNS/docsight/pull/1015)), a notice center with one slim notice line on Home ([#1013](https://github.com/itsDNNS/docsight/pull/1013)), and a setup checklist for optional sources ([#1011](https://github.com/itsDNNS/docsight/pull/1011)) -- see [Dashboard](Features-Dashboard#search-shortcuts-and-links)
- The line status names the modulation ([#984](https://github.com/itsDNNS/docsight/pull/984)), and the Channels timeline opens with the channel it points at ([#1003](https://github.com/itsDNNS/docsight/pull/1003))
- View ranges and filters are kept in the address ([#1000](https://github.com/itsDNNS/docsight/pull/1000))
- Glossary reference page with an in-context help panel ([#1008](https://github.com/itsDNNS/docsight/pull/1008)); metric cards show the help icon in their header ([#1055](https://github.com/itsDNNS/docsight/pull/1055)) -- see [In-App Glossary](Features-Glossary)
- Power and SNR values the modem does not report show a dash instead of a false status ([#1053](https://github.com/itsDNNS/docsight/pull/1053))

**Settings**
- Settings in the app shell with a section index, task-based sections, and search ([#966](https://github.com/itsDNNS/docsight/pull/966), [#967](https://github.com/itsDNNS/docsight/pull/967), [#973](https://github.com/itsDNNS/docsight/pull/973)) -- see [Configuration](Configuration#settings-sections)
- One save bar with a change count and **Discard**; only theme, mode, font, and Extensions switches save at once ([#965](https://github.com/itsDNNS/docsight/pull/965), [#974](https://github.com/itsDNNS/docsight/pull/974))
- Settings cards link to their Wiki guides, and the modem and backup cards show status lines ([#971](https://github.com/itsDNNS/docsight/pull/971), [#972](https://github.com/itsDNNS/docsight/pull/972))

**Charts and time ranges**
- Target bands, new uncorrectable errors per interval, and full-width dense charts in Signal Trends ([#1025](https://github.com/itsDNNS/docsight/pull/1025)) and Before/After ([#1031](https://github.com/itsDNNS/docsight/pull/1031)) -- see [Signal Trends](Features-Signal-Trends)
- Chart points on a time axis with visible gaps ([#1048](https://github.com/itsDNNS/docsight/pull/1048), [#1050](https://github.com/itsDNNS/docsight/pull/1050)), readable axis labels ([#998](https://github.com/itsDNNS/docsight/pull/998), [#1002](https://github.com/itsDNNS/docsight/pull/1002), [#1047](https://github.com/itsDNNS/docsight/pull/1047)), and press-and-hold values on phones ([#1032](https://github.com/itsDNNS/docsight/pull/1032))
- Step back and forward in time in Trends, Correlation, and the Connection Monitor; stepping forward far enough returns to now ([#1049](https://github.com/itsDNNS/docsight/pull/1049), [#1051](https://github.com/itsDNNS/docsight/pull/1051), [#1052](https://github.com/itsDNNS/docsight/pull/1052), [#1061](https://github.com/itsDNNS/docsight/pull/1061))
- Open the snapshot behind a chart point ([#1046](https://github.com/itsDNNS/docsight/pull/1046))

**Channels, correlation, and evidence**
- Channel status matrix as the first Channels mode, also in case detail and correlation ([#907](https://github.com/itsDNNS/docsight/pull/907), [#914](https://github.com/itsDNNS/docsight/pull/914)) -- see [Channels](Features-Channel-Timeline)
- Correlation lanes with their own axes and a hand-off of the visible range to the Evidence Journey ([#918](https://github.com/itsDNNS/docsight/pull/918), [#919](https://github.com/itsDNNS/docsight/pull/919), [#920](https://github.com/itsDNNS/docsight/pull/920)) -- see [Correlation Analysis](Features-Correlation-Analysis)
- Case picker and quick ranges in the Evidence Journey ([#921](https://github.com/itsDNNS/docsight/pull/921)) -- see [Evidence Journey](Features-Evidence-Journey)
- Lighter correlation and case timelines ([#923](https://github.com/itsDNNS/docsight/pull/923))
- Compact event log timeline with collapsed repeats, bulk acknowledgement, and an attention badge ([#924](https://github.com/itsDNNS/docsight/pull/924)) -- see [Event Log](Features-Event-Log)
- Case cards with their evidence state and guided window, evidence, and export steps ([#1035](https://github.com/itsDNNS/docsight/pull/1035), [#1037](https://github.com/itsDNNS/docsight/pull/1037)) -- see [Incident Journal](Features-Incident-Journal#case-cards-and-steps)
- Add events to a case, save a correlation range as a case, and see journal notes in the event timeline ([#1027](https://github.com/itsDNNS/docsight/pull/1027), [#1028](https://github.com/itsDNNS/docsight/pull/1028), [#1029](https://github.com/itsDNNS/docsight/pull/1029))
- **Undo** instead of a confirmation when acknowledging events or deleting a journal entry ([#1026](https://github.com/itsDNNS/docsight/pull/1026))
- Aligned event log rows with expandable long messages ([#1039](https://github.com/itsDNNS/docsight/pull/1039), [#1042](https://github.com/itsDNNS/docsight/pull/1042))
- Before/After comparisons picked with range chips, including **Around a case** ([#1009](https://github.com/itsDNNS/docsight/pull/1009)) -- see [Before/After Comparison](Features-Before-After-Comparison)
- Evidence counts say what they count, windows use the dashboard's time format, and the window's snapshots are counted in SQL ([#1019](https://github.com/itsDNNS/docsight/pull/1019), [#1024](https://github.com/itsDNNS/docsight/pull/1024), [#1030](https://github.com/itsDNNS/docsight/pull/1030))
- Journal entry icons detected from keywords in every language, and a stable journal order ([#948](https://github.com/itsDNNS/docsight/pull/948), [#982](https://github.com/itsDNNS/docsight/pull/982))

**Themes, readability, and localization**
- Graphite theme with self-hosted interface fonts as the new default ([#902](https://github.com/itsDNNS/docsight/pull/902), [#903](https://github.com/itsDNNS/docsight/pull/903)); one shared theme preference that follows the system theme by default ([#887](https://github.com/itsDNNS/docsight/pull/887)) -- see [Themes](Themes)
- WCAG AA text contrast in built-in themes, a 12 px text minimum, readable badges and axis labels, and a low-contrast flag in the theme gallery ([#894](https://github.com/itsDNNS/docsight/pull/894), [#895](https://github.com/itsDNNS/docsight/pull/895), [#896](https://github.com/itsDNNS/docsight/pull/896), [#897](https://github.com/itsDNNS/docsight/pull/897))
- Dates, times, and event values in the UI language, and chart data in the configured time zone ([#885](https://github.com/itsDNNS/docsight/pull/885), [#898](https://github.com/itsDNNS/docsight/pull/898), [#901](https://github.com/itsDNNS/docsight/pull/901), [#926](https://github.com/itsDNNS/docsight/pull/926))
- Mobile and accessibility fixes for Speedtest, BNetzA, Incident Journal, Before/After, and Evidence Journey views ([#884](https://github.com/itsDNNS/docsight/pull/884), [#889](https://github.com/itsDNNS/docsight/pull/889), [#890](https://github.com/itsDNNS/docsight/pull/890), [#891](https://github.com/itsDNNS/docsight/pull/891), [#892](https://github.com/itsDNNS/docsight/pull/892), [#899](https://github.com/itsDNNS/docsight/pull/899), [#900](https://github.com/itsDNNS/docsight/pull/900))
- Built-in themes from a validated catalog, canonical tokens with deprecated aliases carried over, roles derived from the core tokens, theme-tinted states and buttons, and readable status colors ([#954](https://github.com/itsDNNS/docsight/pull/954), [#955](https://github.com/itsDNNS/docsight/pull/955), [#956](https://github.com/itsDNNS/docsight/pull/956), [#957](https://github.com/itsDNNS/docsight/pull/957), [#986](https://github.com/itsDNNS/docsight/pull/986)) -- see [Themes](Themes)
- A logo that follows the theme, only defined tokens in stylesheets, and setup and login in the shared app shell ([#991](https://github.com/itsDNNS/docsight/pull/991), [#993](https://github.com/itsDNNS/docsight/pull/993), [#994](https://github.com/itsDNNS/docsight/pull/994))
- Shared button, form field, card, badge, segmented control, table, dialog, and toast components, without inline handlers or styles ([#943](https://github.com/itsDNNS/docsight/pull/943), [#959](https://github.com/itsDNNS/docsight/pull/959), [#960](https://github.com/itsDNNS/docsight/pull/960), [#963](https://github.com/itsDNNS/docsight/pull/963), [#969](https://github.com/itsDNNS/docsight/pull/969), [#987](https://github.com/itsDNNS/docsight/pull/987), [#988](https://github.com/itsDNNS/docsight/pull/988), [#989](https://github.com/itsDNNS/docsight/pull/989), [#990](https://github.com/itsDNNS/docsight/pull/990), [#992](https://github.com/itsDNNS/docsight/pull/992), [#1004](https://github.com/itsDNNS/docsight/pull/1004))
- Every built-in module in all 24 languages, and event messages in the UI language everywhere ([#975](https://github.com/itsDNNS/docsight/pull/975), [#976](https://github.com/itsDNNS/docsight/pull/976), [#977](https://github.com/itsDNNS/docsight/pull/977), [#978](https://github.com/itsDNNS/docsight/pull/978), [#979](https://github.com/itsDNNS/docsight/pull/979), [#981](https://github.com/itsDNNS/docsight/pull/981), [#983](https://github.com/itsDNNS/docsight/pull/983)) -- see [Translating](Translating)
- Accessibility and phone layout fixes ([#970](https://github.com/itsDNNS/docsight/pull/970), [#997](https://github.com/itsDNNS/docsight/pull/997), [#1006](https://github.com/itsDNNS/docsight/pull/1006), [#1016](https://github.com/itsDNNS/docsight/pull/1016), [#1018](https://github.com/itsDNNS/docsight/pull/1018), [#1021](https://github.com/itsDNNS/docsight/pull/1021))

**Modems, monitoring, and setup**
- Setup asks for the connection type and offers a searchable modem list ([#932](https://github.com/itsDNNS/docsight/pull/932)), can search the local network for the modem on request ([#933](https://github.com/itsDNNS/docsight/pull/933)), and explains why a modem connection test failed ([#934](https://github.com/itsDNNS/docsight/pull/934)) -- see [Installation](Installation#step-3-first-time-setup)
- Community modem drivers restored ([#863](https://github.com/itsDNNS/docsight/pull/863)) -- see [Driver Modules](Modules#driver-modules)
- Experimental PYUR FAST3896-15 driver ([#866](https://github.com/itsDNNS/docsight/pull/866)) -- see [PYUR FAST3896-15](Modem-PYUR-FAST3896-15)
- Modem connection test errors no longer echo modem responses ([#864](https://github.com/itsDNNS/docsight/pull/864)); they report a reason and a help link instead ([#934](https://github.com/itsDNNS/docsight/pull/934))
- The configured Connection Monitor probe interval is applied, and the latency chart stays readable during spikes ([#874](https://github.com/itsDNNS/docsight/pull/874), [#879](https://github.com/itsDNNS/docsight/pull/879))
- Integer settings reject non-integer values ([#876](https://github.com/itsDNNS/docsight/pull/876))
- Demo Mode seeds cable segment utilization ([#922](https://github.com/itsDNNS/docsight/pull/922), [#929](https://github.com/itsDNNS/docsight/pull/929)) and derives its event log from the seeded signal history ([#935](https://github.com/itsDNNS/docsight/pull/935))
- Dependency security updates for SoupSieve, pypdf, and urllib3 ([#861](https://github.com/itsDNNS/docsight/pull/861), [#882](https://github.com/itsDNNS/docsight/pull/882), [#927](https://github.com/itsDNNS/docsight/pull/927))
- Connection Monitor targets as chips with downloads in a menu ([#1041](https://github.com/itsDNNS/docsight/pull/1041)), and BQM and Smokeping graphs in one frame that follows the time range ([#1045](https://github.com/itsDNNS/docsight/pull/1045))
- The FRITZ!Box upstream power correction is explained next to the value ([#1040](https://github.com/itsDNNS/docsight/pull/1040))
- A booked-speed line in the Speedtest chart, quieter capacity caveats, and an opt-in temperature overlay ([#996](https://github.com/itsDNNS/docsight/pull/996))
- The offline shell precaches its scripts and styles ([#1020](https://github.com/itsDNNS/docsight/pull/1020)) -- see [PWA and Offline Mode](PWA-and-Offline)
- Windows Desktop Preview waits longer for another instance's runtime state ([#938](https://github.com/itsDNNS/docsight/pull/938), [#962](https://github.com/itsDNNS/docsight/pull/962))
- Dependency security updates for Werkzeug and multidict ([#1001](https://github.com/itsDNNS/docsight/pull/1001))
- Browser push sends without `pywebpush`, which removes nine dependencies and makes the image about 16 MB smaller ([#1058](https://github.com/itsDNNS/docsight/pull/1058))

**Release images**
- The `stable` image tag follows the newest release tag; install examples use it ([#904](https://github.com/itsDNNS/docsight/pull/904), [#909](https://github.com/itsDNNS/docsight/pull/909))

## v2026-09-16.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-09-16.1)

- Gaming Quality grounded in complete Speedtest measurements: the score is the weakest of latency, jitter, and packet loss; DOCSIS components and genre predictions were removed ([#855](https://github.com/itsDNNS/docsight/pull/855)) -- see [Gaming Quality Index](Features-Gaming-Quality)
- Correlation and AI export treat each source as an independent observation ([#845](https://github.com/itsDNNS/docsight/pull/845), [#848](https://github.com/itsDNNS/docsight/pull/848))
- Connection Monitor centered on per-target evidence ([#846](https://github.com/itsDNNS/docsight/pull/846))
- Modulation quality based on observed samples, with capacity scoped to SC-QAM ([#847](https://github.com/itsDNNS/docsight/pull/847)) -- see [Modulation Performance](Features-Modulation-Performance)
- Simpler German TKG compensation assistant ([#842](https://github.com/itsDNNS/docsight/pull/842)) and theme activation fixes with simpler appearance settings ([#844](https://github.com/itsDNNS/docsight/pull/844))
- Slower Vodafone Station CGA status responses are accepted ([#852](https://github.com/itsDNNS/docsight/pull/852))
- Event log loading keeps pagination on failure ([#849](https://github.com/itsDNNS/docsight/pull/849)); internal simplifications for BQM, the journal, the dashboard, and settings templates ([#853](https://github.com/itsDNNS/docsight/pull/853), [#856](https://github.com/itsDNNS/docsight/pull/856), [#857](https://github.com/itsDNNS/docsight/pull/857), [#858](https://github.com/itsDNNS/docsight/pull/858))

## v2026-09-06.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-09-06.1)

- Dashboard signal trends load from a compact API without legacy aggregation ([#837](https://github.com/itsDNNS/docsight/pull/837)); chart curves without persistent point markers ([#841](https://github.com/itsDNNS/docsight/pull/841))
- Home uses the analyzer's channel families ([#825](https://github.com/itsDNNS/docsight/pull/825))
- Vodafone Station TG downstream channels with numeric SNR are preserved ([#836](https://github.com/itsDNNS/docsight/pull/836))
- BQM highlights the selected timeframe and labels multi-day charts with dates ([#840](https://github.com/itsDNNS/docsight/pull/840))
- Safer theme installation and cleanup ([#832](https://github.com/itsDNNS/docsight/pull/832), [#833](https://github.com/itsDNNS/docsight/pull/833)) and hardened journal rendering ([#827](https://github.com/itsDNNS/docsight/pull/827))
- Dashboard surfaces moved into modules; settings form state, authentication, and dashboard calculations separated into dedicated owners ([#826](https://github.com/itsDNNS/docsight/pull/826), [#828](https://github.com/itsDNNS/docsight/pull/828), [#829](https://github.com/itsDNNS/docsight/pull/829), [#830](https://github.com/itsDNNS/docsight/pull/830), [#831](https://github.com/itsDNNS/docsight/pull/831)) -- see [Architecture](Architecture)

## v2026-08-30.1

[Release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-08-30.1)

- German TKG compensation assistant with an explanation of TKG rights in the glossary ([#810](https://github.com/itsDNNS/docsight/pull/810), [#812](https://github.com/itsDNNS/docsight/pull/812), [#813](https://github.com/itsDNNS/docsight/pull/813), [#814](https://github.com/itsDNNS/docsight/pull/814), [#816](https://github.com/itsDNNS/docsight/pull/816)) -- see [German TKG Compensation](Features-TKG-Compensation)
- Shared-medium diagram in the glossary ([#809](https://github.com/itsDNNS/docsight/pull/809))
- Correct Netgear CM3000 OFDM error counters ([#817](https://github.com/itsDNNS/docsight/pull/817))

Releases between v2026-03-26 and v2026-08-21.1 are listed in [GitHub Releases](https://github.com/itsDNNS/docsight/releases).

## Earlier milestones

The following sections record earlier milestones by theme.

## v2.0 -- Complete Platform Redesign

**[Released](https://github.com/itsDNNS/docsight/releases/tag/v2026-02-17.1)** | **[Milestone](https://github.com/itsDNNS/docsight/milestone/1)** (9/9 closed)

DOCSight v2.0: from single-modem monitoring to a multi-source DOCSIS diagnostics platform with a completely redesigned UI.

- Complete UI Redesign -- Charcoal + Purple design system, collapsible sidebar, hero card with sparkline, channel health donuts, all views modernized, mobile-responsive
- Unified Collector Interface -- Standardized pattern for all data sources with cross-source correlation ([#23](https://github.com/itsDNNS/docsight/issues/23))
- Gaming Quality Index -- A-F grade with weighted component breakdown and per-genre game compatibility cards ([#20](https://github.com/itsDNNS/docsight/issues/20))
- Modulation Watchdog & Power Drift Detection -- Per-channel QAM tracking with severity-based alerts, per-modulation thresholds from VFKD guidelines ([#21](https://github.com/itsDNNS/docsight/issues/21), [#16](https://github.com/itsDNNS/docsight/issues/16))
- Smokeping Integration -- Live latency graphs via proxy ([#22](https://github.com/itsDNNS/docsight/issues/22))
- Vodafone Station Support -- CGA6444VF/CGA4322DE + TG3442DE with auto-detection ([#14](https://github.com/itsDNNS/docsight/issues/14))
- Technicolor TC4400 Support -- Standalone DOCSIS 3.1 modem ([#24](https://github.com/itsDNNS/docsight/issues/24))
- Vodafone Ultra Hub 7 Support -- Sercomm DOCSIS 3.1 router ([#29](https://github.com/itsDNNS/docsight/issues/29))
- BNetzA Integration -- Upload official Breitbandmessung PDF protocols ([#28](https://github.com/itsDNNS/docsight/issues/28))
- Demo/Test Mode -- 9 months of seeded history, no real router needed ([#30](https://github.com/itsDNNS/docsight/issues/30))
- FritzBox Event Log Parser -- Closed: redundant with existing event log ([#17](https://github.com/itsDNNS/docsight/issues/17))
- OFDMA Channel Analysis -- Closed: subcarrier data not exposed by any modem API ([#18](https://github.com/itsDNNS/docsight/issues/18))

## Post-v2.0 Releases

- Incident Import, Icons & Search -- Excel/CSV import, icon picker, full-text search ([#58](https://github.com/itsDNNS/docsight/issues/58))
- Incident Groups -- Organize entries under named incidents with status tracking ([#66](https://github.com/itsDNNS/docsight/issues/66))
- BNetzA Automated Measurements -- File watcher, CSV parser, headless Breitbandmessung sidecar ([#63](https://github.com/itsDNNS/docsight/issues/63))
- Arris CM3500B Driver -- Mixed DOCSIS 3.0/3.1, HTTPS enforcement ([#77](https://github.com/itsDNNS/docsight/issues/77))
- Unitymedia Connect Box (CH7465) Driver -- Session-based auth
- Speedtest Server Tracking -- Server ID and name in results table ([#79](https://github.com/itsDNNS/docsight/issues/79))
- Upstream Bandwidth Display -- Per-channel bitrate and aggregate capacity from QAM order ([#81](https://github.com/itsDNNS/docsight/issues/81))
- BQM Calendar View -- Month grid, slideshow, cross-view date linking ([#65](https://github.com/itsDNNS/docsight/issues/65))
- BQM Bulk Import -- Upload historical images with auto-date detection ([#67](https://github.com/itsDNNS/docsight/issues/67))
- 4096QAM MER Threshold Fix -- Corrected to CableLabs PHYv3.1 spec values (39/40 dB)
- Multi-Channel Comparison -- Overlay up to 6 channels for side-by-side analysis ([#80](https://github.com/itsDNNS/docsight/issues/80))
- Notification System -- Webhook, ntfy, Discord, Gotify with severity filtering and cooldown ([#19](https://github.com/itsDNNS/docsight/issues/19))
- Backup & Restore -- Scheduled backups with retention, one-click download, restore from setup wizard ([#64](https://github.com/itsDNNS/docsight/issues/64))
- CM3500 Provisioned Speeds -- Parse speeds from service flow configuration ([#84](https://github.com/itsDNNS/docsight/issues/84))
- Journal Export -- CSV, JSON, and Markdown export for journal entries ([#68](https://github.com/itsDNNS/docsight/issues/68))
- API Token Authentication -- Bearer tokens for programmatic access by external clients like Home Assistant or companion apps
- In-App Glossary -- Contextual help popovers explaining DOCSIS terminology on the dashboard ([#158](https://github.com/itsDNNS/docsight/issues/158))
- Health Hysteresis -- Prevents status flapping between severity levels ([#169](https://github.com/itsDNNS/docsight/issues/169))
- Compact Dashboard -- Collapsible channel details for a streamlined overview
- Diagnostic Notes in PDF -- Complaint PDF export flags out-of-spec DOCSIS values with explanations
- Security Hardening -- Rate limiting, session protection, dependency audit ([#160](https://github.com/itsDNNS/docsight/issues/160))
- Sagemcom F@st 3896 Driver -- JSON-RPC API with SHA-512 auth ([#163](https://github.com/itsDNNS/docsight/issues/163))
- Hitron CODA-56 Driver -- Clean JSON API, DOCSIS 3.1 ([#172](https://github.com/itsDNNS/docsight/issues/172))
- Arris SB6141 Driver -- DOCSIS 3.0 standalone, no auth, transposed HTML table scraping ([#174](https://github.com/itsDNNS/docsight/issues/174))
- Arris CM8200A Driver -- ISP-branded DOCSIS 3.1 with IP-based session reuse ([#168](https://github.com/itsDNNS/docsight/issues/168))
- Netgear CM3000 Driver -- DOCSIS 3.1 standalone, JS variable parsing ([#164](https://github.com/itsDNNS/docsight/issues/164))
- Cable Segment Utilization -- FRITZ!Box cable segment load monitoring with correlation integration ([#188](https://github.com/itsDNNS/docsight/issues/188))
- Arris SB6190 Driver -- DOCSIS 3.0, HTTPS with CGI auth, community-contributed ([#192](https://github.com/itsDNNS/docsight/issues/192))
- All-Channel Compare Presets -- One-click "All Downstream" / "All Upstream" overlay with auto-scaling colors ([#206](https://github.com/itsDNNS/docsight/issues/206))
- Pin This Day -- Preserve raw-resolution Connection Monitor samples for specific days to protect evidence from automatic aggregation ([#204](https://github.com/itsDNNS/docsight/issues/204))
- Modulation Health Baseline -- DS health index normalized per-channel against observed baseline instead of theoretical max QAM
- Channel History Fix -- Fixed empty channel history for Vodafone Station and UltraHub7 caused by float-string channel IDs ([#210](https://github.com/itsDNNS/docsight/issues/210))
- Navigation Simplification -- Mobile-first sidebar with collapsible Analysis group, unified Extensions panel, tablet breakpoint fix ([#217](https://github.com/itsDNNS/docsight/issues/217))
- Settings UX Guard -- Warns before module toggles and theme apply when form has unsaved changes ([#215](https://github.com/itsDNNS/docsight/issues/215))
- Channel Timeline UX -- URL-persistent state via hash fragment, distinct empty states, per-direction state memory for compare mode ([#218](https://github.com/itsDNNS/docsight/issues/218))
- Non-DOCSIS Router Support -- Generic Router mode for fiber, DSL, and satellite connections ([#129](https://github.com/itsDNNS/docsight/issues/129))
- Community Modem Drivers -- Pluggable driver architecture for community contributions ([#131](https://github.com/itsDNNS/docsight/issues/131))

## Module System

**[Epic #128](https://github.com/itsDNNS/docsight/issues/128)** | Released in v2026-02-28.x

DOCSight is now modular. Every major feature is a self-contained module that can be enabled, disabled, or replaced.

- Core Loader Framework -- Manifest-first auto-discovery, dynamic loading, error isolation ([#122](https://github.com/itsDNNS/docsight/issues/122))
- Frontend Integration -- Dynamic sidebar, settings panels, CSS/JS auto-loading from modules ([#123](https://github.com/itsDNNS/docsight/issues/123))
- Management API & Settings UI -- Enable/disable modules, status badges, restart banner ([#124](https://github.com/itsDNNS/docsight/issues/124))
- Pilot Migration: Weather -- First module migration, validates architecture end-to-end ([#125](https://github.com/itsDNNS/docsight/issues/125))
- Migrate All Features -- 8 built-in modules: Backup, BNetzA, BQM, Journal, MQTT, Reports, Speedtest, Weather ([#126](https://github.com/itsDNNS/docsight/issues/126))
- Community Module Registry -- [docsight-modules](https://github.com/itsDNNS/docsight-modules) repo with starter template and development guide ([#127](https://github.com/itsDNNS/docsight/issues/127))

See the **[Module System wiki page](Modules)** for how to install, manage, and build modules.

## Dashboard & Settings Redesign

Released in v2026-03-01.1

- Dashboard Redesign -- Mobile-first PWA dashboard with hero card, metric cards, health rings, grouped channel tables, responsive breakpoints with bottom tab bar on mobile
- Settings Redesign -- Modular design system with glass cards, toggle rows, consistent layout
- Theme Engine -- Themes as modules with 3 built-in themes (Classic, Ocean, Tribu), live preview, instant switch. Community themes via module registry
- PWA & Offline -- Service worker, self-hosted dependencies and fonts, installable as a PWA
- Design System -- Modular CSS architecture: tokens, components, views, modals, fonts. Per-module CSS isolation
- Smokeping Module Extraction -- Smokeping extracted to full module with own routes, i18n, templates, and JS

## Modulation Performance

Released in v2026-03-06

- Per-Protocol-Group Health Index -- Correct scaling per (direction, DOCSIS version) ([#92](https://github.com/itsDNNS/docsight/issues/92))
- Multi-Day Overview -- Stacked distribution bars and dual-axis health/low-QAM trend (7d/30d)
- Intraday Channel Drill-Down -- Per-channel modulation timelines with degradation summaries
- Low-QAM Exposure KPI -- Percentage of time at or below configurable threshold
- Sample Density Indicator -- Originally compared actual and expected sample counts; replaced by a neutral observed sample count in [#847](https://github.com/itsDNNS/docsight/pull/847)

## Before/After Comparison

Released in v2026-03-10.1

- Side-by-Side Period Comparison -- Compare two custom time windows or quick presets with the same signal metrics used in trends ([#50](https://github.com/itsDNNS/docsight/issues/50))
- Health Distribution Summaries -- Per-period quality breakdown for faster before/after assessment
- Complaint Evidence Integration -- Send the active comparison directly into the complaint letter and technical PDF export
- Mobile-Friendly Comparison Layout -- Responsive controls and tables that remain usable on narrow screens

## BQM Native Charts

Released in v2026-03-16

- ✅ **CSV data collection** -- Daily automated CSV Yesterday fetch from ThinkBroadband with up to 2 hours of random spread after the configured collect time (min 00:30) ([#136](https://github.com/itsDNNS/docsight/issues/136))
- ✅ **Native uPlot charts** -- Interactive latency band (min/max) and proportional packet loss markers, replacing static PNG images
- ✅ **Today/Yesterday/7d/30d quick-range** -- Quick navigation with PNG fallback for historical dates
- ✅ **Authenticated collector** -- Share URL extraction with encrypted credentials via ConfigManager

## Modem Restart Detection

Released in v2026-03-17

- ✅ **Error counter reset detection** -- Detects modem restarts by monitoring error counter resets across collection cycles ([#60](https://github.com/itsDNNS/docsight/issues/60))
- ✅ **Event log integration** -- Restart events surfaced in the event log with i18n labels

## CGM4981COM Driver

Released in v2026-03-24

- ✅ **Technicolor CGM4981COM** -- Cox Panoramic Gateway PM8/XB8, community-contributed by @coltonfitzgerald ([#254](https://github.com/itsDNNS/docsight/issues/254))

## Quality & Polish Pass

Released in v2026-03-16 through v2026-03-24

- ✅ **Comprehensive frontend quality audit** -- Accessibility (focus-visible, aria-pressed, keyboard handlers), CSS token consistency, contrast fixes for light mode across all views
- ✅ **Speedtest trigger button** -- Manual speedtest trigger from the Speedtest page ([#255](https://github.com/itsDNNS/docsight/issues/255))
- ✅ **System font toggle** -- Settings > Appearance toggle to switch from Outfit to OS default font ([#287](https://github.com/itsDNNS/docsight/issues/287))
- ✅ **Sagemcom session recovery** -- Fixed login crash and session recovery after manual modem login
- ✅ **Modem URL fix** -- Settings page no longer silently reverts user-configured modem URLs ([#288](https://github.com/itsDNNS/docsight/issues/288))
- ✅ **Report i18n** -- Recursive template string extraction and restored accents ([#256](https://github.com/itsDNNS/docsight/issues/256))

## Supply Chain Hardening

Released in v2026-03-26

- ✅ **Dependency pinning** -- All Python dependencies pinned to exact versions with cryptographic hashes via pip-compile ([#294](https://github.com/itsDNNS/docsight/pull/294))
- ✅ **Docker image pinning** -- Base image pinned to SHA256 manifest digest
- ✅ **GitHub Actions pinning** -- All CI actions pinned to commit SHAs
- ✅ **Automated vulnerability audit** -- pip-audit runs on every push/PR via pypa/gh-action-pip-audit
- ✅ **Dependabot** -- Weekly automated updates for pip, GitHub Actions, and Docker
- ✅ **Python 3.13** -- Runtime upgraded from Python 3.12 to 3.13 ([#296](https://github.com/itsDNNS/docsight/pull/296))

## Smart Capture

Released in v2026-03-16.1

- Event-driven speedtest triggers with modulation, SNR, error spike, and health change detection ([#234](https://github.com/itsDNNS/docsight/issues/234))
- Configurable guardrails: global cooldown, per-trigger cooldown, max actions per hour, flapping detection
- Execution history with status tracking (pending, fired, completed, suppressed, expired)
- Correlation timeline integration for Smart Capture entries
- Follow-up: Per-trigger sub-settings and Connection Monitor packet loss trigger ([#245](https://github.com/itsDNNS/docsight/issues/245))

## Connection Monitor

Released in v2026-03-11.1

- ✅ **Phase 1: Continuous target monitoring** -- Always-on latency probing with ICMP/TCP, per-target stats, PingPlotter-style charts, outage log, CSV export ([#194](https://github.com/itsDNNS/docsight/issues/194))
- ✅ **Phase 2: Traceroute burst capture** -- On-demand and event-triggered traceroute with hop-level evidence via dedicated setuid C helper ([#196](https://github.com/itsDNNS/docsight/issues/196))
- ~~Phase 3: Remote probe / lightweight agent~~ -- Closed. Not planned. ([#197](https://github.com/itsDNNS/docsight/issues/197))
- ✅ **Sample aggregation** -- Tiered retention with minute/hour averages for long-term trends, 30d/90d views ([#198](https://github.com/itsDNNS/docsight/issues/198))
