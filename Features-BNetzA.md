# BNetzA / Broadband Measurement

DOCSight imports fixed-line Breitbandmessung PDF protocols and CSV measurement data so you can view speeds alongside your DOCSIS observations. Files can be uploaded manually or imported from a watched directory.

## What Is the Breitbandmessung?

[Breitbandmessung](https://www.breitbandmessung.de/) is the Bundesnetzagentur’s measurement platform. For German fixed-line internet access, its official procedure assesses the following **alternative criteria**, separately for download and upload:

1. **Maximum speed:** fewer than two of the three measurement days contain at least one measurement reaching 90% of the contractually agreed maximum speed.
2. **Normally available speed:** fewer than 90% of the measurements reach the contractually agreed normally available speed (fewer than 27 of 30 measurements).
3. **Minimum speed:** the contractually agreed minimum speed is undercut at least once on each of at least two of the three measurement days.

Meeting any one of these deviation criteria in either upload or download is sufficient for the procedure to identify a performance shortfall. Use the maximum, normally available, and minimum speeds in your contract summary or product information sheet, rather than a single advertised speed. See the [Bundesnetzagentur’s fixed-line criteria and procedure](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Internetgeschwindigkeit/start.html).

The official protocol supports asserting rights under [§ 57(4) TKG](https://www.gesetze-im-internet.de/tkg_2021/__57.html) against your provider. It does not bind a court, set a reduction amount, or guarantee reduction or termination. See [Filing a Complaint](Filing-a-Complaint#performance-shortfalls--574-tkg) for the conditions and escalation routes.

## How to Get a Measurement Protocol

For the **fixed-line** procedure:

1. Download the **Breitbandmessung Desktop App** from [breitbandmessung.de](https://www.breitbandmessung.de/).
2. Follow the current [official procedure and linked technical instructions](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Internetgeschwindigkeit/start.html), including the required test setup.
3. Complete **30 measurements within 14 days** of starting the campaign: **10 on each of three distinct calendar days**, with **at least one calendar day between measurement days**.
4. Leave **at least five minutes** between measurements on a measurement day, and **at least three hours between the fifth and sixth measurement**.
5. Save the PDF protocol produced at the end of the campaign. Keep the original for submission to your provider.

An ordinary browser speed test is not this fixed-line evidence procedure. Mobile connections have a [separate official procedure and app](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Internetgeschwindigkeit/start.html) with different criteria. The DOCSight import workflow described here is for fixed-line exports; mobile-protocol import is not documented as supported.

## Uploading Into DOCSight

1. Open **BNetzA** (**Cases > BNetzA** on `main`, the sidebar in the `v2026-09-16.1` release).
2. Use the upload control to select a PDF protocol or supported CSV file, up to 10 MB.
3. Review the imported provider, dates, tariff speeds, measured speeds, and any parsed protocol result against the original file.

DOCSight extracts available download and upload measurements and protocol results. It does not independently certify the measurement setup or decide your legal entitlement. You can upload multiple campaigns over time and download stored original PDFs.

## What Gets Displayed

### Home and dashboard card

When measured averages are available, the `v2026-09-16.1` dashboard card shows the latest campaign’s download and upload averages against its maximum tariff speeds, plus the provider, date, and a result badge. On `main`, Home shows the latest campaign in the source row as the measured share of the maximum download speed with its verdict (*No deviation* or *Deviation found*).

### Detail View

The BNetzA table lists imported campaigns and their tariff and measured speeds. Expand a campaign with individual measurements to see dates, times, and speeds. The detail colors are simple tariff comparisons:

- **Critical color:** below the imported minimum speed, when available
- **Warning color:** below the imported normally available speed, unless already marked critical
- **Normal text color:** neither comparison applies

These colors are not per-measurement legal verdicts. The verdict column indicates whether DOCSight parsed a deviation for either direction; on `main` it shows the verdict as text (*No deviation* or *Deviation found*) next to its icon, and row actions stay aligned even when a row has no PDF or complaint action. On small screens, campaign rows are compacted. Currently, an unknown result can also appear with the positive verdict, so use the original PDF to check the actual protocol finding. A verdict does not confirm compliance with the official procedure.

## Correlation and evidence

The [Correlation Analysis](Features-Correlation-Analysis) view does not plot BNetzA campaigns. The correlation API includes them when requested with `sources=bnetz`, and the [Evidence Journey](Features-Evidence-Journey) lists BNetzA measurements in the selected window as optional evidence. Compare measured speeds with DOCSIS signal observations from the same period as supplemental context for a [complaint](Filing-a-Complaint).

## Complaint Letter

For a campaign with a parsed deviation:

1. Open **BNetzA** (**Cases > BNetzA** on `main`, the sidebar in the `v2026-09-16.1` release).
2. Find the campaign and click its **pencil icon** to open the complaint dialog with that campaign selected.
3. Check the report period, optional customer details, and selected evidence before generating and editing the letter.

The letter can include the protocol date and contracted versus measured speeds. Review its wording and legal references for your contract. A French or Spanish interface or translated regulator reference does not extend German TKG rights to another country.

The regular **File Complaint** dialog also offers **Include BNetzA measurement data**. Within the report period, DOCSight prefers the newest campaign with a parsed deviation; if none has one, it uses the newest campaign. Review the selected data before sharing.

## Automated File Watcher

DOCSight can watch a directory for exported measurement files and import them automatically. File import does not perform or certify a measurement campaign.

### Setup

1. Go to **Settings > BNetzA File Watcher** (**Settings > Evidence and reports** on `main`)
2. Enable **File Watcher**
3. Set the **Watch Directory** (default: `/data/bnetz`)
4. Save

Or via environment variables:

```
BNETZ_WATCH_ENABLED=true
BNETZ_WATCH_DIR=/data/bnetz
```

By default, the watcher checks the directory every 5 minutes for new `.pdf` and `.csv` files. Successfully imported files are moved to a `processed/` subdirectory, and a `.imported` marker file tracks which files have already been processed to prevent duplicates.

### Watcher Status Banner

When the watcher is enabled, a banner shows its directory, the most recent import count when nonzero, and the next check when available.

### Docker Compose Sidecar

The [Example Compose Stacks](Example-Compose-Stacks#with-bnetza-sidecar) page includes a third-party sidecar example. Treat this as deployment guidance. Running an official application in a third-party container or importing its output does not establish that an automated campaign satisfies the official procedure or is certified evidence. Follow the official measurement requirements and retain the original protocol.

## CSV Import

DOCSight accepts supported CSV exports with semicolon or comma separators and German or English decimal notation. Upload them manually or use the file watcher.

CSV imports store the download and upload verdicts as `unknown`; they do not include the official PDF’s finding. The current interface may still show a positive verdict for an unknown result. Retain the official protocol for a claim and do not treat the CSV or its badge as a substitute.

## Enabling and Disabling

BNetzA is enabled by default. Its feature toggle is under **Settings > Extensions**. The file watcher has separate settings under **BNetzA File Watcher**.

You can also disable the feature with:

```
BNETZ_ENABLED=false
```

Disabling the feature hides its views without deleting stored measurements.

## API Endpoints

All endpoints require authentication.

| Method | Path | Description |
|---|---|---|
| POST | `/api/bnetz/upload` | Upload a BNetzA PDF or CSV (multipart/form-data, field: `file`) |
| GET | `/api/bnetz/measurements` | List imported campaigns and parsed results (default limit: 50) |
| GET | `/api/bnetz/pdf/<id>` | Download the original uploaded PDF, if stored |
| DELETE | `/api/bnetz/<id>` | Delete a measurement campaign |

For full API details, see the [API Reference](API-Reference#bnetza-measurements).
