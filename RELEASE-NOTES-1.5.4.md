# Tony Ford's Swarm Surge 1.5.4

Your progress carries over: same app id and the same encrypted SS3 save. **Anything you already unlocked stays unlocked. I never re-lock anything.**

## Fixes
- The agreement (EULA) screen no longer "sling shots" when you scroll. It used to rebuild itself every 0.8 s, which snapped the text back to the top. Mouse wheel, touch and mouse-drag scrolling are all smooth now. I checked the other long screens too (About, Avatars, Skins & Trails, Codex, Settings, Stats); they hold their scroll position.

## Perks (new)
Every avatar, ship and trail now gives a real perk when equipped. Perks are capped, and they're **off in Daily, Weekly and Seed**, so those stay fair.

### Avatar perks (stronger with rarity: I common, II rare, III epic, IV legendary)
- **Drop Magnet**: pulls power-ups toward your ship (140 / 180 / 230 / 300 px).
- **Hard Hitter**: +2 / 3 / 5% damage.
- **Quick Trigger**: +2 / 3 / 5% fire rate.
- **Fleet Foot**: +3 / 4% move speed.
- **Tough Hull**: +4 / 6 / 9% max HP.
- **Fast Learner**: +3 / 5% XP.
- **Showboat**: +2 / 3% score.
- **Self Repair**: heal 0.15 / 0.25 / 0.35 / 0.5% of max HP per second.
- **Sharp Eye**: +1 / 2 / 3% crit chance.
- **Slippery**: 2 / 3 / 5% chance to dodge a hit completely.
- **Arc Zap** (epic and legendary): zaps the nearest mob every 5 s (4 s on legendary).
- **Shield Pulse** (epic and legendary): +1 shield every 30 s (24 s on legendary), up to 2.
- **BLAST WAVE** (rare, legendary only): every 16 s a shock ring pulses around your ship, pushing nearby mobs back and doing a little damage (bosses barely budge). The first one unlocks at about 1.1B lifetime score.
- **Titan** (legendary): +10% max HP, +3% damage reduction.
- **Fury** (legendary): +5% damage, +5% fire rate.
- **Little Helper** (Lil Sista): Drop Magnet (260 px) plus Self Repair.
- Nova carries a BLAST WAVE every 15 s.
- All legendary avatars also add +3% score.
- Sister, tribute and holiday avatars keep their existing bonuses.

### Ship perks
- **Classic: Balanced Core**: +3% damage, +3% fire rate.
- **Ember: Afterburner**: +5% move speed, +5% damage vs bosses.
- **Minty Star: Mint Mend**: heal 0.4% max HP per second, +5% max HP.
- **Violet Hex: Hex Shield**: +1 shield every 22 s (up to 2).
- **Ghostly: Phase Hull**: 7% chance to dodge a hit.
- **Sunstone: Solar Flare**: zaps the nearest mob every 3.5 s, +3% score.

### Trail perks
- **Sparks: Static Sparks**: the trail zaps mobs it touches.
- **Flame: Scorch Trail**: the trail burns mobs it touches.
- **Bubbles: Bubble Drag**: mobs touching the trail are slowed 35%.
- **Stardust: Stardust Pull**: Drop Magnet (200 px) plus +4% XP.
- **Rainbow: Prism Trail**: the trail hurts mobs it touches, plus +2% crit.
- **Codex Glow**: +6% XP, +3% fire rate.

Combined caps: damage 10%, fire rate 10%, speed 12%, max HP 15%, crit 5%, XP 15%, score 10%, dodge 12%, damage reduction 5%, damage vs bosses 8%, healing 0.8%/s. Magnet, zap, shield and blast effects don't stack (the best one counts).

You'll find each perk on the avatar cards, on the selected-avatar panel and in Skins & Trails.

## Harder unlocks (never re-lock)
- Avatar score thresholds are about 6x higher for the first avatars, rising to about 30x for the last. Example: the 18th avatar went from 35.9M to 306M lifetime score.
- Ships and trails now need their achievement **and** lifetime score **and** a player level (Ember 1M / Lv 10 up to Sunstone 400M / Lv 120; Flame 2M / Lv 15 up to Codex Glow 800M / Lv 140).
- Everything you'd already unlocked under 1.5.3 is recorded in your save the first time 1.5.4 runs, and it stays unlocked.

## New icons
- New icons for the 7 Combo Codex entries and the 8 power-ups, used in the Codex and for power-up drops in game (with their colored glow).

## Signing and updating (please read this)

- **Windows EXE:** unsigned. Windows SmartScreen may say "Windows protected your PC." If you downloaded it from this Releases page, choose More info → Run anyway.
- **Android APK:** this build is **debug-signed**, and it uses a **different signing key** than some older APK builds (including the 1.3.1 APK that was previously in this repository). Android will refuse to install it over those older copies. You may need to **uninstall the old app first**.

**Uninstalling wipes the save on the phone.** Before you uninstall, open the game, go to **Backup**, and use **Make save code** and/or **Export save file**. Keep that backup somewhere safe outside the app. After you install 1.5.4, open **Backup** and **Restore** / **Import** your save. Step-by-step notes are in [INSTALL-ANDROID.md](INSTALL-ANDROID.md).
