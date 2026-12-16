# Bootloader unlock (by OEM)

## General
- Settings → About phone → tap Build number 7× → Developer options → **USB debugging** + **OEM unlocking** (if present).
- Unlocking wipes data. Remember the screen lock/PIN (some devices ask for it after unlock). Remove SD card.
- Some OEMs require account binding/waiting — start early (e.g. Xiaomi).
- After unlock: verify (`fastboot getvar unlocked`, `fastboot oem device-info`); do **not** relock while a custom ROM/root is installed (hard-brick risk).

## Common OEMs (verify per exact model)
- **Google Pixel / stock-ish (Nothing, Fairphone, Sony...):** `adb reboot bootloader` → `fastboot flashing unlock` (Sony needs a vendor-site code; Fairphone via its website) → confirm on phone screen.
- **Xiaomi / Redmi / POCO:** Mi Unlock app on PC → account binding in Mi Unlock status → wait (often 168 h) → unlock tool (wipes). Region/carrier models differ; some are locked out. Don't relock after flashing.
- **Samsung:** Developer options → OEM unlocking ON → Download mode → "Unlock bootloader" → wipes and **trips Knox permanently** (no Samsung Pay/Secure Folder). Firmware flashing via Odin/Heimdall.
- **OnePlus / OPPO / Realme:** varies by model/region; "Deep Testing"/"In-Depth Test" app (may need approval days); some newer models use serial-specific tokens.
- **Motorola:** `fastboot oem get_unlock_data` → Motorola website → code → `fastboot oem unlock <code>`.
- **Huawei / Honor:** no official unlock since 2018 — say so and stop.
- **Others:** search per model; many are dead ends.

## Notes
- First unlock wipes user data — do it before restoring any backup.
- OEM unlock erases DRM keys on some older devices (Sony camera/video features, etc.) — mention if relevant.
