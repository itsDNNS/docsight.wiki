# Backup & Restore

DOCSight can create full backups of all your monitoring data and restore them on a fresh instance. This protects months of collected ISP evidence against disk failures or accidental container removal.

## What Gets Backed Up

A DOCSight backup is a `.tar.gz` archive containing:

| File | Content |
|---|---|
| `docsis_history.db` | The full DOCSight SQLite database, including signal history, events, speedtest data, journal entries, attachments metadata, incidents, BQM data, BNetzA measurements, weather history, API tokens, segment utilization, and internal app metadata |
| `config.json` | All settings (modem type, URLs, credentials, integrations) |
| `.config_key` | Fernet encryption key for credential decryption |
| `connection_monitor.db` | Connection Monitor targets, latency samples, and outage history |
| `backup_meta.json` | Backup metadata (timestamp, version, table row counts) |

The archive contains the key that decrypts the stored passwords, so keep backups as safe as a password. It does not contain the session signing key, so a backup cannot be used to sign in.

Demo-seeded rows are filtered out for the main demo-populated monitoring tables before the archive is created. User-created data remains in the backup. The exact filtered table list is implementation-defined, so this should be treated as "demo content is reduced where supported", not as a blanket guarantee that every future `is_demo=1` row in every table is removed.

## Manual Backup (Download)

1. Go to **Settings** > **Data and storage**
2. Click **Download Backup**
3. Save the `.tar.gz` file

The backup is created in-memory and streamed to your browser. The database is copied atomically using SQLite `VACUUM INTO`, so the backup is always consistent even while DOCSight is actively collecting data. Backups larger than the [size limits](#size-limits) are not offered for download.

## Scheduled Automatic Backups

DOCSight can automatically create backups on a schedule and store them in a directory.

### Setup

1. Go to **Settings** > **Data and storage**
2. Enable **Automatic Backups**
3. Click **Browse** to select a backup directory (default: `/backup`)
4. Choose an interval: **Daily** (every 24h) or **Weekly** (every 168h)
5. Set **Retention**: how many backup files to keep (default: 5, older ones are deleted automatically)
6. Save

### Docker Volume

For scheduled backups to persist, mount a volume to `/backup`:

```yaml
services:
  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    ports:
      - "8765:8765"
    volumes:
      - docsight_data:/data
      - docsight_backup:/backup

volumes:
  docsight_data:
  docsight_backup:
```

Or use a host bind mount if you want direct filesystem access:

```yaml
    volumes:
      - docsight_data:/data
      - /path/to/backups:/backup
```

### Trigger Manually

Click **Backup Now** in the Settings backup section to immediately create a backup in the configured directory (without waiting for the next scheduled run).

### Backup Files

Backups are named `docsight_backup_YYYY-MM-DD_HHMMSS.tar.gz` and appear in the backup list in Settings. You can delete individual backups from there.

When two backups are saved in the same second, the later one gets the first free suffix, such as `docsight_backup_YYYY-MM-DD_HHMMSS_0001.tar.gz`. Saving does not need hard-link support on the backup storage.

After each successful save, the retention setting keeps the newest files by modification time and deletes the rest; files with the same time are ordered by name, descending. A deleted filename can be used again.

## Restore from Backup

### During Setup (Fresh Instance)

When you open DOCSight for the first time (or after removing the data volume), you first set an admin password (see [First-Time Setup](Installation#step-3-first-time-setup)). Restoring a backup always requires this sign-in. The first-run page then offers:

1. **Connect your modem** -- start fresh with the setup wizard
2. The demo -- explore a populated local demo instead (see [Demo Mode](Features-Demo-Mode))
3. **Restore from backup** -- upload a `.tar.gz` backup file

Choosing restore:

1. Select your backup `.tar.gz` file
2. DOCSight validates the archive and shows metadata (creation date, version, table row counts)
3. Click **Restore**
4. If the backup contains a complete configuration, DOCSight redirects to the dashboard. The backup also restores its admin password, so sign in with that one; if the backup comes from an installation without a password, DOCSight asks you to set one again
5. If the backup has no configuration (e.g., from demo mode), the setup wizard continues so you can configure your modem

A restore keeps the API tokens of the running installation instead of the ones in the backup, so a revoked token cannot come back. On a fresh instance that means: create new API tokens for your integrations after the restore.

### On an Existing Instance

Open **Settings** → **Backup** → **Restore Backup**:

1. Select your backup `.tar.gz` file
2. DOCSight validates the archive and shows its version, creation date and table row counts
3. Click **Restore** and confirm. The backup replaces the current data and settings, including the admin password, so sign in with the backup's password afterwards
4. DOCSight opens the dashboard; if the backup has no configuration, it continues with the setup wizard

Download a backup of the current state first if you might want it back. As during setup, the API tokens of the running installation are kept.

## Backup Settings

The backup module uses these configuration keys in Settings:

| Key | Default | Description |
|---|---|---|
| `backup_enabled` | `false` | Enable scheduled automatic backups |
| `backup_path` | `/backup` | Directory for scheduled backups |
| `backup_interval_hours` | `24` | Backup interval in hours (24 = daily, 168 = weekly) |
| `backup_retention` | `5` | Number of backup files to keep |

These are exposed through the Settings UI in the Backup section.

## How It Works

### Atomic Database Copy

DOCSight uses SQLite's `VACUUM INTO` command to create the database copy. This produces a fully consistent snapshot of the database without requiring any locks or downtime. The copy is independent of WAL (Write-Ahead Logging) state.

### Demo Data Exclusion

DOCSight removes demo-seeded rows from the current set of known demo-populated monitoring tables before the database copy is archived. This keeps demo backups smaller and avoids shipping large amounts of generated example data. User-created entries are preserved.

### Restore Validation

Before the preview and before anything is replaced, DOCSight checks the whole archive:

- Besides `backup_meta.json`, it must contain at least one supported regular file from [What Gets Backed Up](#what-gets-backed-up). Metadata, links, and unrelated entries alone do not count.
- Each supported file must contain data. A database whose tables are empty is still valid.
- `config.json` must be a UTF-8 JSON object, and `.config_key` must be a valid Fernet key; whitespace around the key is ignored.
- A configuration or a key can be restored on its own.

If validation fails, the existing files stay unchanged. If copying fails during the restore, files restored before the error stay restored.

### Size Limits

A backup may be at most 500 MiB compressed and 2 GiB uncompressed, counting the full tar stream including headers and padding. These limits apply to downloads, **Backup Now**, scheduled backups, and restores.

When a new backup exceeds either limit, the download or **Backup Now** reports *Backup exceeds maximum allowed size* and nothing is saved. Existing backups are kept. The DOCSight log says which limit was exceeded; check it for failed scheduled backups as well.

### Forward Compatibility

Each backup includes a `format_version` in its metadata. When restoring a backup from a newer DOCSight version:

- DOCSight logs a warning but attempts the restore anyway
- New database tables that DOCSight doesn't know about remain harmlessly in the database
- Missing columns are added automatically on startup via schema migration

### Security

- In Docker and server installs, the backup directory must lie within `/backup`, `/data` or the data directory, and the directory browser only navigates there. A backup path set elsewhere, for example by editing the config by hand, is refused with *Path not allowed or not a directory*
- In the [Windows Desktop Preview](Windows-Desktop-Preview), the backup path can be typed, and the directory browser opens any folder on a local drive of this computer. Network paths such as `\\server\share` are refused, because opening them would make this computer connect and sign in to another host
- Path traversal attacks are blocked via `os.path.realpath()` checks
- Backup filenames are sanitized with `secure_filename()` before deletion, and only files listed as backups can be deleted
- Archive members are validated against a whitelist of expected filenames

## Troubleshooting

### "Permission denied" when saving scheduled backups

The `/backup` directory must be writable by the DOCSight process (runs as `appuser`, UID 1000). DOCSight's entrypoint automatically adjusts ownership of `/backup` on startup. If you use a host bind mount, ensure the directory is writable:

```bash
chmod 777 /path/to/backups
# or
chown 1000:1000 /path/to/backups
```

### Backup file is very small

If the backup is only a few KB, the database may be empty or contain only demo data (which is excluded). Check that DOCSight has been running and collecting real data.

### "Invalid backup file" or "Invalid or damaged backup file" during restore

- Make sure you're uploading the `.tar.gz` file directly, not a renamed or re-compressed version
- The file must contain `backup_meta.json` with the correct magic value and at least one supported file with data (see [Restore Validation](#restore-validation))
- Corrupt downloads can cause this -- try downloading the backup again
- The DOCSight log shows the exact reason (for example `docker logs docsight`)

### "Modem driver '…' is not installed or unavailable" after a move

After a restore on another instance, the configuration can point to a [community driver](Modules#driver-modules) that is missing there, disabled, or could not be loaded. The polling message names the configured driver ID. Check the matching module under **Settings > Extensions**, install or enable it manually if needed, and restart DOCSight. DOCSight does not install drivers automatically.

### "Restore failed. See the DOCSight log for details."

Restoring failed for a reason outside the backup file itself, for example missing write permissions on the data folder. The DOCSight log contains the full error.
