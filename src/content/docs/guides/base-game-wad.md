---
title: Add a Base Game WAD
description: Import, identify and configure base-game IWADs for your protocols.
---

A base-game WAD, or **IWAD**, supplies the game's core assets. Examples include `doom.wad`, `doom2.wad`, `heretic.wad` and `freedoom2.wad`. A map pack or other mod normally needs a compatible base game; it does not replace that requirement just because its extension is `.wad`.

## Getting a base game WAD

If you own the game, find its WAD in the installation files. See [Acquiring DOOM](/guides/acquiring-doom/) for where to look.

To start with free game data, use **Settings → Base games** or Quick Setup's **Base games** step:

1. Choose **FreeDoom (Phase 1 + 2)** for the two single-player IWADs, or **FreeDM** for deathmatch data.
2. Wait for the download and checksum verification.
3. Choose a default base game. In Settings, save entry changes with **Apply Changes**; Quick Setup saves automatically.

Downloaded WADs are installed in your configured **WAD Assets** directory, not the temporary download workspace. Downloaded files remain even if you cancel Settings.

## Adding a WAD

1. Open **Install → WAD Files**, or press `w` while not typing in a field.
2. Drop a `.wad` onto the drop zone or click it to browse.
3. Review **Source File**, **Stored As**, and **MD5**.
4. Click **Confirm Import**.

The app copies the WAD into WAD Assets and registers it. Base-WAD imports use a name such as `doom2-<hash>.wad` and reuse identical content already present. This differs from mod imports, which keep the original filename unless there is a collision.

## Post-Import: Configuration

Open **Settings → Base games**, select the imported game, and edit its detail panel:

- **Display name**: the name used in the launcher.
- **Change icon**: select an image for this game.
- **Launch Arguments**: the argument used to pass the base game to the engine, normally `-iwad`.
- **Additional Parameters**: optional extra arguments for this base game.
- **Hide from Interface**: omit an entry from normal game selectors, useful for auxiliary files.
- **File Source**: the WAD's path, shown read-only.

Choose **Make default** to prefill the base game for new protocols, then **Apply Changes**. Selecting a row only chooses the entry to edit.

Choose the engine on the protocol itself or set a default in **Settings → Source Ports**. There is no per-WAD Engine Runtime override in this editor.

### Auto-detected WADs

Known game files are identified by their content, so renaming a recognised WAD does not necessarily lose its identity. Filename matching also supplies defaults for familiar names, including:

- Doom and Doom II
- TNT and Plutonia
- FreeDoom Phase 1, Phase 2 and FreeDM
- Heretic, Hexen and Strife

An unknown file gets a fallback name and icon that you can edit under Base games. Recognition is not a guarantee that a mod is compatible with that game.

## WAD Directory Watcher

The app watches **WAD Assets** for WAD files added or removed outside the app. Changing that directory in Settings triggers a scan when you apply; save base-game edits before changing it.

This watcher is specific to base-game WADs. [Linked mod libraries](/guides/linked-libraries/) use explicit rescans instead.

## Storage

The default WAD Assets directory is `~/.config/uac/wads/`. Its metadata is recorded in `~/.config/uac/doomVersions.json`. Use the in-app controls to manage these entries.
