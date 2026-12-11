---
title: Creating a Protocol
description: Select mods, review their load order and engine settings, and save a launchable protocol.
---

A **protocol** combines a base game, source port, selected mod files and launch settings. Once saved, it appears on Launch so you can start that setup again without rebuilding its command.

Before starting, register a [source port](/guides/source-ports/) and a compatible [base game WAD](/guides/base-game-wad/). [Quick Setup](/getting-started/#quick-setup) can help with both.

## Start with your files

Choose a route:

- Open **Install → Configuration** and click **Add files** to select catalogue entries in bulk. Search and category filters keep the picker manageable; selections survive filter changes while it stays open.
- Open **Install → Mod Files**, tick your files and choose **Create Protocol** to prefill Configuration.
- After importing files or adding a Registry mod, choose **Create Protocol** in its success notification (**1.2.1 or later**). The action also stays available in the header's **Notifications** history after the popup closes.

If a file is not in your catalogue, choose **Add file from disk** in the picker. **Import and add** uses the regular import dialogs, including unpacking or keeping supported archives as-is. See [Add Mod Files](/guides/mod-files/).

The notification route uses the files from that import, including known dependencies, rather than an unrelated selection in the Mod Files table. It opens the form for review and does not immediately save or launch a protocol.

## Review the protocol

1. Enter a **Label**, the name displayed on Launch.
2. Optionally add a **Screenshot/Cover** from a URL or local image and a description.
3. Review the selected mod files and drag their handles to set the final load order. Remove unwanted rows with the delete action; the catalogue entries remain.
4. Expand **Advanced** to review the base WAD, source port, save directory, launch parameters and source-port config.

Known dependencies are expanded when selecting files, and duplicates are included once. A warning about missing dependencies means you should add or locate those files before launching. Follow the author's recommended order; catalogue metadata is a starting point, not a compatibility guarantee.

## Advanced settings

- **Base WAD**: choose the game the mods require. New protocols can use the default set under Settings → Base games.
- **Source Port**: choose a registered compatible engine/version. Set your usual default under Settings → Source Ports.
- **Save Directory**: the suggested path is based on the protocol label and configured Save files directory. Automatic suggestions add a numeric suffix when a name is already in use; change the path if needed.
- **Launch Parameters**: optional additional engine arguments. Enable Launch Preview in Settings to inspect the generated command.
- **Source port config**: choose a private copy of your engine's settings, a mod template, an imported config, a fresh private config or shared source-port settings. Private working copies keep changes within this protocol.

One compatible mod template is selected automatically. With several compatible templates, choose one or another starting config before testing or saving; templates are not merged or chosen by load order. With none, shared settings are used. An imported protocol's included settings are selected by default.

Use **Import config…**, **Open config** or **Show in folder** to prepare and edit a private working copy before saving. See [Protocol Configs](/guides/protocol-configs/) for all choices, replacement history and storage details.

## Test, save and launch

Use **Test** to try the current setup with its chosen config, close the game to return, and adjust it as needed. Click **Create Protocol** to save it to Launch. Saving retains the same working config used for testing, including settings saved by the engine. Preparing a form from catalogue selection does not save it until you use this final action.

On Launch, choose **Launch** on its card. Use **Adjust** to change an existing protocol; **Save Changes** and **Launch** stay in the footer, with config controls under **Advanced** and export/delete actions under **More**. Existing private configs are kept unless you choose a replacement. See [Troubleshooting](/guides/troubleshooting/) if the game cannot find a file or engine.

Imports into the catalogue persist independently of this form. Leaving without creating a protocol does not undo an earlier **Import and add**.

To move a setup between players, see [Sharing and Importing Protocols](/guides/sharing-protocols/).
