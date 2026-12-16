# Question flow (Phase 0)

- **At most 3 questions per message.** One decision per question; multiple-choice when possible.
- Always mark your recommendation and why (one line).
- **Never silently assume.** Vague reply ("continue", "ok", "كمل") → re-ask only the missing decision question with your recommended default and ask them to confirm.

## Round 1 — decisions (before research)
**Q1. What result do you want?** (adapt options to the Phase -1 state)
- Unmodified phone: (a) custom ROM, (b) root only, (c) both.
- Already modified phone: (a) keep as is, (b) update to the newest build of the same ROM, (c) switch / clean-flash another ROM, (d) re-root only, (e) back to stock.
- Root is always optional — never assume it.
- Recommend one based on the state (e.g. EOL branch → update).

**Q2. If a ROM is involved — what matters most?**
(A) lighter / faster / stable daily driver · (B) newest Android · (C) most features / customization.
Pick one (optionally rank). Unsure → A.

**Q3. Data** — only if both paths exist:
"Keep data if the update allows it, or is a clean wipe + restore OK?"
(also covers OK with full wipe + bootloader unlock if not unlocked; mention OEM waits: Xiaomi ~168h, Samsung Knox trips permanently.)

## Round 2 — only what's still needed (one short message)
- Confirm detected device/codename; if not detected: exact model (Settings → About phone), current Android/ROM, region/variant, latest OEM updates?
- PC + USB cable + ever used ADB/fastboot? Is this your daily phone?
- What data matters most (WhatsApp, photos, contacts…) and where backups can go (PC / external / cloud)?
- Google apps wanted, or de-Googled ROM? Any ROM preference? (ROM path only)
- Root reason (ad-block, backup, call recording, automation…) — warn: unlocked bootloader/root may break banking apps, Google Wallet, some games, some messaging apps.

## After the research — ROM choice (Phase 1)
If 2+ ROMs are viable: show the comparison table (`references/rom-comparison.md`) — features, pros, cons/known bugs, status, GApps — mark your recommendation ⭐, and ask **"Which one? Reply with the number (or ask for details about any)."**
- Wants details on one → answer briefly, then ask again.
- Unsure → recommend one + yes/no.
- Only after the user chooses → build the Phase 2 plan for that ROM.

## "I don't know / unsure" handling
- Give a concrete recommendation + a yes/no question. Example: "مش متأكد؟ أنصح بـ LineageOS الرسمي (أخف وأثبت). نمشي بيه؟"
- Don't dump all options again; two choices max when the user is unsure.
