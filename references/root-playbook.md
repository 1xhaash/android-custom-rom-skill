# Root playbook

Prereq: bootloader unlocked (stock ROM booted for root-only, custom ROM booted otherwise).

## Root-only (stock ROM) — verify requirements first
Before promising root, confirm:
- **Bootloader:** already unlocked, or the OEM allows unlocking for this exact model/region (tool + wait time, e.g. Xiaomi 168 h). If it can't be unlocked (Huawei/Honor, some carrier models) → root isn't possible; tell the user and stop.
- **Solution supported:** Magisk works on this Android version (needs matching stock `boot.img`); KernelSU/APatch only if a compatible kernel/boot image exists for this device+firmware. Check the device's XDA/community thread.
- **Matching stock firmware / `boot.img` obtainable** — the patched boot must match the exact installed build, and stock boot is also the way back.
- **PC + adb/fastboot + USB drivers**, USB cable, phone charged (>50%).
- **Backup** (unlock wipes everything) + rollback: stock `boot.img` to re-flash if bootloop/OTA.
If all good: unlock (if needed) → skip the ROM phase → patch boot → `fastboot flash boot` → reboot → verify root → restore data.

## Magisk (most common)
1. Download the **official Magisk app** (GitHub: topjohnwu/Magisk releases) — no mirrors.
2. Get the ROM's `boot.img` (inside the ROM zip; for `payload.bin` use payload-dumper-go). Must match the installed ROM build.
3. Magisk app → Install → "Select and Patch a File" → pick `boot.img` → outputs `magisk_patched-*.img`.
4. `adb reboot bootloader` → `fastboot flash boot magisk_patched-*.img` → `fastboot reboot`.
5. Open Magisk → setup completes; verify: `adb shell su -v`.
6. Keep the stock `boot.img` to unroot (`fastboot flash boot boot.img`).
7. Zygisk on if a module needs it. Install modules only from official sources; reboot when needed.
8. Bootloop: Magisk safe mode (volume key at boot) or flash stock boot.

## Alternatives
- KernelSU / KernelSU Next / APatch — only if a compatible kernel/boot image exists for this device+ROM; same idea (patched boot).

## After root
- Grant root only to trusted apps. Don't blanket-approve.
- **Play Integrity/banking:** root usually breaks Device/Strong verdicts; hiding (Play Integrity Fix, Tricky Store, etc.) exists but is a cat-and-mouse game and can fail anytime — only if the user accepts.
- ROM updates overwrite root → re-patch boot.img after each update (or "install to inactive slot" when the ROM supports it).
- Avoid "optimizer/booster" modules — no benefit, cause freezes, can be malicious.
