# Android Custom ROM & Root — Agent Skill

An English OpenCode / Agent-Skills package that walks an AI agent through helping a user install a custom ROM (and optionally root) on **any Android phone** — safely.

## Files
```
SKILL.md                          main workflow (phases + hard rules + communication)
references/device-state-check.md  read the phone's real state first (adb) and adapt the questions
references/questions.md           the question flow (max 3 per message, no silent assumptions)
references/rom-comparison.md      ROM comparison table (features, pros/cons) + let the user choose
references/research-checklist.md  what the agent researches per device
references/plan-template.md       scannable options table + plan format for Phase 2
references/disclaimer.md          disclaimer + required user acknowledgment
references/risks.md               honest risk disclosure to show the user
references/backup-playbook.md     full backup + original ROM/recovery backup + restore
references/unlock-bootloader.md   OEM bootloader-unlock notes
references/flashing-playbook.md   generic flash steps + pre-flight + troubleshooting
references/root-playbook.md       Magisk / KernelSU / APatch + root-only requirements
```

## Workflow at a glance
0. **Check the phone's state** — read codename, current ROM/build, root, bootloader, storage, battery via adb; adapt the options (already-modified phones get update/switch/re-root/back-to-stock options).
1. **Ask first — one decision per message** — a single multiple-choice question (3 options + "unsure", ⭐ recommended first) adapted to the phone's state; then only the next relevant question (priority only after a ROM path; data only when keep/wipe both exist), then a short Round 2 for what's still missing. Never ask conditional questions upfront, never re-ask what's known, never silently assume answers.
2. **Research + ROM comparison** — codename, ROMs, recovery, GApps, root method, unlock method, stock firmware, anti-rollback, known bugs. Reply compactly (≤12 lines + one table). Show the ROM comparison (features, pros/cons, status, GApps) and let the user pick a ROM. If the current ROM is EOL, say so.
3. **Plan + Risks → approval** — options table with ⭐ recommendation, downloads, steps, wipe/keep, time, rollback, risks, disclaimer + acknowledgment; one closing question. Wait for explicit yes.
4. **Backup (mandatory)** — internal storage + WhatsApp + contacts + app list + authenticator plan + **original stock firmware & original recovery/boot images**; verify the backup.
5. **Unlock bootloader (if needed)** → **download & verify** → **flash ROM** → **root (optional)** → **restore & verify**.
6. **Rollback/unbrick** kept ready the whole time.

## Install
Copy the folder to one of:
- OpenCode: `~/.config/opencode/skills/android-custom-rom/`
- Generic agents: `~/.agents/skills/android-custom-rom/`

## License
MIT
