---
title: Add Mod Files to Your Catalog
description: Import mod files, create protocols, remove entries in bulk and optionally bin copied originals.
---

The **catalogue** indexes the mod files UAC Launch Control knows about. A file can be a managed copy imported by the app or a reference to a file in a [linked library](/guides/linked-libraries/). You can reuse either kind in multiple protocols.

Open **Install → Mod Files**, or press `m` while not typing in a field. Search by name and use the type/category filters to find files in a large collection.

## Import new mod files

Drop a file onto the import area or use its browse control. Regular mod files open a metadata dialog; compressed downloads open the archive importer.

For a regular file, review its name and optionally add a version, source URL, category, dependencies/load order, sidecar flag or settings template. Categories such as Gameplay, Weapon and Mapset help you find files again.

If **Registry Lookup** is enabled, recognised files can have their metadata filled automatically. You can edit those values before importing. A missing match does not prevent adding the file. See [UAC Registry](/reference/uac-registry/) for discovery, metadata and contribution controls.

Confirm the import to register the file. Imported catalogue entries remain available even if you leave a protocol form without saving it.

### Create a protocol after import

From version **1.2.1**, the success notification offers **Create Protocol**. It opens Configuration with that import's files and known dependencies ready for review. The same action is available after linking files or adding a downloaded Registry mod.

The action stays in the header's **Notifications** history after the popup closes, including after restarting the app. It uses the current catalogue entries, so keep the files registered and available. Choosing it prepares the form; save the protocol separately after reviewing its label, engine, base game and load order.

When using **Import and add** inside an existing protocol, the imported files join that draft directly.

### Compressed downloads: unpack or keep as-is?

A ZIP can be either a loadable mod or a package containing the actual mod files. Use the mod author's instructions to decide:

- **Extract and import files:** choose the supported files inside the archive, review their metadata and relative order, then import them.
- **Import as is:** keep a ZIP or 7z archive as a single mod file when your source port supports loading it directly.
- **RAR:** extract the supported contents; it cannot be imported as a directly loadable archive.

Container support varies by engine. A ZIP containing another PK3 plus a readme usually needs unpacking; the ZIP itself is not necessarily the file the engine should load.

[Linked libraries handle ZIPs explicitly](/guides/linked-libraries/#zip-files); they never unpack archives while scanning.

### Move the original to the system bin

From version **1.2.1**, import dialogs include **Move original to bin**. It starts unchecked. To preselect it for future imports, enable **Move originals to the system bin by default** under [Settings → General → Launch behaviour](/reference/settings/#launch-behaviour), then **Apply Changes**. Changing the checkbox for one import does not change that saved default.

UAC moves an original to the system bin only after saving and verifying its managed copy. The imported file remains available to the catalogue and protocols.

- Linked-library originals and files already managed by UAC are kept.
- A duplicate import that needs no new managed copy keeps its original.
- Extracting only part of an archive keeps the archive. Cleanup is disabled when any contents are unselected or skipped, including unimported readmes or launch scripts.
- Importing a supported archive **as is** copies the whole archive, so it can use source cleanup too.
- If the import fails, its original stays in place. If moving to the bin fails, the import still succeeds and its notification explains that the original could not be moved.

Use the system bin's restore action if you later need a moved original. See [cleanup troubleshooting](/guides/troubleshooting/#the-original-was-not-moved-to-the-bin) if it was kept unexpectedly.

## Add catalogue files to a protocol

On **Install → Configuration**, click **Add files**:

1. Search for files or choose a category. Category counts describe your whole catalogue, independent of the search.
2. Tick the files you want, or use **Select visible**. Selections remain when changing the search or category within the open picker.
3. Click **Add selected**. Files already in the protocol are not duplicated.
4. Drag the handles in the protocol list to review the final load order.

Files are added in selection order, including configured dependency lists in their saved relative order. Shared files are included once. Missing dependencies produce a warning; review the final list before launching.

Use **Add file from disk** in the picker to open the same import dialogs as Mod Files. Their **Import and add** action imports into the catalogue and adds the result to your current protocol.

The protocol rows show the selected files; edit names, versions, categories and dependency metadata in Mod Files. Removing a protocol row does not remove its catalogue entry.

![Multi-select catalogue picker with category counts and selections retained across filters](/docs-catalog-picker.png)

## Create a protocol from Mod Files

Tick the files in the Mod Files table and choose **Create Protocol**. Your selection prefills Configuration, including known dependencies. Give the protocol a label, review its settings and order, then save it using **Create Protocol** in the form.

The table action prepares the form; it does not immediately create or launch a protocol. See [Creating a Protocol](/guides/creating-protocol/) for the full workflow.

## Editing and removing catalogue entries

Use a row's edit action to change its metadata, source URL, dependency order or settings template. Under **Attach configuration template (optional)**, choose a settings file, give it a **Template name**, and set its **Intended source port** if known. **Source port unspecified** leaves compatibility for the player to check.

A template is a starting point for a protocol's private working config. One compatible template is selected automatically for a new protocol; several compatible templates require an explicit choice under **Advanced → Source port config**. They are not merged or applied by load order. Editing a template does not update existing working configs. See [Protocol Configs](/guides/protocol-configs/) for importing, choosing and replacing settings.

Mark a **Sidecar** when a file is intended to accompany another mod. This helps describe the collection; still follow the mod author's compatibility instructions and review which files you select.

The delete action removes the catalogue entry:

- For a **managed copy**, the confirmation can also delete the stored file. Check the result message: a failed disk deletion can leave the file behind after the entry is removed.
- For a **linked file**, the source file stays in its library. There is no option to delete the original through this action.

Existing protocols may need their missing files resolved if you remove entries or stored files they rely on.

### Remove several files

From version **1.2.1**, tick files in the Mod Files table and choose **Delete selected**. Selections can span pages and filters; review the confirmation's list, including selections currently hidden by a filter.

Removal defaults to catalogue entries only. To delete managed files as well, select the separate disk-deletion checkbox. Mixed selections leave every linked-library original untouched; an entirely linked selection has no filesystem-delete option.

Deleting managed files from disk is permanent and can prevent protocols using them from launching. This is separate from **Move original to bin**, which only cleans up import sources. Check the completion message for files that could not be deleted; catalogue removal can succeed even when a file remains on disk.

## Storage and filenames

Managed imports go into `files/` beneath **Settings → Paths → Mod configurations** (`~/.config/uac/mods/files/` by default). Protocol definitions are stored directly under Mod configurations. The catalogue index is `~/.config/uac/modFileCatalogue.json`.

The original mod filename is kept unless a different file already occupies it. In that case, the app appends a content hash to keep versions separate. Identical content reuses the existing entry/copy, even if the source was renamed. Files imported under older hash-based names are left as they are.

Linked files stay in their external folders. To register an existing collection without copying or renaming its files, use [Linked Libraries](/guides/linked-libraries/).

## Finding more mods

Browse the app's **Registry** view or the [UAC Registry website](https://registry.uac-soft.online). You can also find mods on [ModDB](https://www.moddb.com/games/doom-ii/mods), [Doomworld /idgames](https://www.doomworld.com/idgames/), [Itch.io](https://itch.io/tag/doom), [Realm667](https://www.realm667.com/) and authors' GitHub projects.

Check the required base game, source port/version and load order before downloading. Supported catalogue files include WAD, PK3, PK7, IPK3, DEH and BEX; compressed downloads use the archive workflow above.
