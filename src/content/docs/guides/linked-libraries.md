---
title: Linked Libraries
description: Use an existing mod collection without copying or renaming its files.
---

If you already maintain a mod collection, **linked libraries** let the catalogue reference files in those folders. The app reads and identifies selected files in place; it does not copy or rename the originals. You can link several folders and mix their files with managed imports in one protocol.

Managed imports remain useful for new downloads and archives that need unpacking. Linking is optional and is not an extra required step in the guided tour.

## Add an existing library

1. Open **Install → Mod Files**.
2. In **Linked libraries**, choose **Add existing library**.
3. Browse to your mod folder and choose whether to **Include subfolders**.
4. Start the scan and wait for its preview.
5. Review the selection, search for specific files and tick or untick what you want registered.
6. Choose **Add selected without copying**.

New supported non-ZIP files are selected by default. Files whose identical content is already available in the catalogue are reused, rather than creating duplicate entries. Scanning alone is not the final confirmation to add every new file.

The scanner recognises WAD, PK3, PK7, IPK3, DEH, BEX and ZIP files. RAR and 7z packages are skipped; use the [regular importer](/guides/mod-files/#compressed-downloads-unpack-or-keep-as-is) for those.

After adding files, choose **Create Protocol** in the success notification (**1.2.1 or later**) to prepare a setup with that import. The action also remains in **Notifications** history. You can still select files in the Mod Files table and choose **Create Protocol**, or choose them through **Add files** on Configuration.

## ZIP files

ZIPs need an explicit choice because some are loadable mods and others only package the real files:

- ZIPs appear in the preview but are unchecked by default.
- **Select non-ZIP files** does not include them.
- Tick individual ZIPs or choose **Link ZIPs as-is** to include the visible ZIPs deliberately.

A linked ZIP stays a single file. The scanner never extracts it or tries to infer the load order of its contents. Use **Import and add** or the Mod Files importer to unpack a ZIP containing the actual mod files. Your source port must support any archive you choose to load as-is.

![Linked-library preview with ZIPs chosen explicitly and Add selected without copying](/docs-linked-library.png)

## Metadata and categories

With **Settings → General → Registry Lookup** enabled, adding linked files can fill known names, versions, categories, source URLs and dependency metadata. **Rescan** can also enrich files that are already linked, even when you add no new selections. Manual metadata edits are preserved, including fields you deliberately clear.

Matching uses the exact file content. A downloaded wrapper ZIP and the PK3 extracted from it are different files, so they can have different lookup results. An unavailable Registry does not remove your local files or prevent linking them. See [UAC Registry](/reference/uac-registry/).

## Rescan and relink

Linked mod folders are not continuously watched. Use the library's **Rescan** action after adding or reorganising files. Review the preview and add the selections you need; selecting a relocated file with the same content can update its registration.

If you move the entire folder, use **Relink folder** to choose its new root. Keep the same relative folder layout when possible. Relinking the root and rescanning files are different actions.

### Unavailable files

Status icons on catalogue rows explain unavailable linked files; hover or focus the icon for the library and path details.

- **Library offline**: reconnect the drive or use Relink folder if its root moved.
- **File missing**: restore the file or rescan and select it at its new location.
- **File changed**: the bytes no longer match the registered version. Restore that version or add the changed file and update the protocol deliberately.

Replacing a file in place does not silently upgrade existing protocols. They refer to specific content, which helps keep shared protocols reproducible. Merely pressing Rescan does not automatically repair every moved file; review and confirm the appropriate selection.

## Remove a file or library

Deleting a linked catalogue entry removes its registration and leaves the original file alone. **Unlink library** removes that library and its associated catalogue entries, without deleting the source folder or files. Protocols relying on those entries may need their files resolved afterwards.

**Delete selected** in Mod Files can remove several registrations at once. If a selection mixes linked and managed files, its optional disk deletion applies only to managed files. The [import cleanup preference](/guides/mod-files/#move-the-original-to-the-system-bin) also leaves linked-library originals untouched.

## Storage and sharing

Library roots are separate from **Settings → Paths → Mod configurations**. That setting chooses the directory used for protocol definitions and managed imports; it does not register or relocate an existing collection.

A protocol can reference linked files just like managed files. Exports carry the content hashes and available URLs, not your library root or the mod binaries. Recipients need matching files in their own collection or a way to acquire them. Linking does not require making a second copy just to export a protocol. See [Sharing and Importing Protocols](/guides/sharing-protocols/).
