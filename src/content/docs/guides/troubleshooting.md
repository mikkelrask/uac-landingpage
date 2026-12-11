---
title: Troubleshooting
description: Resolve engine, game-data, linked-library, import and load-order problems.
---

## Start with the crash log

After an abnormal session exit, check **Crash Log** for the exit code, recent engine output and any suggested cause. Check the mod author's required engine/version and base game before changing unrelated settings.

If needed, test the smallest useful setup: one base game, the recommended engine and the mod's required files. Keep the failing log when asking for help.

## No source ports configured

Open **Settings → Source Ports**, then use **Scan Path → Add Selected**, **Add Port → Choose executable**, or **Get Port**. Finish with **Apply Changes**. Downloading engine files and saving their entry are separate operations.

If a selector is empty, check **Hide from launcher**. If an engine will not start, verify its executable path, permissions and platform dependencies. See [Manage Source Ports](/guides/source-ports/).

## The wrong engine launches

Open the protocol's **Adjust** dialog and check its Source Port. If the assigned entry was removed, launch uses your default or another available registration. Register the version required by the mod and select it explicitly.

## Missing or broken base game

Check **Settings → Base games → File Source** and confirm the file still exists. Import a missing IWAD through **Install → WAD Files**, or select the correct **WAD Assets** folder under Settings → Paths and apply to scan it. Then check the protocol's Base WAD.

A map pack normally belongs in the mod list, with its required base game selected separately. See [Add a Base Game WAD](/guides/base-game-wad/).

## Broken weapons, missing assets or load-order crashes

Review the protocol's file list in its displayed order and compare it with the mod author's instructions. Selection expands saved dependency lists and deduplicates files, but you can still reorder the result. Dependencies are not universally forced to the top at launch.

Add missing dependency files and remove incompatible combinations. A Sidecar label describes a companion file; it does not prove a selected combination is valid. Edit catalogue dependency metadata in Mod Files and review the final protocol before testing again.

## Linked library offline, file missing or file changed

- **Library offline**: reconnect its drive. If the root folder moved, use **Relink folder** under Mod Files → Linked libraries.
- **File missing**: restore it or **Rescan**, review its new location and add the appropriate selection.
- **File changed**: restore the registered version or deliberately add the new version and update your protocol.

The app identifies content, not just names, so renaming a different version to match an old filename is not a repair. Rescans are explicit and do not automatically add every new or relocated file. Original files remain untouched when removing linked registrations. See [Linked Libraries](/guides/linked-libraries/#unavailable-files).

## A ZIP imports but the mod does not work

Check whether the ZIP is a loadable mod or a package containing the actual PK3/WAD. Linked ZIPs remain as-is; they are never unpacked by the library scan. Use the regular importer to extract the files a mod requires. RAR packages need extraction; direct container support depends on the engine.

See [compressed imports](/guides/mod-files/#compressed-downloads-unpack-or-keep-as-is).

## Missing files in an imported protocol

Acquire the correct versions through the offered download/source links, or use **Locate file**. A same-named different file does not match the required content hash. Protocol JSON contains references, not the mod binaries or base-game data.

For an offline linked file, reconnect or relink the library first. See [Sharing and Importing Protocols](/guides/sharing-protocols/#resolve-missing-files).

## The config choice needs attention

Expand **Advanced → Source port config**. If several compatible templates are available, choose one or another starting config before testing or saving. Load order does not select or merge templates.

If copying your current source-port settings finds no file or several files, use **Import config…** to select the settings file you use, or choose **Fresh private config (source port defaults)**. Choose the intended engine before importing.

A template or saved private config labelled for another source-port family needs a matching engine or a compatible replacement config. Changing the engine does not convert the settings. See [Protocol Configs](/guides/protocol-configs/).

## Settings changed in another protocol

Protocols using **Use shared source port settings** use the engine's normal settings. Changes can carry over to other protocols using them. To separate a setup, open **Adjust → Advanced** and choose a private copy, template, imported config or fresh private config, then **Save Changes**.

Adding a mod with a template does not replace an existing private config. Choose the template explicitly if you want to start from it. After replacing a private config, **Restore previous config** can recover the previous file; save the restored selection.

## A private config is missing or conflicts with launch parameters

Restore the missing file from a backup or choose a replacement under **Adjust → Advanced → Source port config**, then save. Launch stops if the private file is missing rather than silently switching settings. Use **Show in folder** to check its location.

Remove a manually entered `-config` argument from the base game's arguments or the protocol's launch parameters when using a private config. The app supplies that argument. Enable **Launch Preview** in Settings to inspect it.

## A protocol export cannot include its settings

Close every game using that private config, including **Test** sessions, and retry **Adjust → More → Export protocol…** after the engine exits. The engine may save its latest settings only on exit.

If the active config is missing or unreadable, restore it or choose a replacement before exporting. A shared-settings protocol has no private config to include; first create and save a private copy if you want to share your tuned settings. See [Sharing and Importing Protocols](/guides/sharing-protocols/).

## The original was not moved to the bin

Source cleanup is off by default. Select **Move original to bin** in the import dialog, or save its default under **Settings → General → Launch behaviour**. The setting preselects the checkbox; you can still turn it off for an individual import.

Linked-library originals, UAC-managed files and duplicate sources needing no new managed copy are kept. Archives with skipped or unselected contents are also kept, including unimported readmes or launch scripts.

If the system bin is unavailable or the source cannot be safely moved, the notification explains that cleanup did not complete. The successful managed import stays available. A failed import does not bin its source. See [source cleanup](/guides/mod-files/#move-the-original-to-the-system-bin).

## A protocol notification cannot find its files

Open the header's **Notifications** history to find a **Create Protocol** action after its popup closes. The action uses the current catalogue, so a file removed after the notification was recorded may no longer be available. Check Mod Files, restore or reimport the required file, and select the files there if the old notification is no longer applicable.

For linked files, reconnect or relink the library first. Preparing the form does not restore deleted files or save a protocol automatically.

## Registry lookup is offline or finds nothing

A different file version or wrapper archive may simply have no match. Enter metadata manually and continue using local files. Automatic lookup is optional under Settings → General; save its setting with Apply Changes. For already-linked files, Rescan can retry enrichment later.

Explicit Registry browsing and online search are separate network actions. See [UAC Registry](/reference/uac-registry/) for the lookup and contribution controls.

## The application will not open

For macOS unsigned-app prompts, see [installation on macOS](/installation/#macos). For Linux, make the downloaded AppImage executable and check its system requirements; see [installation on Linux](/installation/#linux). Use the actual downloaded filename when running commands.
