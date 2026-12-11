---
title: Downloading Source Ports
description: Download a compatible engine in the app, or register a release obtained from its official project.
---

Choose the source port and version recommended by the mod author. Engine compatibility matters: a mod built for one engine may not work in another.

## Download inside UAC Launch Control

1. Open **Settings → Source Ports → Get Port**.
2. Choose **UZDoom**, **GZDoom** or **Helion**.
3. Choose a release offered for your platform. Prereleases are marked; select one deliberately if you need it.
4. Download the release. The app extracts or prepares its executable and adds a draft source-port entry.
5. Review the entry and click **Apply Changes**.

Downloads write files immediately under `~/.config/uac/ports/<family>-<version>/`. Cancelling Settings leaves those files on disk but discards the draft entry. You can register the executable manually later.

The picker offers compatible assets from recent GitHub releases, including older versions when available. It does not contain every historical release or architecture. Its list is cached for the app session; restart the app if a newly published release is missing.

The Helion picker currently supports Windows and Linux. For other packages or a release the picker cannot offer, use the manual route below.

[Quick Setup](/getting-started/#quick-setup) also offers **Get Port**. Setup choices save automatically; the Apply Changes step above is specific to Settings.

## Download manually

Use the project's official release page:

- [UZDoom releases](https://github.com/UZDoom/UZDoom/releases)
- [GZDoom releases](https://github.com/ZDoom/gzdoom/releases)
- [Helion releases](https://github.com/Helion-Engine/Helion/releases)

Select the release you need and expand its **Assets** list. Choose a package matching both your operating system and CPU architecture. Package formats and supported platforms vary by engine and release; read the release notes for dependencies and installation instructions.

For older GZDoom binaries, also check its [official binary archive](https://zdoom.org/files/gzdoom/bin/).

Extract the package, mount the disk image, or place the AppImage in a lasting location. Then register the executable using **Settings → Source Ports → Add Port → Choose executable**, give it a name/family, and **Apply Changes**. On macOS, select the engine's `.app` bundle; on Windows, its `.exe`; on Linux, its binary or AppImage.

On Linux, downloaded executables may need execute permission. For example, from their folder:

```sh
chmod +x ./YourEngine.AppImage
```

Follow the engine project's instructions if your OS blocks its first launch or reports a missing dependency. Downloading an engine is separate from acquiring a [base game WAD](/guides/base-game-wad/).

## Keep multiple versions

Add each version as a separate source-port entry, using a distinct name and its own executable path. Choose the appropriate engine under the protocol's **Advanced → Source Port** setting. See [Manage Source Ports](/guides/source-ports/) for defaults, visibility and removal.

A protocol export does not include the engine executable. Another player needs their own compatible engine registered locally.
