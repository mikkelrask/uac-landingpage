---
title: Manage Source Ports
description: Add, edit and choose the engines used by your protocols.
---

A source port is the engine that runs your game data and mods. You can register different engines, or several versions of the same engine, and choose one per protocol.

<span id="accessing-source-ports"></span>

Open **Settings → Source Ports**. The inventory on the left selects the entry you are editing; the detail panel contains its settings. Changes are staged until **Apply Changes**. **Cancel** discards entry edits.

## Scanning for source ports

1. Click **Scan Path**.
2. Select the detected engines you want.
3. Click **Add Selected**.
4. Review their entries and click **Apply Changes**.

The scan checks PATH and known system directories for engines including GZDoom, UZDoom, ZDoom, LZDoom, Zandronum and Helion. It is not a recursive search of your entire disk. Add a portable engine manually if the scan misses its folder.

## Adding a source port manually

1. Click **Add Port** to create a blank entry.
2. Enter a **Name** and use **Choose executable** to select its executable, AppImage or macOS app bundle. You can also type the **Executable Path**.
3. Add an optional **Version** and choose the **Family**. Family helps match engines when importing protocols.
4. Click **Apply Changes**.

Make sure the executable works on your operating system and CPU architecture. On Linux, a downloaded binary or AppImage may need execute permission.

## Downloading a source port inside the app

Click **Get Port** to open the downloader. Choose a compatible release and download it, then **Apply Changes** to save its source-port entry. Downloaded files are installed immediately and are not deleted if you cancel Settings.

See [Downloading Source Ports](/guides/downloading-source-ports/) for supported engines, versions and manual alternatives.

## Setting a default

Select an entry and choose **Make default**. A **Default** badge identifies the selected default. It is used for new protocols and when a protocol has no usable assigned port.

## Hiding ports

Use **Hide from launcher** in the selected entry's detail panel. Hidden engines remain registered but are excluded from normal source-port selectors. An explicitly assigned or default engine can still be used by launch fallback.

## Editing and deleting

Select an entry to change its details, then **Apply Changes**. **Remove entry** removes its registration when applied; it does not delete the executable or its folder.

If you remove the default, the first remaining entry becomes the default. Review that choice before applying. Protocols referring to a removed entry use the fallback below.

## Using ports in protocols

On **Install → Configuration**, expand **Advanced** and choose **Source Port**. The selector lists non-hidden engines with their name, family and version. You can also change the engine when adjusting an existing protocol.

At launch, the app tries:

1. The engine assigned to the protocol.
2. The configured default engine.
3. The first non-hidden registered engine.
4. An error if no usable registration can be found.

## Troubleshooting

- **No engines listed:** add one using Scan Path, Add Port or Get Port, then Apply Changes.
- **An installed engine is missing from the selector:** check Hide from launcher and whether its entry was applied.
- **The wrong engine launches:** check the protocol's assigned Source Port and your default.
- **An engine fails to start:** check its executable path, permissions and platform requirements. Registration does not install every system library an engine might need.
