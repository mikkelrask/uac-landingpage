---
title: UAC Registry
description: Discover mods and protocols, recognise local files, and control community metadata lookups.
---

The **UAC Registry** is a community catalogue of mods and ready-to-review protocols. Browse it through **Registry** in the app's navigation or at [registry.uac-soft.online](https://registry.uac-soft.online).

It also helps identify mod files you already own: optional metadata lookup can fill names, versions, categories, source URLs and dependency information when their exact content is recognised.

## Discover and install

Browse the Registry for a mod or protocol that interests you. Check its required base game, source port and file versions before installing.

When a protocol offers installation into UAC Launch Control, use it from the in-app Registry view. The app opens a prefilled **Install → Configuration** form for review. It does not immediately save or launch a protocol.

1. Review the label, base game, engine and mod order.
2. Resolve any missing files using available downloads or **Locate file**.
3. Choose **Create Protocol**, then launch it from your library.

You still need the appropriate base game and engine registered locally. A source URL can lead to an author's page rather than an automatic file download. See [Sharing and Importing Protocols](/guides/sharing-protocols/) for file matching and export contents.

The Launch search also finds online Registry results alongside local protocols and catalogue files. This explicit search is separate from the automatic lookup setting below.

### Individual mod downloads

When a mod download is added to the catalogue, its completion notification offers **Create Protocol** (**1.2.1 or later**). Choose it to open Configuration with that mod and its known dependencies. Give the setup a label, review its settings, then save it. A download that reuses an existing catalogue entry can offer that entry too.

Downloaded ZIP, RAR and 7z packages first open the archive importer. Choose which contents to import, or keep a supported archive as-is. After a successful import, its notification offers the protocol action for the imported files. The importer also has optional [source cleanup](/guides/mod-files/#move-the-original-to-the-system-bin).

The protocol action remains in the header's **Notifications** history after the popup closes. Browsing, downloading and using this action do not require enabling automatic Registry Lookup.

## Recognise files during import

Enable **Settings → General → Registry Lookup**, then **Apply Changes**. You can also choose it during guided setup. It is off by default.

When adding a file through the normal or archive importer, the app looks up its content hash. A match can supply metadata for you to review before confirming. You can change the name or other values to suit your collection.

For [linked libraries](/guides/linked-libraries/), adding selected files can enrich their metadata. **Rescan** can enrich already-linked files too, without adding them again or overwriting manual edits, including fields you deliberately cleared.

### No match or no connection

Matching identifies an exact file version, not just its filename. A different release, modified file or ZIP wrapper can have a different hash from the recognised mod inside it.

No match is normal: enter the metadata yourself and use the file locally. If the Registry is unavailable, local imports and linking can continue without its metadata. Rescan a linked library later to try enrichment again.

## Contributions and data sent

When lookup is enabled, imports with a source URL may also contribute metadata to a review queue. This happens for an unknown file or when the importer can supply a new source URL or fill a missing version. Catalogue edits can also submit metadata for an unknown file with a URL. Contributions are reviewed before appearing in the active Registry.

The app sends:

- The file's content hash for matching.
- For a contribution: suggested name, source URL, and any supplied version, category, sidecar flag and dependency/load-order information.
- A persistent random **Registry UUID** with contributions, generated when you first enable the feature.

These requests do not upload the mod file's contents or linked-library root paths. A random identifier is not the same as a promise of complete anonymity; the UUID persists between contributions. Only include metadata and source URLs you intend to contribute.

## Turn automatic lookup off

Disable **Registry Lookup** in General and click **Apply Changes**. Automatic metadata lookups and metadata submissions stop. Existing local catalogue entries and their metadata stay available. The saved UUID may remain, but it does not keep submissions enabled.

This controls automatic file metadata integration. Browsing the Registry or entering an online search still contacts the selected service. Turning off automatic lookup does not turn those explicit online actions into offline searches.

## Related guides

- [Add Mod Files to Your Catalog](/guides/mod-files/)
- [Linked Libraries](/guides/linked-libraries/)
- [Creating a Protocol](/guides/creating-protocol/)
- [Sharing and Importing Protocols](/guides/sharing-protocols/)
