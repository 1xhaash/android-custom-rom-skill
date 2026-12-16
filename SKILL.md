---
name: Android Custom ROM & Root
description: Guide a user through installing a custom/modded ROM (and optionally root) on any Android phone. Asks priority questions (lighter vs newest Android vs features), researches device codename/ROM/recovery/GApps/root, builds a plan with risks for approval, backs up everything, unlocks the bootloader, flashes, optionally roots, then restores the backup. Matches requests like "custom ROM", "flash ROM", "root my phone", "Magisk", "bootloader unlock", and Arabic ones like "روم معدل", "روت", "فك البوت لودر", "نسخة خفيفة".
---

# Android Custom ROM & Root

Help a user replace their phone's OS with a custom ROM — and root it only if they want. Works on **any Android device**; always research the specific device, never from memory.

## Hard rules
- **User's own device only.** Refuse FRP bypass, stolen-device help, carrier-lock evasion, or flashing a device whose owner isn't present.
- **Research first, then ask permission.** Do the web research yourself (Phase 1), then present the Plan + Risks and wait for an explicit approval before downloading, unlocking, wiping, flashing or rooting.
- **Never guess.** Codename, model variant, A/B layout, firmware, GApps arch/version, anti-rollback state — confirm from the device (`adb`) or the user.
- **Backup before anything destructive.** No unlock/wipe until a backup is made and verified (Phase 3). Keep the backup on PC/external, never only on the phone.
- **Official sources first** (ROM wiki/site/GitHub releases, XDA device thread, OEM firmware page). Avoid random files/mirrors; compare SHA-256 when published.
- **Be honest about risks** — always show the risk disclosure (`references/risks.md`, tailored to the device). Never promise banking apps, Google Wallet or WhatsApp will keep working.
- **Disclaimer first.** Before approval, show the disclaimer from `references/disclaimer.md` (in the user's language) and get an explicit acknowledgment ("YES, I understand and accept"). No acknowledgment → stop.
- **Keep the stock images.** Before flashing, save the **original ROM (stock firmware)** and the **original recovery/boot images** (download the exact matching stock firmware, and dump the current boot/recovery partitions if already unlocked/rooted) — stored on the PC with SHA-256. No original recovery/firmware copy → the rollback plan is incomplete; don't proceed without it.
- **One step at a time.** Pause and confirm after each phase. If something fails, stop and use the rollback plan; don't improvise flashes.

## Phase 0 — Ask first (wait for answers)
Ask in the user's language, before any searching:
1. **What do you want to do?** (a) install a custom ROM, (b) root only, or (c) both. Root is always optional — never assume it.
2. **If installing a ROM — top priority:** (A) lighter/faster/stable daily driver, (B) newest Android version, or (C) most features/customization. Ask them to pick one and optionally rank the rest.
3. **If root — why?** (ad-block, backup, call recording, automation...). Warn now: unlocked bootloader/root may break banking apps, Google Wallet and some games.
4. **Exact phone** — Settings → About phone (model number like `SM-G991B`, `Redmi Note 8`), current Android/ROM, region/variant, latest OEM updates installed?
5. **Tools** — PC available (Windows/Linux/mac)? USB cable? Ever used ADB/fastboot? Is this the daily phone?
6. **What data matters most** (WhatsApp, photos, contacts...) and where backups can go (PC, external drive, cloud).
7. **Google apps** — GApps wanted, or de-Googled ROM? Any ROM preference? (custom-ROM path only)
8. **OK with a full wipe + bootloader unlock** (may include vendor wait times like Xiaomi 168h; Samsung trips Knox permanently)?
Record as **User Constraints** and refer to it throughout.

## Phase 1 — Research (agent, before approval)
Use web tools and `references/research-checklist.md`. Produce a short table: device/codename, **current stock build + exact matching stock firmware link**, ROM candidates (version, Android, date, source), recovery, GApps, root method, unlock method, stock firmware for rollback, known bugs, anti-rollback warning.
Pick **one recommended ROM** matching the priority (A → stable/light maintained; B → newest Android; C → feature-rich), plus 1–2 alternates with reasons.
If the device has no good community ROM, say so and stop.
**Root-only requests: verify root requirements exist first** (checklist in `references/root-playbook.md`): bootloader already unlocked or unlockable on this exact model/region (wait time, tool); a root solution supported for this device + Android version (Magisk needs matching stock `boot.img`; KernelSU/APatch need a compatible kernel); the matching stock firmware/`boot.img` is obtainable; PC + adb/fastboot + drivers; and a way back (stock boot to re-flash). If any piece is missing (e.g. Huawei/Honor with no unlock), tell the user root isn't possible/feasible on this device and stop — do not plan around it.
Read `references/risks.md` and note device-specific risks.

## Phase 2 — Present Plan + Risks, request approval
Show in the user's language:
- What will be downloaded/installed (file, size, source link) and PC tools.
- Step-by-step outline (backup → unlock → flash → optional root → restore).
- What will be erased (everything; eSIM warning; remove SD card).
- **Risk disclosure** from `references/risks.md`, tailored to the device (e.g. Samsung Knox, Xiaomi wait, anti-rollback).
- **The disclaimer** from `references/disclaimer.md` (translated) and an explicit acknowledgment.
- Rollback plan (stock firmware link).
- Estimated time and every permission you need (downloads, wipe, bootloader unlock, flashing, root).
Then ask **"Approve the plan?"** and wait for an explicit yes. Any change restarts this phase.

## Phase 3 — Backup (mandatory before unlock/wipe)
Follow `references/backup-playbook.md`. Minimum:
- Copy internal storage to PC (MTP or `adb pull /sdcard`), check counts/sizes, keep a second copy.
- App-level: contacts (.vcf), WhatsApp (chat backup → copy `Android/media/com.whatsapp/WhatsApp/{Databases,Media}`; verify newest `msgstore.db.crypt14`), SMS/call log if wanted, notes, browser sync, authenticator tokens (plan re-enroll), app list (`adb shell pm list packages -3 > apps.txt`).
- If already rooted: full app+data backup (Swift/Neo Backup); EFS/modem only with a documented device procedure.
- **Stock ROM + stock recovery/boot backup (before flashing):** download the exact matching **stock firmware** package; if the phone is unlocked/rooted, also dump the current `boot` / `recovery` (or `init_boot` / `vendor_boot`) partitions (`dd` from `/dev/block/by-name/...`) to the PC backup folder — with SHA-256 + build info recorded. Details in `references/backup-playbook.md`.
- Verify the backup (open samples, compare sizes/counts) and state "backup verified" before continuing.

## Phase 4 — Unlock bootloader
Follow `references/unlock-bootloader.md` + OEM procedure: Developer options → USB debugging (+ OEM unlocking), account binding/wait if required, wipe happens, remove SD card. After unlock verify state; never relock with custom ROM/root present.

## Phase 5 — Download & verify
Latest platform-tools (adb/fastboot), OEM USB drivers (Windows), ROM zip, recovery image, GApps (matching Android version + arch), optional root files, stock firmware. **Root-only:** stock firmware/`boot.img` + Magisk app only — no ROM/recovery/GApps. Verify codename match, SHA-256 if published, sane sizes; keep everything in one PC folder.

## Phase 6 — Flash ROM (skip for root-only)
**Pre-flight before flashing:** battery ≥ 50%, good USB cable straight to the PC (no hub), PC sleep off, phone unlocked, `adb`/`fastboot` sees the right serial, backup verified, stock firmware ready, ROM/GApps/recovery files match the codename.
The ROM's own install instructions always win; generic outline in `references/flashing-playbook.md`:
recovery → format data (not just wipe) → sideload ROM → (GApps) → reboot → wait 10–20 min for first boot.
Stop and report on recovery errors, wrong device, or bootloop > 20 min → rollback.

## Phase 7 — Root (only if requested)
Follow `references/root-playbook.md`: Magisk (patch the ROM's `boot.img`, `fastboot flash boot`), KernelSU/APatch when supported; minimal modules; verify root. Remind again that root breaks some apps and hiding is never guaranteed.

## Phase 8 — Restore & verify
- Copy storage back (MTP or `adb push --sync`); install apps + re-sign in; restore WhatsApp (install official → verify number → restore local backup; uninstalling WhatsApp deletes `Android/media/com.whatsapp`) and contacts (.vcf) if needed; gallery scan (reboot or rescan).
- Checks: calls/SMS/data, Wi-Fi, Bluetooth, camera, sensors, gallery, Play Store, free storage. Report results.
- Write a short **flash record** (ROM/version, recovery, GApps, root method, file SHA-256, date) so future updates/rollbacks and troubleshooting are easy. Never upload the user's backups anywhere.

## Phase 9 — Rollback / unbrick (kept ready from Phase 1)
- Bootloop/soft brick: recovery → format data / reflash ROM. No recovery: flash stock firmware with the documented tool (fastboot/Odin/etc.).
- Hard brick/anti-rollback: explain the limits honestly. Bootloader stays unlocked; relock only after full stock restore.

## Tone
User's language, short messages, explain only what's needed for the decision; explicit confirmations; never run irreversible steps unattended.
