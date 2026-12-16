# Device state check (Phase -1)

Connect the phone (USB debugging enabled + authorized) and read the **real** state before asking questions. If it's not connected, ask the user to connect it or to paste Settings → About phone.

## Read with adb
| What | Command | Notes |
|---|---|---|
| Codename / model | `adb shell getprop ro.product.device` · `ro.product.model` · `ro.product.board` | must match the ROM's codename |
| Android / build | `adb shell getprop ro.build.version.release` · `ro.build.display.id` · `ro.build.fingerprint` | |
| ROM / fork | `adb shell getprop ro.lineage.version` ; `ro.modversion` ; `ro.build.flavor` | blank ≈ stock-ish |
| Root | `adb shell "su -v; which su"` ; `adb shell pm list packages \| grep -Ei 'topjohnwu\|kernelsu\|apatch'` | confirms Magisk/KSU/APatch |
| A/B or A-only | `adb shell getprop ro.boot.slot_suffix` | empty → A-only |
| Dynamic partitions | `adb shell getprop ro.boot.dynamic_partitions` | |
| Lock state | `adb shell getprop ro.boot.verifiedbootstate` + `ro.boot.flash.locked` | can be spoofed by modules; confirm in bootloader: `fastboot getvar unlocked` |
| Free storage | `adb shell df -h /data` | backup size + download space |
| Battery | `adb shell dumpsys battery \| grep level` | need ≥ 50% to flash |
| 3rd-party apps | `adb shell pm list packages -3` | Magisk app, recovery apps, ROM extras… |
| Magisk modules | `adb shell su -c 'ls /data/adb/modules'` | only if rooted |
| PC tools | `adb version` ; `fastboot --version` | |

## Report back (3–4 lines)
Example: "لقيت جهازك: Redmi Note 8 (ginkgo) — LineageOS 24.0، أندرويد 17، build 2026-12-09 — الروت: Magisk 31.1 — البوت لودر مفتوح — مساحة فاضية 24 GB — بطارية … — تمام؟"

Use it to adapt Phase 0:
- **Unmodified phone** → option set: fresh custom ROM / root only / both.
- **Already on a custom ROM** → options: keep as is / update to the newest build of the same ROM / switch or clean-flash another ROM / re-root / back to stock. Root-only only if not rooted yet.
- If the current ROM branch is **EOL** (no new builds), say so and include "update to the current official version" as the recommended choice.
