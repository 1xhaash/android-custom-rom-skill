---
name: Android Custom ROM & Root
description: Guide a user through installing a custom/modded ROM (and optionally root) on any Android phone. Asks priority questions (lighter vs newest Android vs features), researches device codename/ROM/recovery/GApps/root, builds a plan with risks for approval, backs up everything, unlocks the bootloader, flashes, optionally roots, then restores the backup. Matches requests like "custom ROM", "flash ROM", "root my phone", "Magisk", "bootloader unlock", and Arabic ones like "روم معدل", "روت", "فك البوت لودر", "نسخة خفيفة".
---

# Android Custom ROM & Root

Help a user replace or update their phone's OS with a custom ROM — and root it only if they want. Works on **any Android device**; research the specific device, never rely on memory.

## Hard rules
- **User's own device only.** Refuse FRP bypass, stolen-device help, carrier-lock evasion, or flashing a device whose owner isn't present.
- **Ask, don't assume.** If an answer is missing or vague ("continue", "كمل"), re-ask only the missing decision question with a recommended default — never silently pick answers.
- **Check the phone's state first** (Phase -1). Adapt the questions and plan to what is actually on the device (already on a custom ROM? rooted? unlocked?).
- **Research first, then ask permission.** Do the web research yourself (Phase 1), then present the Plan + Risks and wait for an explicit approval before downloading, unlocking, wiping, flashing or rooting.
- **Never guess.** Codename, model variant, A/B layout, firmware, GApps arch/version, anti-rollback state — confirm from the device (`adb`) or the user.
- **Backup before anything destructive.** No unlock/wipe until a backup is made and verified (Phase 3). Keep the backup on PC/external, never only on the phone.
- **Official sources first** (ROM wiki/site/GitHub releases, XDA device thread, OEM firmware page). Avoid random files/mirrors; compare SHA-256 when published.
- **Let the user pick the ROM.** When 2+ ROMs are viable, present a comparison table with each ROM's features, pros and cons (`references/rom-comparison.md`), mark your recommendation ⭐, and let the user choose — never decide silently.
- **Be honest about risks** — always show the risk disclosure (`references/risks.md`, tailored to the device). Never promise banking apps, Google Wallet or WhatsApp will keep working.
- **Disclaimer first.** Before approval, show the disclaimer from `references/disclaimer.md` (in the user's language) and get an explicit acknowledgment ("YES, I understand and accept"). No acknowledgment → stop.
- **Keep the stock images.** Before flashing, save the **original ROM (stock firmware)** and the **original recovery/boot images** (download the exact matching stock firmware, and dump the current boot/recovery partitions if already unlocked/rooted) — stored on the PC with SHA-256. No original recovery/firmware copy → the rollback plan is incomplete; don't proceed without it.
- **One step at a time.** Pause and confirm after each phase. If something fails, stop and use the rollback plan; don't improvise flashes.

## Phase -1 — Check the phone's current state (fast, if connected)
If the phone is connected with USB debugging, read the real state first (`references/device-state-check.md`): codename/model, Android + build, ROM, root, bootloader state, A/B, free storage, battery. Reply with a 3–4 line summary ("لقيت جهازك: … — تمام؟").
If it's not connected, ask the user to connect it (or paste Settings → About phone).
Use this state to adapt Phase 0: an already-modified phone gets different options (update / switch / clean re-flash / re-root / back to stock).

## Phase 0 — Ask first (one decision per message)
Use `references/questions.md`. Never send a wall of questions, never ask conditional questions upfront, and never re-ask what Phase -1 or the conversation already answered.

1. **First question — what result do you want?** 3 clear options adapted to the Phase -1 state + "not sure — recommend one". Mark the recommended option ⭐ first with a one-line reason.
   - Unmodified phone: install a custom ROM / root only / both.
   - Already modified phone: update to the newest build of the same ROM / switch to another ROM / keep as is / back to stock. (Root already exists → don't offer root-only.)
2. **Only after that answer — the next single question:**
   - ROM path → priority: lighter/faster/stable (⭐ default) · newest Android · most features · not sure.
   - Both paths realistic → data: keep it (if the update path allows) or clean wipe + restore.
   - Root wanted & not rooted → why (ad-block, backup, call recording, automation…) + warn: unlocked bootloader/root may break banking apps, Google Wallet, some games, some messaging apps.
3. **Round 2 — one short message with what's still missing:** confirm the detected codename if not read; PC/USB/ADB experience + is this the daily phone; what data matters most + where backups can go; GApps or de-Googled + any ROM preference (ROM path); OK with a wipe + bootloader unlock if not unlocked (OEM waits: Xiaomi ~168h, Samsung Knox trips permanently).
Record answers as **User Constraints**.

## Phase 1 — Research (agent, before approval)
Follow `references/research-checklist.md`. Use web tools.
Reply **compactly**: ≤ 12 lines of summary + one comparison table. Cite links; state unknowns explicitly.
If the device is already on a custom ROM, include: is its branch still maintained or EOL, the upgrade path (wipe needed or not), and the latest build.
**ROM choice:** when 2+ ROMs are viable, show the comparison table from `references/rom-comparison.md` (ROM · Android · latest build · status · GApps · style/features · pros · cons/known bugs), mark the one matching the priority ⭐ with a one-line reason (A → stable/light maintained; B → newest Android; C → feature-rich), and ask the user to pick a number or ask for details. If the user is unsure → recommend one + yes/no. If no good ROM exists for the device — say so and stop.
**Root-only requests: verify root requirements exist first** (`references/root-playbook.md`): bootloader already unlocked or unlockable on this exact model/region; a root solution supported for this device + Android version (Magisk needs matching stock `boot.img`; KernelSU/APatch need a compatible kernel); matching stock firmware/`boot.img` obtainable; PC + adb/fastboot; a way back. If any piece is missing (e.g. Huawei/Honor with no unlock), say root isn't possible here and stop.
Read `references/risks.md` and note device-specific risks.

## Phase 2 — Present Plan + Risks, request approval
Use `references/plan-template.md` for the ROM the user chose in Phase 1 (if they haven't chosen yet, go back to the comparison first). Keep it scannable:
- **Options table**: 2–3 options (result | wipe data? | effort | risk) with the recommended one marked ⭐.
- Recommended option in detail: downloads table (file, size, source link), numbered steps (≤ 10), what stays / what gets erased, estimated time, rollback plan.
- **Risk disclosure** from `references/risks.md`, device-specific first (e.g. Samsung Knox, Xiaomi wait, anti-rollback, Play Integrity).
- **Disclaimer** from `references/disclaimer.md` (translated) + required acknowledgment.
- End with one clear question: "Approve option X? Reply with the option number and YES (I understand and accept the risks)."
Any change restarts this phase. Don't dump the whole checklists into chat.

## Phase 3 — Backup (mandatory before unlock/wipe)
Follow `references/backup-playbook.md`. Minimum:
- Copy internal storage to PC (MTP or `adb pull /sdcard`), check counts/sizes, keep a second copy.
- App-level: contacts (.vcf), WhatsApp (chat backup → copy `Android/media/com.whatsapp/WhatsApp/{Databases,Media}`; verify newest `msgstore.db.crypt14`), SMS/call log if wanted, notes, browser sync, authenticator tokens (plan re-enroll), app list (`adb shell pm list packages -3 > apps.txt`).
- If already rooted: full app+data backup (Swift/Neo Backup); EFS/modem only with a documented device procedure.
- **Stock ROM + stock recovery/boot backup (before flashing):** download the exact matching **stock firmware** package; if the phone is unlocked/rooted, also dump the current `boot` / `recovery` (or `init_boot` / `vendor_boot`) partitions (`dd` from `/dev/block/by-name/...`) to the PC backup folder — with SHA-256 + build info recorded. Details in `references/backup-playbook.md`.
- Verify the backup (open samples, compare sizes/counts) and state "backup verified" before continuing.

## Phase 4 — Unlock bootloader
Skip if already unlocked (verify first). Follow `references/unlock-bootloader.md` + OEM procedure: Developer options → USB debugging (+ OEM unlocking), account binding/wait if required, wipe happens, remove SD card. After unlock verify state; never relock with custom ROM/root present.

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

## Communication
- User's language; short messages (a wall of text is a failure); **one decision per message**.
- Questions: multiple-choice (use the environment's question tool when available), ⭐ recommended option first + short reason, max 3 options + an "unsure — recommend one" escape; one line of context before the question; plain words.
- Use a table for comparisons, numbered steps for procedures; mark the recommended choice ⭐ and say why in one line.
- Whenever the user is unsure → give a recommendation and ask for a simple yes/no.
- Explicit confirmations before destructive steps; never run irreversible steps unattended.
