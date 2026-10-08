# Incident Journal

A built-in log to document ISP issues over time. Replaces spreadsheet-based tracking and feeds directly into complaint letters.

![Incident Journal in the former sidebar layout](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/journal.png)

*Screenshots on this page show the former sidebar layout and were captured with synthetic demo data.*

## Features at a Glance

- **Incident groups** to organize entries under named containers (e.g., "Upstream Noise 2024")
- **Export** entries as CSV, JSON, or Markdown
- **Import** existing documentation from Excel (.xlsx) or CSV files with a preview and inline validation
- **Auto-detect icons** based on entry keywords (phone, outage, technician, ...)
- **Customizable icons** via icon picker in the edit modal
- **Full-text search** with result highlighting
- **Month/year grouping** with sticky section headers
- **Batch delete** with double confirmation
- **File attachments** (screenshots, PDFs, up to 10 per entry)
- **Translated** with the rest of the DOCSight interface

## Creating an Entry

1. Open **Cases > Incident Journal** in the navigation (in the `v2026-09-16.1` release: **Incident Journal** under Documentation in the sidebar)
2. Click **New Entry**
3. Fill in:
   - **Date**: When the issue occurred
   - **Title**: Brief description, for example "Complete outage during prime time"
   - **Description**: What happened, what you observed, and what evidence belongs with it
   - **Icon**: Auto-detected from title keywords, or pick manually
   - **Incident**: Optionally assign to an incident group (see below)
4. Save the entry
5. Attach screenshots or files after the entry exists. Attachments can include modem screenshots, BQM images, Speedtest results, SmokePing charts, support letters, timestamps, symptoms, and ISP references.

## Icon Auto-Detection

DOCSight automatically assigns theme icons based on keywords in the entry title. The examples below are the German keywords the `v2026-09-16.1` release recognizes:

| Icon | Category | Example Keywords |
|---|---|---|
| Phone | Phone calls | Telefonat, Anruf, Hotline, Callcenter |
| Wrench | Technician visits | Techniker, Monteur, Reparatur, Vor Ort |
| Warning | Outages | Ausfall, Stoerung, Offline, Disconnect |
| Envelope | Written communication | E-Mail, Schreiben, Einschreiben, Fax |
| Alert | Complaints | Beschwerde, Reklamation, Widerspruch |
| Document | Contract matters | Vertrag, Kuendigung, Tarif, Wechsel |
| Chart | Measurements | Messung, Speedtest, Breitbandmessung |
| Building | Authorities | Bundesnetzagentur, BNetzA, Schlichtung |
| Dollar | Billing | Rechnung, Erstattung, Gutschrift, Minderung |
| Router | Hardware | Router, Modem, Fritz!Box, Geraetetausch |
| Speech | Documentation | Protokoll, Nachweis, Beweis, Screenshot |
| Scale | Legal | Anwalt, Klage, Gericht, Mahnung, Frist |

> **Main branch (`latest`):** keywords come from the journal's translations and match in the UI language plus English and German, because entries are often written or imported in another language. English examples: *phone, hotline* (phone calls), *technician, repair* (technician visits), *outage, no internet* (outages), *email, letter* (written communication), *complaint* (complaints), *contract, cancellation* (contract matters), *speed test, bandwidth* (measurements), *regulator, ombudsman* (authorities), *invoice, refund* (billing), *router, modem* (hardware), *screenshot, evidence* (documentation), *lawyer, deadline* (legal). `GET /api/journal/icon-keywords` returns the active keyword lists.

You can override the auto-detected icon by clicking any icon in the picker. Select **auto** to revert to automatic detection.

![Edit Entry with Icon Picker](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/incident-edit.png)

## Importing Existing Documentation

If you already have incident records in a spreadsheet, you can import them directly.

![Import Modal](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/import-modal.png)

### Supported Formats

- **Excel** (.xlsx) -- including multi-sheet workbooks
- **CSV** -- auto-detects delimiter (semicolon, comma, tab) and encoding

### How It Works

1. Click **Import** in the journal header
2. Drag and drop your file or use **Browse CSV or Excel file** (max 5 MB)
3. DOCSight auto-detects which columns contain the date, title, and description
4. Review the preview table before importing anything
5. Check the inline validation state for parsed rows, skipped rows, duplicates, and rows with missing dates
6. Deselect rows you do not want
7. Click **Import Selected** to confirm

Rows without a valid date remain visible in the preview, but they are not importable until fixed. If you select only rows that are skipped or missing required data, DOCSight keeps the import button disabled and shows that no valid rows are selected.

### Auto-Detection Details

- **Date column**: Detected by date patterns (DD.MM.YYYY, DD.MM., YYYY-MM-DD, ISO)
- **Title column**: Shorter text column (not the date)
- **Description column**: Longer text column
- **Month headers**: German month headers like "November 2023" in a column are recognized and used to fill in missing year information for DD.MM. dates
- **Empty/header rows**: Automatically skipped

### Re-importing

Importing the same file again is safe. DOCSight checks for duplicates (matching date + title) and marks them in the preview. Already-existing entries are skipped during import.

## Search

The search bar filters entries by date, title, and description. Results are highlighted in the table. Type at least 2 characters to start searching. Press **Escape** to clear.

## Month/Year Grouping

When sorted by date (default), entries are grouped under sticky month/year headers (e.g., "February 2026", "January 2026"). The headers stay visible while scrolling through a month's entries.

## Deleting an Entry

> **Main branch (`latest`)**

**Delete** in the entry dialog removes the entry from the list at once and shows a toast with **Undo** for 6 seconds (hovering or focusing it pauses the time). The entry is deleted when the toast runs out or when you leave the page; **Undo** brings it back. In the `v2026-09-16.1` release, a confirmation dialog asks first and the deletion is immediate.

## Batch Delete

Open the **More actions** menu (⋯) in the journal header and choose **Delete All** to remove all entries at once. DOCSight uses styled confirmation dialogs for destructive actions, including the extra typed confirmation for deleting everything. Cancelling a confirmation simply closes it.

This action is irreversible and also removes all attachments.

> **Main branch (`latest`):** **New Entry** is the primary action, **Import** and **Export** are secondary actions, and **Delete All** lives in the **More actions** menu. In the `v2026-09-16.1` release, **Delete All** is a separate button in the header.

---

## Incident Groups

Incident groups let you organize journal entries under named containers. Useful for users with months of monitoring who need to separate distinct issues (e.g., "Upstream Noise 2024" vs. "Firmware Problems 2025").

### Case Cards and Steps

> **Main branch (`latest`)**

The journal opens with a card per case, open cases first: status, window, number of notes, how many evidence sources are ready, stale, or missing, and the next useful step. **Continue** or **Open** opens the case.

Inside a case, three steps show what is done and what comes next:

1. **Window**: done once the case has dates; otherwise **Set window**.
2. **Evidence**: for example *Evidence · 4 of 6 ready*. Missing and stale sources list their action right in the row, such as *Open speed tests* or *Add note* (the note goes straight into the case). With every source ready, the list folds away.
3. **Export**: the report or PDF.

Cases can also be built from the [Event Log](Features-Event-Log) (**Add to case…**), from a [Correlation](Features-Correlation-Analysis) range (**Save as case**), and from a chart [snapshot](Features-Signal-Trends#snapshot-of-a-point).

### Filter Bar

A pill-based filter bar appears above the journal table:
- **All**: Show all entries
- **Unassigned**: Show entries not assigned to any incident
- **Incident pills**: One per incident, with status dot (red=open, green=resolved, amber=escalated), name, and entry count
- **+**: Create a new incident

Hover over an incident pill to reveal the edit icon.

### Incident Summary

When an incident is selected, a summary panel appears showing:
- Name, status badge, date range, entry count
- Description preview (up to 200 characters)
- Edit button to open the incident modal

### Creating an Incident

1. Click **+** in the filter bar
2. Fill in:
   - **Name**: e.g., "Upstream Noise Issue"
   - **Status**: Open, Resolved, or Escalated
   - **Start/End Date**: When the incident began/was resolved
   - **Icon**: Optional
   - **Description**: Detailed context
3. Save

### Case timeline

Select **View Timeline** (or **Build report**) in the incident summary to open the case timeline. It shows the case header, its entries, a signal timeline chart for the case period, and any BNetzA measurements in that period.

> **Main branch (`latest`):** with DOCSIS data, the case timeline also shows **Channel status during this case**, the per-channel [status matrix](Features-Channel-Timeline#status-mode) for the case period. For closed cases, the current-value column shows the state at the end of the period.

The [Evidence Journey](Features-Evidence-Journey) can use a case as its problem window and hand that fixed period to the complaint report.

### Assigning Entries

- When creating or editing an entry, use the **Incident** dropdown to assign it to a group
- When creating a new entry while an incident is selected, the dropdown auto-selects that incident
- Deleting an incident does not delete its entries -- they become unassigned

---

## Export

Click **Export** in the journal header to download your entries. Three formats are available:

- **CSV** -- for spreadsheets and further analysis
- **JSON** -- for programmatic use or backup
- **Markdown** -- for pasting into documents, wikis, or LLMs

The export includes all entries matching the current filter (incident selection and search query). Each entry contains its date, title, description, icon, and incident assignment.

---

## Storage

- All entries and incidents are stored permanently in the SQLite database (not subject to history cleanup)
- Attachments are stored as BLOBs in the database, no filesystem dependency
- The `icon` field stores manual icon overrides (auto-detected icons are not stored)
- The journal feeds directly into complaint letters and PDF reports

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/journal?search=query&incident_id=N` | List entries (incident_id: omit=all, 0=unassigned, N=specific) |
| POST | `/api/journal` | Create new entry |
| PUT | `/api/journal/<id>` | Update entry (including icon and incident_id) |
| DELETE | `/api/journal/<id>` | Delete single entry |
| POST | `/api/journal/import/preview` | Upload file, get parsed preview |
| POST | `/api/journal/import/confirm` | Bulk-import selected rows |
| DELETE | `/api/journal/batch` | Batch delete (by IDs or all) |
| GET | `/api/journal/export?format=csv\|json\|markdown` | Export entries in the specified format |
| GET | `/api/incidents` | List incident containers with entry counts |
| POST | `/api/incidents` | Create incident container |
| PUT | `/api/incidents/<id>` | Update incident |
| DELETE | `/api/incidents/<id>` | Delete incident (entries become unassigned) |
| POST | `/api/incidents/<id>/assign` | Assign entries to incident |

See the [API Reference](API-Reference) for full details.
