# ![MechAssault Community Launcher](screenshots/banner.png)

# MAC Launcher for macOS

**[Download the Mac beta ZIP](https://github.com/asbestosx/mac-launcher-releases/releases/download/macos-v0.1.6-beta/MACLauncher-0.1.6-macOS-arm64.zip)** · [Release notes](https://github.com/asbestosx/mac-launcher-releases/releases/tag/macos-v0.1.6-beta) · [Setup](#install-the-launcher) · [Screenshots](#screenshots) · [Play online](#play-online-with-xlink-kai) · [Quick fixes](#quick-fixes) · [Windows](README.md#windows-x64)

**0.1.6 Beta · Apple silicon · macOS 14 or later**

Play **MechAssault** and **MechAssault 2: Lone Wolf** on your Mac. Pick violet **Solo** for a quick controller test or green **XLink Kai** to join friends. One game is enough to start. Solo works without Kai or a Discord account.

**[MechAssaultCommunity.com](https://mechassaultcommunity.com/)** · [Game Night schedule](https://mechassaultcommunity.com/#nights) · [Your first Game Night](https://mechassaultcommunity.com/#first-night)

## Install the launcher

1. Open ** → About This Mac**. Look for an Apple M-series chip and macOS 14 or newer. Intel Macs can’t run this build.
2. Download **[MACLauncher-0.1.6-macOS-arm64.zip](https://github.com/asbestosx/mac-launcher-releases/releases/download/macos-v0.1.6-beta/MACLauncher-0.1.6-macOS-arm64.zip)**. If Safari already extracted it, look in Downloads for **MACLauncher**. Otherwise, double-click the ZIP in Finder.
3. Move **MACLauncher.app** to Applications or a local folder. Open it and look for **BETA / 0.1.6** in the lower right. Choose **Setup**.

> [!IMPORTANT]
> This experimental beta has an ad hoc signature. Apple hasn’t verified the developer or notarized the app. If macOS blocks it, check that you downloaded it from [this release](https://github.com/asbestosx/mac-launcher-releases/releases/tag/macos-v0.1.6-beta) and read [Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445). Only proceed if you trust the download. Leave your Mac’s security protections on.

## Your first game

You’ll need [xemu for macOS (Universal)](https://xemu.app/docs/download/), your [Xbox system files](https://xemu.app/docs/required-files/) and at least one [playable Xbox game image](https://xemu.app/docs/disc-images/). The launcher ZIP includes the Field Manual. It doesn’t include an emulator, games, Xbox firmware or a virtual hard drive.

**Already playing in xemu?** Save and quit xemu with **⌘Q**. Back up your drive and matching EEPROM together. In **Setup**, use **Find existing setup**, choose the folder and review the matches before selecting **Use these matches**. If you see several choices, select the right file yourself.

| Player Setup | What to do |
| --- | --- |
| **1 · Choose games** | Select MA1, MA2 or both. You can add the other later. |
| **2 · Set up xemu** | Unzip xemu and drag it to Applications. Select the app, your MCPX 1.0 boot ROM and compatible Xbox BIOS. Starting fresh? Extract the [blank drive](https://xemu.app/docs/required-files/), select the `.qcow2` file and leave EEPROM blank. |
| **3 · Add games** | Choose the folder containing your complete `.iso` or `.xiso` files. **Add MA1** or **Add MA2** can copy a game into the folder. Extract any game ZIP first. |
| **4 · Test launch** | Connect your controller before opening xemu. Choose **Test MA1** or **Test MA2**. On a modded disc, press **Down** once, then **A** to choose the mod. Try both sticks, the triggers, pause and sound. Save and quit xemu with **⌘Q**. |
| **5 · Play online** | You can finish setup and play Solo now. To join friends, install Kai, select its app in Setup and follow the [online steps](#play-online-with-xlink-kai). |

## Play online with XLink Kai

1. [Download XLink Kai](https://www.teamxlink.co.uk/download) and follow Team XLink’s [Mac installation steps](https://www.teamxlink.co.uk/wiki/Installing_on_macOS) and [xemu network guide](https://www.teamxlink.co.uk/wiki/Xemu_XLink_Kai_Setup). The Mac installer is labeled **x86_64**. Review the **ChmodBPF** network capture permission before installing it.
2. Ask the host which game, mod, title update and maps they’re using. Open **Mods → Verify** and match the version below. Compare the title update and maps separately.
3. Choose **XLink Kai** and click **Play with Kai** on the game your host chose. If Kai opens a browser, sign in there once, wait for the lobby, then return to the launcher and choose **Continue**.
4. Check the arena. If you need to change it, use **Arena guide → Open arena in Kai** or select it manually under **Xbox → Third Person Shooter**.
5. Choose the mod at the disc menu. Go to **Multiplayer → System Link**, select your profile and find your host on the **Games List**. In MA2, select **Join Game** first.

| Game | Mod version | Select at the disc menu | Kai arena |
| --- | --- | --- | --- |
| MechAssault | Rebalance 1.3.1 | MechAssault Mod | MechAssault → Rebalance Mod |
| MechAssault 2: Lone Wolf | Base Mod 0.2 | MechAssault 2 Mod | MechAssault 2 - Lone Wolf |

**Switching games?** Save and quit xemu with **⌘Q**. Leave Kai running and press the other game’s green button. Check the new arena before looking for the host. A confirmed room alone doesn’t tell you whether someone is hosting.

## Screenshots

Select any image to enlarge it. These views use the Mac beta interface with sample player names, activity and setup status.

| Your games | Player Setup |
| --- | --- |
| [![Both game cards show verified mods with green Play with Kai buttons.](screenshots/macos/games.jpg)](screenshots/macos/games.jpg) | [![Choose one or both games, or find an existing setup.](screenshots/macos/setup.jpg)](screenshots/macos/setup.jpg) |

| Mech Wheel | Community |
| --- | --- |
| [![A sample spin lands on Prometheus and opens its MA1 Rebalance profile.](screenshots/macos/mech-wheel.jpg)](screenshots/macos/mech-wheel.jpg) | [![Local game times, sample voice room activity and video links.](screenshots/macos/community.jpg)](screenshots/macos/community.jpg) |

| Field Manual · Mad Cat | Match Generator |
| --- | --- |
| [![Compare the Mad Cat’s stats and loadout in the MA1 Field Manual.](screenshots/macos/mad-cat.jpg)](screenshots/macos/mad-cat.jpg) | [![Plan a five-round team game with a lobby of eight.](screenshots/macos/match-generator.jpg)](screenshots/macos/match-generator.jpg) |

| MA1 team spawns · Snowbound | MA2 tactical map · Over the Falls |
| --- | --- |
| [![Snowbound starting positions by team color for Team Destruction.](screenshots/macos/snowbound.jpg)](screenshots/macos/snowbound.jpg) | [![Check team starts and nearby units in Team Last Man Standing.](screenshots/macos/tactical-map.jpg)](screenshots/macos/tactical-map.jpg) |

| Games & Mods | Arena guide |
| --- | --- |
| [![Select or verify the game images for MA1 and MA2.](screenshots/macos/mods.jpg)](screenshots/macos/mods.jpg) | [![Find the Rebalance Mod arena and select the mod at the disc menu.](screenshots/macos/arena.jpg)](screenshots/macos/arena.jpg) |

| Graphics | Mac Updates |
| --- | --- |
| [![Choose official OpenGL or review the separate Vulkan preset.](screenshots/macos/graphics.jpg)](screenshots/macos/graphics.jpg) | [![The Mac update panel with automatic checks off.](screenshots/macos/updates.jpg)](screenshots/macos/updates.jpg) |

| Diagnostics | Player Help |
| --- | --- |
| [![Local checks for game versions, controller, saves and Kai.](screenshots/macos/diagnostics.jpg)](screenshots/macos/diagnostics.jpg) | [![Steps to take if Kai freezes or opens twice.](screenshots/macos/help.jpg)](screenshots/macos/help.jpg) |

## Game night tools

- **Field Manual** works offline. Compare mechs, check where teams start or open the **Match Generator** to plan a rotation.
- **Mech Wheel** uses the 39-mech MA1 Rebalance roster. Choose **Connect Discord**, run `/launcher` in the [community server](https://discord.gg/tEsCbNUvwp) and open **Connect this PC** from the private reply on your Mac. **Connect this Mac** moves your launcher link to this computer. **Spin & Post** shares every roll publicly in **#mechassault-1**.
- **Community** shows game nights in your local time. Check Discord for schedule changes. Public voice counts may be incomplete.
- **Mods** can verify an existing copy. If you have an original game, **Build mod** creates a separate image using a supported download or mod ZIP. Keep the original and allow several GB of free space.

## Quick fixes

Start with **Diagnostics → Run checks**. Choose **Troubleshoot** or press **⌘/** to search Player Help. You can run checks with both xemu and Kai closed.

| What happened? | Try this first |
| --- | --- |
| macOS won’t open the launcher | Check the [first-launch notice](#install-the-launcher). If macOS reports damage or malware, stop and ask for help. |
| Setup won’t continue or xemu opens machine settings | Check the prompt beside **Continue**. Choose the extracted xemu app, boot ROM, BIOS and unzipped drive separately. |
| My game is missing or says Solo only | Choose the folder directly containing the game, click **Rescan** and select the right copy. Use **Mods → Verify** to check the online build. |
| The controller doesn’t respond | Save and quit xemu. Check **System Settings → Bluetooth** for **Connected**. Relaunch the game and check **Settings → Input → Port 1** in xemu. |
| Kai froze or opened twice | Choose **Hide Kai here** if the embedded view freezes. Sign in once in the browser Kai opened, wait for the lobby and choose **Continue** in the launcher. If needed, save, quit xemu and quit the Kai engine before trying again. |
| I can’t see the host | Confirm a System Link lobby is open. Compare arena, mod, title update and maps. In Kai **Metrics**, watch the Xbox listing and outbound traffic as you leave the Games List, wait ten seconds and re-enter. |
| Gameplay or audio stutters | Compare the same scene in Solo at 1× resolution. Close other demanding apps. Review the Graphics notes below before switching. |
| My profile is missing | Check your game, mod and Graphics preset. Quit xemu after saving. Use **Diagnostics → Show saves** to locate your current folder before creating another profile or replacing files. |

## Graphics and saves

Start with official xemu and **OpenGL**. **Vulkan 1×** is an optional third-party build of xemu-macos 0.16.10 with no verified Apple developer identity. Review the warning under **Graphics** before choosing it.

The first Vulkan launch copies your current drive and controller mapping. After that, **Player** (OpenGL) and **Vulkan Player** keep **separate progress**. Switch back to the previous preset to find its saves. Back up each folder with xemu closed.

## Updates and feedback

For public Mac updates, check [Releases](https://github.com/asbestosx/mac-launcher-releases/releases) for the newest **macOS** entry. You can leave **Updates** off. Save, quit xemu and close the old launcher. Extract the new ZIP into a separate local folder and keep your previous app until you’ve tried the new version.

**Beta status** · Testing has focused on one M4 Pro MacBook. Earlier builds ran both games and connected with Windows players. A full first-time setup on another Mac, live matches on 0.1.6 and building both mods from original discs still need confirmation.

**Need help?** [Join the community Discord](https://discord.gg/tEsCbNUvwp) and message **Asbestos** privately. Include your launcher version, MA1 or MA2, Solo or Kai, and where you got stuck. **Help → I still need help → Copy support summary** copies a report for you to review. Nothing is sent automatically. Leave out passwords, sign-in links, serial numbers, Xbox files and saves.
