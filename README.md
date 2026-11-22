# Net Worth Tracker 2.1

Updated offline-first Net Worth Tracker with a soft Liquid Glass interface, The Vault app icon, Settings, appearance preferences, privacy masking, PIN access gate, backup/restore, and improved readable notifications.

## Deploy
Upload all files in this folder to the repository root, replacing the existing files, then commit. Keep the repository root structure unchanged.

## Data compatibility
The existing financial data key `networth_tracker_data_v1` is preserved. Settings use a separate key, `networth_tracker_settings_v1`, and are included in version 2 JSON backups. Bank Quick Update continues to use the same financial data key and now reads the shared appearance/privacy settings and PIN gate.

## Security note
The PIN gate is a local access deterrent, not encryption. Financial data remains in browser localStorage and can be accessed by someone with developer tools or direct browser storage access. Biometric registration is available only on supported HTTPS browsers/devices. The biometric setting is a device capability setup, not a replacement for the PIN fallback.

## Backup
Export a JSON backup before deployment or restoring data. Restore replaces the current tracker dataset after confirmation and saves a pre-restore safety copy in localStorage.
