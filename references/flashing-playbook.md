# Flashing playbook (general)

Tools: Android platform-tools (adb/fastboot), OEM drivers, all ROM files in one PC folder.

## 0) Pre-flight checklist (before any flash)
- Battery ≥ 50%, good USB cable directly into the PC (no hub), PC sleep disabled.
- `adb devices` / `fastboot devices` shows the expected serial; phone unlocked; "Allow USB debugging" accepted.
- Backup verified; **original stock ROM + original recovery/boot image** saved on the PC (see backup-playbook §3.5).
- ROM/recovery/GApps files match the codename + Android version + arch; SHA-256 checked when published.
- Know the screen-lock PIN (some tools ask after unlock); remove SD card; know the Google account credentials on the device (FRP prompt after wipe).
- Read the ROM's install page once more; don't mix instructions from different ROMs.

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

## 5) Gotchas / quick troubleshooting
| Symptom | Try first |
|---|---|
| Recovery: "Failed to mount /data" | Format data again (not just wipe) |
| Sideload fails / device not found in recovery | Reinstall OEM USB driver, try another cable/port; re-enter sideload mode |
| "Can't install this package over newer build" / signature error | Wrong ROM/firmware base; flash required firmware per ROM instructions |
| Bootloop > 20 min after correct files | Boot recovery → format data; if still stuck → flash stock firmware |
| No signal / no calls after flash | Check APN/SIM; flash ROM-required firmware; search device thread known issue |
| Camera/sensors broken | Known ROM bug — check thread / update / report |
| Wrong device/codename detected | Stop, do not flash |
| Anti-rollback device + older stock firmware | Never flash it — can hard-brick |

- Never flash another device's firmware; on anti-rollback devices never flash older stock firmware.
- Don't relock the bootloader until full stock restore.
- Root: see `root-playbook.md`.
