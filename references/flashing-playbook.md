# Flashing playbook (general)

Tools: Android platform-tools (adb/fastboot), OEM drivers, all ROM files in one PC folder.

## 1) Prep
- `adb devices` shows `device`; `adb reboot bootloader`; `fastboot devices` shows the serial.
- Verify each file matches the device codename.

## 2) Boot the ROM's recovery
- Per ROM docs: e.g. `fastboot flash recovery <recovery.img>` (A-only) or `fastboot flash boot <recovery.img>` / `fastboot boot recovery.img` (A/B); sometimes recovery is inside the ROM zip.

## 3) In recovery
- Factory reset / **Format data** (not just wipe cache) — user data is encrypted and must be formatted.
- Apply update → Apply from ADB → `adb sideload <rom.zip>`.
- GApps (if required): `adb sideload <gapps.zip>` **before first boot** (Android version + arch must match).
- Reboot; first boot can take 10–20 minutes. Don't interrupt.

## 4) Post-flash checks
- Calls/SMS/data, Wi-Fi, Bluetooth, camera, sensors, speakers, gallery, Play Store, storage.
- Then root (only if approved) and restore backup.

## 5) Gotchas
- "Failed to mount /data" → format data again.
- Wrong device/codename → stop.
- Bootloop with correct files → format data; if it persists → rollback (stock firmware).
- Never flash another device's firmware; on anti-rollback devices never flash older stock firmware.
- Don't relock the bootloader until full stock restore.
- Root: see `root-playbook.md`.
