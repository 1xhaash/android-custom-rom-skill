# Android Custom ROM & Root — Agent Skill

An English OpenCode / Agent-Skills package that walks an AI agent through helping a user install a custom ROM (and optionally root) on **any Android phone** — safely.

## Files
```
SKILL.md                          main workflow (phases + hard rules)
references/research-checklist.md  what the agent researches per device
references/disclaimer.md           disclaimer + required user acknowledgment
references/risks.md               honest risk disclosure to show the user
references/backup-playbook.md     full backup + original ROM/recovery backup + restore
references/unlock-bootloader.md   OEM bootloader-unlock notes
references/flashing-playbook.md   generic flash steps + pre-flight + troubleshooting
references/root-playbook.md       Magisk / KernelSU / APatch + root-only requirements
```

## Workflow at a glance
1. **Ask first** — what to do (custom ROM / root only / both), priority (lighter vs newest Android vs features), phone model, PC/tools, what data matters. Root is optional; root-only requests get a requirements check (unlockable bootloader, supported solution, matching boot.img, tools) before any plan.
2. **Research** — codename, ROMs, recovery, GApps, root method, unlock method, stock firmware, anti-rollback, known bugs.
3. **Plan + Risks → approval** — everything to download/do, what gets wiped, risks, rollback; wait for explicit yes.
4. **Backup (mandatory)** — internal storage + WhatsApp + contacts + app list + authenticator plan; verify the backup.
5. **Unlock bootloader** → **download & verify** → **flash ROM** → **root (optional)** → **restore & verify**.
6. **Rollback/unbrick** kept ready the whole time.

## Install
Copy the folder to one of:
- OpenCode: `~/.config/opencode/skills/android-custom-rom/`
- Generic agents: `~/.agents/skills/android-custom-rom/`

## License
MIT
