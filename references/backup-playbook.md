# Backup playbook (before unlock / wipe)

**Will be erased:** internal storage, all apps/data, SMS, call log, non-synced contacts, possibly eSIM, all settings. SD card is safe — remove it anyway.

## 1) Copy internal storage to the PC
- Enable USB debugging, connect, unlock phone, accept "Allow USB debugging".
- Copy phone → Internal storage → all folders to the PC (Windows Explorer), or `adb pull /sdcard "<PC folder>"` for a full copy (slow).
- `Android/data` is usually inaccessible on newer Android — expected; app data comes from app-specific backups.
- Check free disk space first. Verify: compare file counts/sizes per folder; open a few random files from each media folder.

## 2) App-specific backups
- **Contacts:** Contacts app → Export to .vcf (and/or rely on Google Contacts; export once anyway). List which accounts are on the phone.
- **SMS / call log:** export with a dedicated exporter if wanted; otherwise note they won't survive.
- **WhatsApp:** chat backup (Google Drive or local) **then** copy the whole `Android/media/com.whatsapp/WhatsApp` folder (`Databases/msgstore*.db.crypt14` + `Media`). Confirm the newest `msgstore.db.crypt14` exists and its size. Restore after flashing: install official WhatsApp → verify number → "Restore from backup".
- **Photos/videos:** DCIM/Pictures/Download — inside the storage copy; verify.
- **Notes/tasks:** Obsidian vault or exported files.
- **Authenticators** (Google Authenticator, Aegis, Authy, Okta): export if the app allows an encrypted backup; otherwise re-enroll before wiping. Save recovery codes first.
- **Browsers:** turn on sync or export bookmarks/passwords.
- **Call recordings, documents:** inside the storage copy (check app folders).
- **App list:** `adb shell pm list packages -3 > apps.txt`.
- **Banking/government apps:** expect to re-register/re-login; note their recovery methods.

## 3) If already rooted
- Full app+data backup with Swift Backup / Neo Backup, stored on the PC.
- EFS/modem/baseband backup only with a documented device procedure (IMEI loss risk); keep on PC.
- List Magisk modules.

## 4) Verify & keep safe
- Backups in two places (PC + external/cloud), never only on the phone.
- Backup size > 0, files open; then state **"backup verified"** before unlock.

## 5) Restore after flashing
- Copy storage back (MTP or `adb push --sync`; `--sync` deletes remote files missing locally — only push into the right folder).
- Install apps (Play Store / APKs from backup), re-sign in, import contacts .vcf if needed.
- **WhatsApp:** install official (Play Store) → open → verify number → Restore (local `msgstore.db.crypt14`) → media restores in background. If WhatsApp must be reinstalled: uninstalling deletes `Android/media/com.whatsapp` → re-push the folder after install and before first open (app stopped).
- Gallery scan: reboot or media rescan; verify image counts; check free space.
- Report what was restored and what wasn't.
