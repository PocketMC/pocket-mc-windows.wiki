# Backups, Cloud Sync & Safe Restore

Backups in PocketMC are designed to protect your worlds and server configurations from corruption, accidental deletions, or failed updates.

---

## 🔒 Locked-File Tolerant Backup Engine

Traditional backup utilities fail or crash when attempting to copy Minecraft world files while the server is running because files like `session.lock` or active chunk region files are locked by the Java process.

PocketMC's custom backup engine:
1. **Flushes World State First**: Sends an RCON `save-all` sync command (or console fallback) to ensure world chunks are committed to disk.
2. **Skips Ephemeral Process Locks**: Safely isolates and skips transient lockfiles (`session.lock`) without aborting the backup.
3. **SHA-256 Checksum Calculation**: Calculates a cryptographic checksum for each created backup archive and writes rich metadata into `backup-manifest.json` (trigger type, timestamp, server type, Minecraft version, and size deltas).

---

## ⏱️ Backup Types & Schedules

- **Manual Backups**: Triggered with one click from the Dashboard or Backups tab.
- **Scheduled Backups**: Set hourly, daily, or custom cron intervals.
- **Automated Retention Pruning**: Configure PocketMC to keep only the last *N* backups or prune backups older than *X* days to save local disk space.
- **Pre-Update Snapshots**: Automatically created before running Minecraft version updates or applying major mod changes.

---

## ☁️ Cloud Backup Providers

PocketMC supports seamless off-site replication to major cloud storage providers:

| Provider | Authentication Flow | Storage & Features |
|---|---|---|
| **Google Drive** | Secure OAuth Proxy (with resilient fallback endpoints) | Dedicated `PocketMC Backups` folder in your personal Google Drive. |
| **Dropbox** | PKCE Public OAuth Flow | Direct sync with DPAPI token encryption. |
| **OneDrive** | Microsoft Graph OAuth Flow | Direct sync with DPAPI token encryption. |

> [!NOTE]
> **Token Security**: All OAuth tokens and refresh credentials stored locally on your machine are encrypted using Windows Data Protection API (**DPAPI**).

---

## 🛡️ Safe Restore Pipeline

Restoring a world backup is a critical operation. PocketMC implements a multi-stage restore pipeline:

1. **Server Offline Guard**: Restores are strictly blocked if the target server is running to prevent catastrophic race conditions.
2. **Current State Snapshot**: PocketMC creates a safety snapshot of the existing world folder before overwriting it.
3. **Integrity Validation**: Verifies the backup archive's SHA-256 hash and validates ZIP structure.
4. **Staging & Extraction**: Extracts files into an isolated staging directory, verifying that no path escapes the instance folder.
5. **Atomic Promotion & Rollback**: Moves restored files into place. If any failure occurs, the safety snapshot is immediately rolled back.
