# Incident Journal

A built-in log to document ISP issues over time. Replaces spreadsheet-based tracking and feeds directly into complaint letters.

## Creating an Incident

1. Go to **Incident Journal** in the sidebar (under Documentation)
2. Click **New Incident**
3. Fill in:
   - **Date**: When the issue occurred
   - **Title**: Brief description (e.g., "Complete outage during prime time")
   - **Description**: Detailed account of what happened
4. Save the incident
5. Optionally attach screenshots or files (up to 10 attachments per incident, max 10 MB each)

## Using Incidents

- All incidents are stored permanently in the SQLite database (not subject to history cleanup)
- Attachments are stored as BLOBs in the database, no filesystem dependency
- The incident history can be referenced when filing complaints or generating reports
- Available in all 4 languages (EN/DE/FR/ES)

## Table View

Incidents are displayed in a sortable table with:
- Date, title, and description preview
- Attachment count with thumbnail previews
- Edit and delete actions
