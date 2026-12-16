# Research checklist

Record results in a table: component | chosen | version/Android | source URL | SHA-256 | size | notes.

## Device
- Codename and variants: `adb shell getprop ro.product.device` / `ro.product.board` / `ro.product.model`; confirm with the user's About phone.
- Chipset; A-only vs A/B (`adb shell getprop ro.boot.slot_suffix` — empty = A-only); dynamic partitions (`ro.boot.dynamic_partitions`); current Android.
- OEM unlock policy for this model/region: possible? wait time? tool (Mi Unlock, Odin, fastboot...)?
- Latest stock firmware version + anti-rollback level (search "DEVICE anti-rollback"). Is the phone already updated? (important on Xiaomi).
- Device-specific blockers (carrier models, Chinese/Indian variants, Knox fuse, etc.).

## ROM candidates
- Official LineageOS device wiki page; official sites/GitHub releases of crDroid, Evolution X, PixelOS, RisingOS, etc.; XDA device forum thread (read latest pages for current issues).
- Priority A (light): official signed stable builds, regular updates, minimal GApps.
- Priority B (newest): which Android version is actually available for this device.
- Priority C (features): feature-rich ROMs — list their known bugs.
- Note maintainer activity (last release date), ROM recovery, GApps requirement, firmware requirements, clean-flash notes.

## Files to locate
- **Original stock firmware** matching the phone's current build (OEM site/doc source + SHA-256) — for rollback and for the original boot/recovery images.
- ROM zip (link + checksum if published).
- Recovery image (per ROM/device; sometimes inside the zip or boot/vendor_boot/recovery).
- GApps matching Android version + device arch (`arm64` for modern phones; MindTheGapps / NikGapps) — not needed for de-Googled.
- Root: Magisk app + boot.img source; alternatives KernelSU/APatch if supported for this device/ROM.
- Stock firmware for rollback + flashing tool (fastboot / Odin / SP Flash Tool...).
- PC tools: latest Android platform-tools (adb/fastboot), OEM USB drivers (Windows).

## Compare ROMs for the user (`references/rom-comparison.md`)
For each viable candidate record: Android version, latest build date, status (maintained/EOL), GApps (built-in / separate / vanilla), style & feature level (AOSP-like / Pixel-like / heavy customisation / de-Googled), 2–3 pros, 2–3 cons/known bugs (from the thread), maintainer (team vs solo), update cadence, recovery, wipe needed vs in-place update, source link.
Keep 2–5 candidates max; mark the one matching the user's priority as recommended ⭐.

## Validate
- Sources: official ROM wiki/site/GitHub, XDA thread, OEM site. Avoid random Telegram files and "modded" ROMs with no public thread.
- SHA-256 when published; sane file sizes.
- Confirm the ROM supports the exact model variant.
- Read the ROM's install page: GApps needed? firmware required? clean flash? known issues (VoLTE, camera...).
- Flag anti-rollback risk if a stock downgrade may be involved.
