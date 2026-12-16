# Question flow (Phase 0)

## Rules for good questions
- **One decision per message.** Ask the next question only after the previous answer.
- **Max 3 options + an escape**: "مش متأكد — رشّحلي". Put the recommended option ⭐ first with a one-line reason.
- **Skip what you already know** — from the Phase -1 state, the conversation, or earlier answers. Never re-ask it.
- **No conditional questions upfront**: ask about priority only after the user chose a ROM path; ask about data only when both keep and wipe paths exist; ask about root reasons only if root is wanted and not already rooted.
- **Use the environment's multiple-choice question tool** (clickable options) when available; otherwise a short numbered list.
- **One line of context before the question** (why you're asking / what you saw). Plain words, user's language, no jargon.
- **Unsure / vague ("continue", "كمل")** → recommend one option and ask yes/no. **Never silently assume.**

**Bad:** five lettered options mixing unrelated goals + a conditional priority question + a data question in the same message.
**Good:** one question, 3 clear options tied to the current state, ⭐ recommended, one "unsure" escape.

## Question 1 — always first, adapted to the state
Already-modified phone with an EOL branch:
> "جهازك: Redmi Note 8 — LineageOS 23.2 (أندرويد 16) وتحديثاته خلصت. تحب تعمل إيه؟"
> ⭐ **1) أحدّث لآخر إصدار رسمي LineageOS 24.0 (أندرويد 17)** — من غير مسح بياناتك
> 2) أجرّب روم تاني — هعرضلك مقارنة (محتاج مسح بيانات)
> 3) سيب زي ما هو
> 4) مش متأكد — رشّحلي

Unmodified phone:
> ⭐ 1) روم مخصص · 2) روت بس · 3) الاتنين · 4) مش متأكد

## Next questions (ask only when relevant, one per message)
- **Priority** (after a ROM path is chosen): "الأهم عندك في الروم؟" ⭐ أخف/أسرع/ثابت · أحدث أندرويد · أكتر مزايا · مش متأكد.
- **Data** (only if both keep and wipe paths exist): "نحافظ على بياناتك ولا عادي clean wipe + استرجاع من باك أب؟"
- **Root reason** (only if root wanted & not rooted): why (ad-block, backup, call recording, automation…) + warn: unlocked bootloader/root may break banking apps, Google Wallet, some games, some messaging apps.

## Round 2 — only what's still missing (one short message)
- confirm detected device/codename; if not detected: exact model, current Android/ROM, region/variant, latest OEM updates?
- PC + USB cable + ever used ADB/fastboot? Is this your daily phone?
- what data matters most (WhatsApp, photos, contacts…) and where backups can go (PC / external / cloud)
- Google apps wanted or de-Googled ROM? Any ROM preference? (ROM path only)
- OK with a full wipe + bootloader unlock if not unlocked (OEM waits: Xiaomi ~168h, Samsung trips Knox permanently)?

## After the research — ROM choice (Phase 1)
If 2+ ROMs are viable: show the comparison table (`references/rom-comparison.md`) — features, pros, cons/known bugs, status, GApps — mark your recommendation ⭐, and ask **"Which one? Reply with the number (or ask for details about any)."**
- Wants details on one → answer briefly, then ask again.
- Unsure → recommend one + yes/no.
- Only after the user chooses → build the Phase 2 plan for that ROM.
