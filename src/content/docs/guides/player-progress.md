---
title: Player Progress and Playtime
description: View your operator profile, track playtime, and unlock achievements.
---

Click your operator profile in the header (the **Guy, Doom** badge, or just its avatar in a narrow window) to open your **Operator Profile**. It shows your current rank, unlocked achievement count, recent unlocks, and achievement categories with progress indicators. The footer shows your total protocol count and total playtime.

## Achievements and rank

Achievements reward activities such as creating protocols, adding mod files, importing base WADs, configuring source ports, and launching games. Open each category to see the requirements and your progress. Some achievements remain hidden until unlocked.

Rank progression runs from **Cadet** through **Marine** and **Sergeant** to **Doom Slayer**. Progression achievements grant ranks when their requirements are met; your profile badge updates to reflect your rank.

## Playtime

Launch a protocol through UAC Launch Control to track its session. The app measures elapsed time for the launched engine process and records it when that process exits. Keep the launcher open during play so it can receive the exit event.

Playtime includes time spent in menus or paused while the engine is running. Sessions launched outside UAC Launch Control are not tracked. Each protocol keeps its accumulated playtime, and the profile shows your overall total. You can also sort the games page by playtime.

## Where progress is saved

Your profile, statistics and achievements are saved locally in `~/.config/uac/playerData.json`. Per-protocol playtime is stored with its configuration under **Settings → Paths → Mod configurations** (`~/.config/uac/mods/` by default). Progress persists across application restarts; counters specifically tied to the current launcher session reset on startup.

Include these files when backing up your launcher configuration. They are not an online account or a cloud-synced profile.
