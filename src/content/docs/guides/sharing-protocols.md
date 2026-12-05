---
title: Sharing and Importing Protocols
description: Export a protocol, import one for review, and resolve files without sharing local library paths.
---

A protocol export describes a setup so another player can recreate it with matching files. It works with both managed mod copies and [linked libraries](/guides/linked-libraries/).

## Export a protocol

On Launch, open the protocol's **Adjust** dialog and choose **Export JSON**. The app downloads a `.json` file that you can share.

The export includes the protocol's label, description, base-game identifier, engine name, launch parameters and ordered mod references. Each mod reference carries its content hash and available source URL. Referenced config contents and local cover artwork are embedded when the app can read them; remote artwork URLs remain links.

It does not package mod binaries, base-game WADs, engines, savegames or linked-library roots. An export is a recipe for a setup, not a self-contained game download. It also does not replace a backup of your collection or saved games.

## Import a shared protocol

1. Open **Install → Configuration**.
2. Drop the exported JSON onto the page.
3. Review the prefilled details and mod order.
4. Check the selected base game and source port against what you have installed.
5. Resolve missing files, then choose **Create Protocol**.

Files already in your catalogue are matched by content hash, regardless of whether they are managed or linked. Their positions in the exported load order are preserved. Engine and base-game choices are matched to local registrations, so review them rather than assuming an identical installation on both machines.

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

Test the protocol and make sure its order and source URLs identify the intended versions. Tell recipients which base game and source port/version they need. Check the settings templates you attach, since their contents can be included in the exported JSON.
