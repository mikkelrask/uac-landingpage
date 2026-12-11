---
title: Settings
description: Configure appearance, storage, source ports and base games in UAC Launch Control.
---

Open Settings with the cog in the header or press `Ctrl + .` (`Cmd + .` on macOS). Its sections are **General**, **Paths**, **Source Ports**, **Base games**, and **Theme lab**.

![Settings with General, Paths, Source Ports, Base games, Theme lab and Apply Changes](/screenshot-settings.png)

## Saving changes

Edits across sections stay in a draft until you click **Apply Changes**. You can move between sections before applying. **Cancel** or closing the dialog discards those edits. The theme and UI scale preview while you edit and return to their saved values if you cancel.

Downloads are separate operations: cancelling Settings does not remove downloaded engines or FreeDoom files. After downloading an engine in Settings, apply its new source-port entry before using it.

[Quick Setup](/getting-started/#quick-setup) saves as you go instead of using Apply/Cancel.

## General

### Appearance

- **App Theme**: UAC PHOBOS (dark), MAYKR (light), PLUTONIA TERMINAL (green), or CUSTOM. **Custom Theme Editor** opens Theme lab.
- **UI Scale**: text and spacing from 80–150%, in 5% steps. This is separate from window zoom.

### Launch behaviour

- **Default View**: start the Launch page in Grid, List or Detail view.
- **Launch Preview**: show the generated command on Install and in protocol settings, including the private `-config` path once its working file is prepared. Before preparation, the preview indicates that a private config is pending.
- **Move originals to the system bin by default** (**1.2.1 or later**): preselect **Move original to bin** in import dialogs. Off initially; each import can override the checkbox without changing the saved default. Linked-library originals, UAC-managed files and archives with unimported contents are kept. See [source cleanup](/guides/mod-files/#move-the-original-to-the-system-bin) for details.

### Connections

- **Database Link**: choose the header shortcut to a mod source, such as ModDB, ZDoom or Itch. The shortcut can be hidden when the window is narrow.
- **Check for updates on Startup**: check for application updates when opening the app. Updates require your interaction to download and apply.
- **Registry Lookup**: optional automatic metadata lookups and contributions, disabled by default. It also controls enrichment when adding or rescanning linked files. See [UAC Registry](/reference/uac-registry/) for matching, submissions and the distinction from explicit online search.

The update strip lets you check for application updates manually. For installations managed by a package manager, use that package manager to update the app.

## Paths

Use **Browse…** to select a folder, or **Edit path** to type one and **Done** to finish that draft. **Use default** restores a customised path. Save the changes with **Apply Changes**. The defaults are:

| Setting | Default | Contents |
|---------|---------|----------|
| **WAD Assets** | `~/.config/uac/wads` | Base-game WADs |
| **Mod configurations** | `~/.config/uac/mods` | Protocol definitions, with managed mod copies in its `files/` subfolder |
| **Save files** | `~/.config/uac/saves` | Default location for protocol saves |
| **Screenshots** | `~/Pictures/UAC Launch Control/screenshots` | Captured screenshots |

`~` means your home directory: for example `C:\Users\YOUR-NAME`, `/Users/YOUR-NAME`, or `/home/YOUR-NAME`.

Changing **WAD Assets** scans the new folder when you apply. Finish and save base-game edits before changing this path; the rescan replaces the draft WAD list.

Changing **Mod configurations** is not how you register an existing mod collection without copying it. Use [linked libraries](/guides/linked-libraries/) for that.

Source-port templates and private working configs are stored separately in `~/.config/uac/data/cfgs/`. Include that directory when backing up protocol settings. Choose each protocol's config under **Advanced → Source port config**; see [Protocol Configs](/guides/protocol-configs/).

**Application Ini** shows the application's configuration location. It is read-only here.

## Source Ports

Select an engine in the inventory to edit its name, executable path, version and family. **Make default** selects the default for new protocols and launch fallback; selecting a row just chooses what you are editing. **Hide from launcher** removes a port from selectors. **Remove entry** removes its registration, leaving the executable on disk.

Use **Scan Path**, **Add Port** or **Get Port** to add engines, then **Apply Changes**. See [Manage Source Ports](/guides/source-ports/) and [Downloading Source Ports](/guides/downloading-source-ports/).

<span id="wad-config"></span>

## Base games

Select a base game in the inventory to edit its **Display name**, **Launch Arguments**, **Additional Parameters**, or **Hide from Interface** setting. **Change icon** selects an image; **File Source** shows the WAD path. **Make default** sets the base game prefilled for new protocols. Selecting a row does not change the default.

The FreeDoom controls download **FreeDoom (Phase 1 + 2)** or the deathmatch-only **FreeDM**, verify the files, and install them in WAD Assets. Downloads start immediately. See [Add a Base Game WAD](/guides/base-game-wad/) for importing your own game data.

Choose a source port per protocol or set its default under Source Ports; there is no per-WAD Engine Runtime field here.

<span id="advanced"></span>

## Theme lab

The Custom Theme Editor accepts HSL CSS variable overrides. You can edit them regardless of the currently displayed theme; select **CUSTOM** under General to see your custom palette.

- **Wrap in .custom { }** surrounds bare declarations with a selector. Bare declarations are also supported.
- **Reset to defaults** supplies the dark theme values as a starting point.

Use **Apply Changes** to save. See [Theming](/reference/theming/) for variables and examples.
