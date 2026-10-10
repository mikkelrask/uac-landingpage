---
title: Downloading Source Ports
description: Get Doom source ports like GZDoom and UZDoom, including downloading them from inside UAC Launch Control and grabbing specific older versions.
---

A **source port** is a modern engine that runs classic Doom and Doom-engine games. The original `doom.exe` is long obsolete; ports like **UZDoom** and **GZDoom** keep the games playable on current hardware, with higher frame rates, widescreen resolutions, mod support, and modern operating systems.

This guide covers the quickest way to get one, and how to grab a **specific version** when you need it.

## The easy way: download inside UAC Launch Control

The app can fetch a source port for you. Open **Settings → Source Ports** and click **Download**. You get the latest releases of **UZDoom**, **GZDoom**, and **Helion**, filtered to your platform. Pick one and the app downloads, extracts, and registers it. You are ready to launch.

This is the recommended route for most people. The rest of this guide is for when you want something the in-app picker does not offer, such as a specific older version.

## Helion

**[Helion](https://github.com/Helion-Engine/Helion)** is a Doom engine written in C# with a focus on performance. It requires OpenGL 3.3 and supports vanilla, Boom, MBF, MBF21 and ID24 content, with partial UDMF support. Check the mod’s engine requirements before choosing it.

### Latest release

Grab it from the [Helion releases page on GitHub](https://github.com/Helion-Engine/Helion/releases).

| Platform | Package |
|----------|---------|
| **Windows** | Windows x64 ZIP (`win-x64_AOT` or `win-x64_SelfContained`) |
| **Linux** | Linux AppImage or x64 ZIP (`linux-x64_AOT` or `linux-x64_SelfContained`) |

Helion also publishes macOS ARM64 ZIPs for Apple Silicon. Install those manually and add the executable under **Settings → Source Ports**; the app’s Helion download picker currently supports Windows and Linux only. Package names include the release version and may change.

## UZDoom

[UZDoom](https://github.com/UZDoom/UZDoom) is based on GZDoom and provides advanced rendering and scripting for Doom-engine games. Choose the engine and version recommended by the mod author.

### Latest release

Head to the [UZDoom releases page on GitHub](https://github.com/UZDoom/UZDoom/releases). The latest release is pinned at the top with download assets for each platform.

| Platform | Package |
|----------|---------|
| **Windows** | Windows x86_64 ZIP |
| **macOS** | macOS DMG (check the available CPU architecture) |
| **Linux** | Linux x86_64 AppImage |

### Getting an older version

UZDoom does not keep a directory archive of every build. To get a specific older version:

1. Go to the [UZDoom releases page](https://github.com/UZDoom/UZDoom/releases).
2. Scroll down the list to find the release you want (newest first).
3. Click the **▼ Assets** disclosure triangle to expand the download list.
4. Download the archive for your OS.

Older releases are fully accessible from GitHub, just not organized in a browsable directory. Each release tag contains the complete set of binaries published at the time.

## GZDoom

[GZDoom](https://github.com/ZDoom/gzdoom) is a source port used by many Doom mods. Some mods require a **specific older version**, so check their instructions before downloading.

### Latest release

Grab it from the [GZDoom releases page on GitHub](https://github.com/ZDoom/gzdoom/releases):

| Platform | Package |
|----------|---------|
| **Windows** | Windows ZIP (check the available CPU architecture) |
| **macOS** | macOS DMG |
| **Linux** | Linux package or portable archive (formats vary by release) |

### Getting an older version (the archive)

GZDoom provides an archive of older binaries on its official site:

**[https://zdoom.org/files/gzdoom/bin/](https://zdoom.org/files/gzdoom/bin/)**

This is the place to go when:

- A mod **requires a specific older version**.
- A newer release introduced a **regression** on your setup.
- You are **testing across versions** for compatibility.

Browse the available files for the version and operating system you need. You can also look through older releases on GitHub. Package formats and supported architectures vary by release.

> **Tip:** You can keep multiple versions of both UZDoom and GZDoom installed at the same time. Add each as a separate source port in UAC Launch Control and pick which one to use per protocol. See the [Manage Source Ports](/guides/source-ports/) guide.

## Verifying your download

Choose a package matching both your operating system and CPU architecture. Filenames change between releases; the package descriptions above are a guide, not exact filenames. Extract archives or mount a DMG, then locate the source port executable:

| Platform | Executable |
|----------|-----------|
| **Windows** | `gzdoom.exe` or `uzdoom.exe` |
| **macOS** | `GZDoom.app` or `UZDoom.app` |
| **Linux** | `gzdoom` binary (from the extracted tarball) or the `.AppImage` |

On **macOS**, you may need to right-click the `.app` and select **Open** the first time to bypass Gatekeeper. On **Linux**, you might need to make the binary executable with `chmod +x gzdoom` first.

Once verified, point UAC Launch Control at the executable via **Settings → Source Ports** (see the [Manage Source Ports](/guides/source-ports/) guide for details).
