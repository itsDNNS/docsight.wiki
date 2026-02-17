# Incident Journal

A built-in log to document ISP issues over time. Replaces spreadsheet-based tracking and feeds directly into complaint letters.

![Incident Journal](https://raw.githubusercontent.com/itsDNNS/docsight/main/docs/screenshots/journal.png)

## Features at a Glance

- **Import** existing documentation from Excel (.xlsx) or CSV files
- **Auto-detect icons** based on incident keywords (phone, outage, technician, ...)
- **Customizable icons** via icon picker in the edit modal
- **Full-text search** with result highlighting
- **Month/year grouping** with sticky section headers
- **Batch delete** with double confirmation
- **File attachments** (screenshots, PDFs, up to 10 per incident)
- **4 languages** (EN/DE/FR/ES)

## Creating an Incident

1. Go to **Incident Journal** in the sidebar (under Documentation)
2. Click **New Entry**
3. Fill in:
   - **Date**: When the issue occurred
   - **Title**: Brief description (e.g., "Complete outage during prime time")
   - **Icon**: Auto-detected from title keywords, or pick manually
   - **Description**: Detailed account of what happened
4. Save the incident
5. Optionally attach screenshots or files (up to 10 attachments per incident, max 10 MB each)

## Icon Auto-Detection

DOCSight automatically assigns theme icons based on keywords in the incident title:

| Icon | Category | Example Keywords |
|---|---|---|
| Phone | Phone calls | Telefonat, Anruf, Hotline, Callcenter |
| Wrench | Technician visits | Techniker, Monteur, Reparatur, Vor Ort |
| Warning | Outages | Ausfall, Stoerung, Offline, Disconnect |
| Envelope | Written communication | E-Mail, Schreiben, Einschreiben, Fax |
| Alert | Complaints | Beschwerde, Reklamation, Widerspruch |
| Document | Contract matters | Vertrag, Kuendigung, Tarif, Wechsel |
| Chart | Measurements | Messung, Speedtest, Breitbandmessung |
| Building | Authorities | Bundesnetzagentur, BNetzA, Schichtung |
| Dollar | Billing | Rechnung, Erstattung, Gutschrift, Minderung |
| Router | Hardware | Router, Modem, Fritz!Box, Geraetetausch |
| Speech | Documentation | Protokoll, Nachweis, Beweis, Screenshot |
| Scale | Legal | Anwalt, Klage, Gericht, Mahnung, Frist |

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
2. Drag & drop your file or click to browse (max 5 MB)
3. DOCSight auto-detects which columns contain the date, title, and description
4. Review the preview table -- deselect any rows you don't want
5. Duplicates (same date + title) are automatically marked and deselected
6. Click **Import Selected** to confirm

### Auto-Detection Details

- **Date column**: Detected by date patterns (DD.MM.YYYY, DD.MM., YYYY-MM-DD, ISO)
- **Title column**: Shorter text column (not the date)
- **Description column**: Longer text column
- **Month headers**: German month headers like "November 2023" in a column are recognized and used to fill in missing year information for DD.MM. dates
- **Empty/header rows**: Automatically skipped

### Re-importing

Importing the same file again is safe. DOCSight checks for duplicates (matching date + title) and marks them in the preview. Already-existing entries are skipped during import.

## Search

The search bar filters incidents by date, title, and description. Results are highlighted in the table. Type at least 2 characters to start searching. Press **Escape** to clear.

## Month/Year Grouping

When sorted by date (default), incidents are grouped under sticky month/year headers (e.g., "February 2026", "January 2026"). The headers stay visible while scrolling through a month's entries.

## Batch Delete

Click **Delete All** to remove all incidents at once. This requires double confirmation:

1. A confirmation dialog showing the number of entries
2. Typing the word `DELETE` in a prompt

This action is irreversible and also removes all attachments.

## Storage

- All incidents are stored permanently in the SQLite database (not subject to history cleanup)
- Attachments are stored as BLOBs in the database, no filesystem dependency
- The incident history is referenced when filing complaints or generating reports
- The `icon` field stores manual icon overrides (auto-detected icons are not stored)

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/incidents?search=query` | List incidents (with optional full-text search) |
| POST | `/api/incidents` | Create new incident |
| PUT | `/api/incidents/<id>` | Update incident (including icon) |
| DELETE | `/api/incidents/<id>` | Delete single incident |
| POST | `/api/incidents/import/preview` | Upload file, get parsed preview |
| POST | `/api/incidents/import/confirm` | Bulk-import selected rows |
| DELETE | `/api/incidents/batch` | Batch delete (by IDs or all) |

See the [API Reference](API-Reference) for full details.
