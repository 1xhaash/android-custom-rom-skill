# Risks — show before approval

Use these bullets (adapted to the device) when asking for approval. Be honest; never sell the idea.
Show the **disclaimer + acknowledgment** (`references/disclaimer.md`) together with these risks.

## Custom ROM
- **Data wipe** — bootloader unlock usually erases all data, internal storage, and possibly eSIM. Back up first.
- **Bootloop / brick** — wrong file, wrong codename or wrong firmware can stop the phone booting; some OEMs have **anti-rollback** (older firmware can hard-brick). Keep stock firmware + rollback plan.
- **Warranty** — usually void. **Samsung: Knox is permanently tripped** (fuse). Some vendors require unlock waiting periods (e.g. Xiaomi 168h) and may restrict regions/carrier models.
- **Less secure** — unlocked bootloader = Verified Boot warnings; physical attackers with a PC can tamper more easily.
- **Banking / Play Integrity** — many banking apps, Google Wallet, some games/streaming apps and messaging apps (WhatsApp, Snapchat...) refuse to run or block features when Play Integrity fails. Hiding is a cat-and-mouse game; never guaranteed.
- **DRM** — Widevine L1 can drop to L3 (Netflix/HD streaming lower quality).
- **Device features** — camera quality may drop without stock processing; VoLTE/VoWiFi/call recording/sensors/dual-SIM quirks; battery life may change.
- **Updates** — no OEM OTA; updates are manual, may require re-root or occasional wipe; a ROM/device can be abandoned (nightlies/betas may break things).
- **Legality/contract** — own device only; check carrier contract and local rules.

## Root (in addition)
- **Root = full control for every app you approve** — one malicious app or module can steal data, brick the device or spy on you. Only root trusted apps/modules.
- **Apps break** — banking, Google Wallet, games/anti-cheat, OTT apps; hiding root is never stable long-term.
- **OTA fails** — rooted phones usually can't install updates until unrooted/re-patched.
- **Mistakes are destructive** — wrong boot image/module → bootloop; keep the stock boot image; Magisk safe mode can help.
- **Modules** — only from official sources/threads; third-party "optimizer/booster" modules can freeze or spy on the device.
