# TFD Mod Menu

An unofficial Windows menu for **TFD Offline 0.7.3**. Edit your local solo save, try new builds on cloned gear, and restore a backup if you want to roll back a change. Keep this tool out of online and multiplayer sessions.

**[Download the public v7.1.0 ZIP](https://github.com/matt090-0/TFD-Mod-Menu/releases/download/v7.1.0/TFD-Mod-Menu-Public-7.1.0.zip)** · [All releases](https://github.com/matt090-0/TFD-Mod-Menu/releases)

**[Join the TFD Mod Menu Discord](https://discord.gg/4FbtSqK6Hh)** for installation help, build ideas, bug reports and release news.

Choose `TFD-Mod-Menu-Public-7.1.0.zip` under **Assets**. GitHub’s automatic source archives contain the repository documentation. The player ZIP includes the menu, its helpers and an illustrated setup guide.

## What you can do

- **Gear Forge** — Create, clone or edit weapons, reactors and external components. Adjust Transcendent effects individually or link them back to their point groups.
- **Limit Break** — Preview boosted rolls, change values by hand or adjust only the cores on supported gear. The game may cap custom values.
- **Modules** — Edit Trigger and Ancestor rolls, search red skill modules by Descendant, and adjust fixed-effect cards by rank. Editing a stack affects every copy in it.
- **Builds and progression** — Browse 111 credited build options across 37 Descendant forms, manage presets, and edit XP, materials and currencies.

## Before you start

Use **Windows x64**, **.NET Framework 4.8**, and a working TFD Offline 0.7.3 solo profile for Steam build **27471502**, revision **786341**. The game and offline server are separate downloads. The public menu is unsigned and has no update checker.

## Installation

1. Close the game, launcher and other menu windows. Right-click the player ZIP and choose **Extract All**. Use a fresh folder outside the game and server. Leave all 14 Python files beside `TFD Mod Menu.exe`.
2. Open `TFD Mod Menu.exe` and check the detected folder. If needed, click **Browse** and select the TFD Offline folder containing `app`, `backend` and `runtime`. Wait for **Solo save ready**.
3. Select **Save editor → Backups → Back up now → Create backup**. Verify the new entry before editing.
4. Choose **Return to menu → Play with mods**. Enter your solo world and press **F8** to open the menu.

> **Use F8 on its own.** Ctrl + F8 immediately adds all seven currencies.

For step-by-step help, open `START HERE.txt` or `Guide/Quick Start.pdf` in the extracted folder. For build sources, see `Guide/Build Credits.txt`.

## Recovery

Close the game, open **Save editor → Backups**, and review the selected backup. Restoring it rolls back the whole solo profile to that point.
