# TFD Mod Menu

An unofficial Windows menu for **TFD Offline solo play**. Try a creator build, tune your gear and customize your Descendant from the F8 overlay. Back up your solo profile before editing. Keep the menu out of official online and multiplayer sessions.

**[Download the latest release](https://github.com/matt090-0/TFD-Mod-Menu/releases/latest)** · [All releases](https://github.com/matt090-0/TFD-Mod-Menu/releases)

Under **Assets**, choose the ZIP whose name starts with `TFD-Mod-Menu-Public-`. GitHub’s **Source code** archives contain only the repository documentation.

**[Join the TFD Mod Menu Discord](https://discord.gg/4FbtSqK6Hh)** for installation help, build ideas, bug reports and release news.

## Public 8.1.1

The 15 helpers are now compiled Windows modules. The menu checks them before connecting to TFD Offline. No separate Python installation, build tools or online activation are needed.

**Free for personal use.** Copyright © 2026 matt090-0 in the original menu code and documentation. Use **Guide → Licence → Copy official link** to share the project. No reuploads, repacks or resale. Read the [personal use licence](LICENSE.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt).

## Inside the menu

- **Live cosmetics** — Browse 3,265 customizations, including 150 emotes and past Battle Pass items. In **F8 → Items → Cosmetics**, filter by wearer or pass, then select **Give live**. Review one item or every missing match across all pages before choosing **Back up and give**. Equip items in game. Pass progress stays unchanged.
- **Five-tab F8 overlay** — Click Wallet, Progress, Weapons, Items or Tools. Press **Q** or **E** to cycle through the tabs. The Full edition includes the Ion logo, 37 Descendant portraits and artwork for gear, modules, supplies and cosmetics. Use **Scale** to resize the menu or **Ctrl + 0** to reset it.

## What you can do

| Tool | Features |
| --- | --- |
| **Meta builds** | Compare 111 credited builds across 37 Descendant forms. Choose **Creator rolls** or **Max red** where available, review gear and Arche paths, then equip. The menu tests preset switching and marks the preset’s gear as favorites. |
| **Gear Forge** | Create, clone or edit weapons, reactors and external components. Adjust Transcendent effects, tune cores and save or import gear plans. Use **Clone** to keep your original. |
| **Reactors + parts** | Choose **Missions** or **Colossus** for your Descendant. Preview a level 100 Ultimate reactor at +5 and four matching components with eight Grade X cores before adding them to your bag. |
| **Limit Break** | Preview boosts from 2× to 100× on supported stats and cores, or enter individual values. The game can cap or ignore unusual rolls. |
| **Modules and sockets** | Edit red Ancestor rolls live, adjust Trigger effects and rank up skill modules. Turn on **Keep level** before using a catalyst to retain Descendant level or weapon proficiency when changing a socket. |
| **Wallet and XP** | Add any of the seven currencies, bank Mastery XP through MR 40, level the active Descendant and raise equipped weapon proficiency. Complete Mastery promotions at Prime Hands in Albion. |
| **Items and Spawner** | Give all nine EX-P bottles, Fellow supplies, catalysts and Transcendent Trait Element. Add a quantity to each material or top up to a target. Set a minimum rarity for eligible new drops and spawned gear. |
| **Research, storage and seasons** | Finish active research timers, auto-expand inventory space and add Inversion or Battle Pass XP. Collect rewards in game. |
| **Save editor** | With the game closed, unlock missing Descendants, fill collection gaps, open map areas, edit Arche boards, adjust reward multipliers and manage backups. |

The build library was reviewed on 20 December 2026. Open **Creator & guide** to see the original sources and offline adaptations. Combat launch tests are experimental. Universal infinite ammo, invulnerability and unlimited abilities remain unconfirmed.

## Install or upgrade

**v8.1.1 Full edition** requires Windows x64, .NET Framework 4.8 and a working default solo profile in **TFD Offline 0.7.3** with Steam build **27471502** (revision **786341**). Install the game and TFD Offline separately. The menu uses the Python runtime bundled with TFD Offline.

1. Close the game, launcher and older menus. Use **Extract All** to unpack the entire player ZIP into a fresh folder outside the game and server. Keep all 15 .pyd files beside `TFD Mod Menu.exe`.
2. Open `TFD Mod Menu.exe`. The app is unsigned. Keep Windows protection enabled and stop if it flags the file. Read the first-run licence. Choose **I agree** to continue or **Exit** to close.
3. Check the detected path. If needed, choose **Browse** and select the TFD Offline folder containing `app`, `backend` and `runtime`. Wait for **Solo save ready**.
4. Select **Save editor → Backups → Back up now → Create backup**. Verify that the new entry appears before editing.
5. Choose **Return to menu → Play with mods**. Enter your solo world and press **F8**. Look for **In solo world**. Press **Esc** to hide the menu.

> [!WARNING]
> Press **F8** on its own to open the menu. **Ctrl + F8** immediately adds all seven currencies.

## Recovery and help

Close the game and open **Save editor → Backups** to restore a snapshot. Restoring rolls back the **entire solo profile**, including any progress since that backup.

Open **Guide** in the menu or read `START HERE.txt` and `Guide/Quick Start.pdf` in the ZIP. See `Guide/Build Credits.txt` for the original build authors and links. The public edition has no update checker. Use the latest release link above to check for updates.
