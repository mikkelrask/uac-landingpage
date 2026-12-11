---
title: Protocol Configs
description: Choose, edit, replace and share the source-port settings used by a protocol.
---

A source-port config holds engine and mod settings such as controls, video options and gameplay preferences. A protocol can use a **private working config** or the engine's **shared settings**.

With a private config, changes saved by the engine stay with that protocol. A template is only a starting point: each protocol gets its own working copy, so playing does not modify the template or another protocol's private settings.

## Choose a starting config

On **Install → Configuration**, expand **Advanced** and find **Source port config**. The same control is available under **Advanced** in an existing protocol's **Adjust** dialog.

| Choice | What it uses |
|--------|--------------|
| **Private copy of my source port settings** | Copies the selected engine's existing settings into a private config. |
| A named template | Copies settings attached to a selected mod or imported with the protocol. |
| **Fresh private config (source port defaults)** | Starts with an empty private config for the engine to initialise. |
| **Use shared source port settings** | Uses the engine's normal settings without a private config. Changes can affect other protocols using those shared settings. |
| **Keep this protocol’s current config** | Keeps an existing protocol's private working config, including settings saved during play. |

For a new protocol, one compatible mod template is selected automatically. If several compatible templates are available, choose one or another starting config before testing or saving. Templates are not merged, and mod load order does not decide which settings win. With no compatible template, the default is shared source-port settings.

Templates labelled for a different source-port family cannot be selected. A template with **Source port unspecified** has no family restriction; check its compatibility yourself.

If the app cannot find your current engine settings, or finds several possible files, use **Import config…** to choose the one you use. You can also choose a fresh config. Automatic discovery supports UZDoom, GZDoom, ZDoom, LZDoom and Zandronum; other engines need an imported config or another starting choice.

## Import or edit settings

**Import config…** accepts `.ini`, `.cfg`, `.conf` and `.json` files. It selects the imported settings as the starting point for a private working copy. Choose the intended source port first; importing a file does not convert it between engines.

Use **Open config** to open the private working file in its associated application, or **Show in folder** to reveal it. These actions prepare the working copy if it does not exist yet. Save edits in your external editor before testing or launching.

The private copy is otherwise prepared when you test or save. **Test** on Install and **Launch** in Adjust use the chosen working config, including edits made before saving the protocol. Saving keeps that same working copy and its settings from the test session. Close the game after testing so the engine can finish writing its settings.

Leaving a new or replacement config draft without saving lets the app clean up its unused files. Saved configs and configs still in use by a running game are retained. Editing an existing working file or playing with shared settings writes to those settings directly; closing the protocol editor does not undo those file changes.

## Replace or restore a config

Open **Adjust → Advanced → Source port config**. Existing private configs default to **Keep this protocol’s current config**. Adding or removing mods does not automatically replace that config with a new template.

Choose a different starting point to prepare a replacement, then **Save Changes** to keep it. The previous private config is retained in the protocol's history. Switching to shared settings also retains the previous private config.

When available, **Restore previous config** brings back the previous working config. Review it and use **Save Changes** to keep the restored selection. This restores a previous config file; it does not rewind individual in-game setting changes made within that file.

If you change to a different source-port family, replace a private config labelled for the old family before continuing. Choose compatible settings for the new engine.

## Check the launch command

Enable **Settings → General → Launch behaviour → Launch Preview** to inspect the command below the protocol form. A private config is passed with `-config`. Until the working file is prepared, the preview indicates that it is pending.

Remove any manually entered `-config` argument from the base game's arguments or the protocol's launch parameters when using a private config. The app supplies that argument itself and rejects competing config paths.

## Store and share your settings

Private configs and stored templates live in `~/.config/uac/data/cfgs/`. New working filenames use the protocol label, with a numeric suffix when needed to avoid collisions. The protocol's **Save Directory** is separate: it controls saved games, not engine settings. New automatic save-folder suggestions also avoid names already in use; manually entered paths are your choice.

Include the config directory as well as protocol definitions and saves in a backup. **Settings → Paths → Mod configurations** holds the protocol definitions and managed mod files; changing it does not move the engine config directory.

To share settings, close the game and use **Adjust → More → Export protocol…**. The export includes a snapshot of the active private config, including settings the engine saved during play. Shared source-port settings are not included. See [Sharing and Importing Protocols](/guides/sharing-protocols/) for importing the creator's settings or choosing your own.
