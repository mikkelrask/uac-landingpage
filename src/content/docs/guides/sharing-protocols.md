---
title: Sharing and Importing Protocols
description: Export a protocol, import one for review, and resolve files without sharing local library paths.
---

A protocol export describes a setup so another player can recreate it with matching files. It works with both managed mod copies and [linked libraries](/guides/linked-libraries/).

## Export a protocol

Close the game, then on Launch open the protocol's **Adjust** dialog and choose **More → Export protocol…**. The app downloads a `.uac-protocol` file containing readable JSON.

The export includes the protocol's label, description, base-game identifier, engine name/family/version, launch parameters and ordered mod references. Each mod reference carries its content hash and available source URL. Local cover artwork is embedded; remote artwork URLs remain links.

If the protocol uses a private config, its active working file is embedded as a snapshot, including engine and mod settings saved during play. Starter templates and config history are not bundled. If that active file cannot be read, export fails so you can resolve the problem before sharing. The app also blocks a snapshot while that config is in use by a game launched through UAC.

Protocols using shared source-port settings do not include those settings. To share your tuned setup, first choose a private copy under **Advanced → Source port config**, test it, close the game and save. See [Protocol Configs](/guides/protocol-configs/).

It does not package mod binaries, base-game WADs, engines, savegames or linked-library roots. An export is a recipe for a setup, not a self-contained game download. It also does not replace a backup of your collection or saved games.

## Import a shared protocol

1. Open **Install**.
2. Click **Import Protocol…** beside **New Launch Protocol** and choose a `.uac-protocol` or legacy `.json` protocol export. The button is available above all three tabs; in narrow windows it sits below the heading. You can also drag a protocol file onto the page.
3. The file picker opens **Configuration** after a successful import. Review the prefilled details and mod order.
4. Check the selected base game and source port against what you have installed. Review the included settings under **Advanced → Source port config**.
5. Resolve missing files, then choose **Create Protocol**.

Files already in your catalogue are matched by content hash, regardless of whether they are managed or linked. Their positions in the exported load order are preserved. Engine matching prefers the exported family and version among enabled local entries. If it falls back to another engine/version, the form asks you to review **Advanced**. Base-game choices are also matched to local registrations.

When settings are included, **Included settings: …** is selected by default as the starting point for your own private working copy. The Advanced summary shows whether those settings are selected. You can instead choose your own engine settings, import a config, start fresh or use shared settings. Included settings labelled for another source-port family require a matching engine or a compatible replacement config.

An import that references a config without including its contents cannot recreate those settings. Ask the sender for a new export, or import the original config separately when preparing the setup.

Importing prefills the form; it does not immediately create or launch a protocol. The [in-app Registry](/reference/uac-registry/#discover-and-install) uses the same review-before-create flow.

## Resolve missing files

Missing rows show the required files in the protocol's order.

- Use an offered download action when the source supports in-app downloading.
- Open a source link to acquire the required version manually when it leads to a mod page.
- Use **Locate file** to import a local copy. The app checks that its content matches the required hash; a same-named different version cannot satisfy it.

A missing or stale URL may require finding the correct version from the author. A file in an offline linked library also needs its library reconnected or relinked; see [library recovery](/guides/linked-libraries/#unavailable-files).

A wrapper ZIP and the mod inside it have different hashes. Use the regular archive importer to extract the actual required file when necessary. Do not remove a missing row unless you deliberately want to change the shared setup.

## Import an existing batch-file setup

You can also drop a `.bat` file onto Configuration to prefill recognised engine, IWAD, mod paths and arguments. This reads supported launch-command information; it does not execute the script or interpret every batch-language feature.

Relative file paths are resolved from the batch file's location. Review all resolved files, arguments and engine/base-game choices before creating the protocol, especially when moving a setup from another machine.

## Before sharing

Test the protocol and make sure its order and source URLs identify the intended versions. Close the game so it can finish saving its settings, and tell recipients which base game and source port/version they need. Review the active private config before exporting: its contents are included in the shared file.
