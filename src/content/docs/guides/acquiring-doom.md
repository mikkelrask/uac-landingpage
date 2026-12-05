---
title: Acquiring DOOM
description: Find base-game WADs from your installed games or start with FreeDoom.
---

A source port needs **base-game data**, usually an IWAD such as `doom.wad` or `doom2.wad`. UAC Launch Control does not bundle the commercial games.

## Use games you own

Find the WADs in your installed copy of Doom, Doom II or another supported Doom-engine game. The classics are available through stores such as [Steam](https://store.steampowered.com/search/?term=doom) and [GOG](https://www.gog.com/en/games?query=doom). Editions and folder layouts differ, so use the store client's action to browse the installation files rather than relying on one fixed path.

Typical base-game files include:

| Game | WAD |
|------|-----|
| Doom / The Ultimate Doom | `doom.wad` |
| Doom II | `doom2.wad` |
| TNT: Evilution | `tnt.wad` |
| The Plutonia Experiment | `plutonia.wad` |
| Heretic | `heretic.wad` |
| Hexen | `hexen.wad` |
| Strife | `strife1.wad` |

Look inside game-data subfolders as well as the installation root. On macOS, data can be inside an app bundle: use **Show Package Contents** to inspect it. For games installed through a compatibility tool, use that tool's configured installation directory.

Map packs and expansions are not necessarily standalone base games. Add their PWADs as [mod files](/guides/mod-files/) and select the base game they require; a `.wad` extension alone does not make a file an IWAD.

## Start with FreeDoom

[FreeDoom](https://freedoom.github.io/) supplies its own freely available levels, graphics, sounds and other game content. It is not the original Doom campaign with replacement graphics. Its phases support many Doom mods, but check a mod's requirements:

- **Phase 1** provides a base for mods targeting Doom / The Ultimate Doom.
- **Phase 2** provides a base for mods targeting Doom II.
- **FreeDM** provides deathmatch-focused game data.

See the project's [download and compatibility descriptions](https://freedoom.github.io/download.html) for details.

You can download these inside the app through **Settings → Base games** or the guided tour's **Base games** step. Choose **FreeDoom (Phase 1 + 2)** or **FreeDM**. The app verifies the files and installs them in your configured WAD Assets directory.

## Add the WADs to UAC Launch Control

For files you already have, open **Install → WAD Files** (shortcut `w`) and browse or drop them into the import area. Review the detected file and confirm the import. You can instead choose an existing WAD Assets folder under Settings → Paths and apply to scan it.

Choose a default and customise recognised or unknown entries under **Settings → Base games**. See [Add a Base Game WAD](/guides/base-game-wad/) for importing, storage and identification.
