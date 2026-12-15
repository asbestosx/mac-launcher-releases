# ![MechAssault Community Launcher](screenshots/banner.png)

Play **MechAssault** and **MechAssault 2: Lone Wolf** with xemu. Choose your computer to get started.

| Platform | Download | Player guide |
| --- | --- | --- |
| **Windows x64** | **[Download for Windows x64](https://github.com/asbestosx/mac-launcher-releases/releases/latest)** | [Install](#install-the-launcher) · [Screenshots](#screenshots) · [Quick fixes](#quick-fixes) |
| **macOS 14+ · Apple silicon** | **[Download for Mac · 0.1.6 Beta](https://github.com/asbestosx/mac-launcher-releases/releases/tag/macos-v0.1.6-beta)** | [Install](macOS.md#install-the-launcher) · [Screenshots](macOS.md#screenshots) · [Quick fixes](macOS.md#quick-fixes) |

## macOS beta

If **About This Mac** shows an Apple M-series chip, start with the **[Mac player guide](macOS.md)**. It covers the first-launch security prompt, controller setup, Solo and XLink Kai. This experimental build is for Apple silicon only.

<details>
<summary>Preview the Mac launcher</summary>

[![Mac game cards for MechAssault and Lone Wolf with Play with Kai selected.](screenshots/macos/games.jpg)](macOS.md#screenshots)

[See all 14 Mac screenshots](macOS.md#screenshots)

</details>

## Windows x64

**[Download for Windows x64](https://github.com/asbestosx/mac-launcher-releases/releases/latest)** · [Install](#install-the-launcher) · [Already playing?](#already-using-xemu) · [Play online](#play-online-with-xlink-kai) · [Help and feedback](#help-and-feature-requests)

Play **MechAssault** and **MechAssault 2: Lone Wolf** on Windows with xemu. Launch either game in Solo or join friends on XLink Kai.

Under **Assets**, download the file ending in **-Windows.zip**. Extract the entire ZIP and open **MACLauncher.exe**.

## Screenshots

**Games** shows both games, installed mods and your launch mode. Green means XLink Kai. Violet means Solo.

[![MA1 and MA2 are ready to play with XLink Kai selected. Switch to Solo in the upper right.](screenshots/games.png)](screenshots/games.png)

Select a screenshot to enlarge it. These examples use sample player names and activity in version 0.3.23.

| Mech Wheel | Community |
| --- | --- |
| [![A sample spin lands on Prometheus and shows its class, loadout and equipment.](screenshots/mech-wheel.png)](screenshots/mech-wheel.png) | [![Sample Game Night broadcast and Discord voice rooms, with a shortcut to join each room.](screenshots/community.png)](screenshots/community.png) |

| Field Manual · Mad Cat | Team Spawns · Snowbound |
| --- | --- |
| [![The Mad Cat in MA1 Rebalance 1.3.1, with its mass, top speed, heat capacity, cooling rate and loadout.](screenshots/mad-cat.png)](screenshots/mad-cat.png) | [![Blue and Green start as close as 194 map units on Snowbound. Red and Blue have 1,215 units between their nearest starts.](screenshots/snowbound.png)](screenshots/snowbound.png) |

**Hosting a 4v4?** On Snowbound in Team Destruction, Blue and Green can start just **194 map units** apart. With Red and Blue, the nearest starts are **1,215** units apart. Check the map before you pick colors.

## What you can do

| Open | What you'll find |
| --- | --- |
| **Games** | Launch either game. Violet means **Play Solo**. Green means **Play with Kai** and requests the selected game's arena. A checkmark shows which mode you picked. |
| **Setup** | Find xemu, both games and XLink Kai on your PC, review the matches or start a new setup, create a desktop shortcut and check for launcher updates. |
| **Mod updates** | Compare installed versions with the latest releases, read changes, build a separate copy and switch back to a backed-up mod. |
| **Field Manual** | Compare mechs and builds, check map lineups, and explore spawn points, pickups and objectives by mode. The manual works offline. |
| **Match Generator** | Inside the Field Manual, plan a map rotation, split players into teams and suggest starting positions. The plan doesn't change your game. |
| **Community** | Find players, check Discord voice activity, see upcoming Game Nights and watch community videos. |
| **Mech Wheel** | Link Discord if you'd like to roll a random MA1 mech. Rolls post publicly in **#mechassault-1**. |
| **Diagnostics** | Check game files, controller and network status, review the last arena request or search for a symptom. |

In **Field Manual → MA1 Maps → Team Spawns**, pick a map and compare two team colors before assigning teams. In **MA2 Maps → Tactical Map**, turn on Red and Blue starts. The closest pair of starts helps you spot a crowded opening. Distance alone can't tell you whether terrain blocks the view.

The interactive maps use [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). If it’s unavailable, the classic manual opens instead.

## Before you start

Use a Windows x64 PC with .NET Framework 4.8. Connect your controller before starting xemu. A new setup needs the following files from your own Xbox and games. The launcher ZIP contains no games, Xbox firmware or saves.

| What you need | Where it goes in a new setup |
| --- | --- |
| MCPX boot ROM, usually `mcpx_1.0.bin` | `Xemu\BIOS` |
| A compatible Xbox BIOS, such as `Complex_4627v1.03.bin` | `Xemu\BIOS` |
| A full Xbox data-partition image in `.iso` or `.xiso` format for each game you want to play | `Xemu\Games` |

**Install xemu** downloads the emulator and a blank virtual Xbox drive for new players. Already have a working drive? Keep it. Your saves may be on `xbox_hdd.qcow2`. Back it up with xemu closed before moving your setup.

See xemu's [required files](https://xemu.app/docs/required-files/) and [disc image guide](https://xemu.app/docs/disc-images/). A ZIP, a standalone mod, a bonus disc or a raw disc dump won't work as a game image. Renaming a file doesn't convert it.

## Install the launcher

1. Download the **Windows ZIP** from [Releases](https://github.com/asbestosx/mac-launcher-releases/releases/latest). Close any older launcher, including its tray icon.
2. Right-click the ZIP and select **Extract All**. Use a writable local folder outside OneDrive, such as `C:\Games\MACLauncher`. Keep all extracted files together.
3. Open the extracted folder and double-click **MACLauncher.exe**. Keep Windows protections on. This build has no Windows publisher signature. The launcher verifies its own signed update notices and ZIP checksums.
4. Once it opens, **Setup → Create shortcut** adds a desktop shortcut. Leave the launcher folder where it is.

### Already using xemu?

You can keep your existing installation and Xbox drive. If you’re updating an older launcher, choose **Setup → Updates → Check now** and install 0.3.23 or later.

1. **Find your files.** On a fresh setup, open **MACLauncher.exe** and let it search. If you've already used MAC Launcher, choose **Setup → Game images → Find existing setup**.
2. **Check the matches.** Review the paths for xemu, MA1, MA2 and XLink Kai. If you have multiple copies, select **Choose** beside an item to switch copies. Check the mod version for each game. One game is enough to start.
3. **Save your choices.** Select **Use my existing setup**. If something essential is missing, select **Use matches and continue** and follow the remaining steps. **Set up manually** skips the suggestions. The search leaves your game files, xemu settings and saves in place.
4. **Play.** Close any running xemu window first. On **Games**, choose **Solo** or **XLink Kai**. For online play, sign in through Kai and check the [online steps](#play-online-with-xlink-kai) if needed.

**Missing a match?** The search checks running apps, desktop shortcuts, xemu's last disc and common local folders such as `Games`, `Emulators` and `Xbox` on other drives. It skips network locations and cloud-only files. For a custom installation, use **Setup → Locate xemu** or **Locate Kai**. Under **Game images**, choose each game directly or select **Set up folders → Choose existing**, review the matches and select **Use files**.

## Play your first game

1. **Choose your games.** Pick MA1, MA2 or both. If the guide isn't open, choose **Setup → Guided setup** or **Resume setup**.
2. **Set up folders.** Select **Set up folders → Create folders** and choose a local location. File Explorer opens the new **Xemu** folder. Put your extracted files in **BIOS** and **Games** as shown above.
3. **Check the matches.** Select **Scan and verify**. Review the filenames and select **Use files**. If two images match, choose the one you want. Continue with the setup button for your selected game or games.
4. **Set up xemu.** Choose **Install xemu** for a new installation. After it finishes, select **Recheck** if needed. Continue to **Add games** or **Review game**.
5. **Pick a game image.** A base game is fine for Solo. For Game Night, check the host's version. If you need a mod, choose **Build** beside the game, give the copy a new filename and confirm. Keep the unmodified original.
6. **Test launch.** Choose **Test launch**, then **Launch MA1** or **Launch MA2**. If a mod menu appears, choose **MechAssault Mod** or **MechAssault 2 Mod** and press **A**. Check that you can move through the main menu.
7. **Close xemu** and select **Finish in solo mode**. On **Games**, both the checkmark and **Play Solo** confirm your selection. You can add the other game later.

## Play online with XLink Kai

Solo works without Kai, Npcap or a Discord account. For online play, first confirm that the game reaches its menu in Solo.

1. Choose **Set up online play** in the guide or select **XLink Kai** on **Games**.
2. Install [Npcap](https://npcap.com/#download) with **WinPcap API-compatible Mode** checked. Install [XLink Kai for Windows](https://www.teamxlink.co.uk/download). Return to the launcher and choose **Recheck**. If needed, select **Locate Kai** and choose `kaiEngine.exe`.
3. [Create an XTag](https://teamxlink.co.uk/u/register) if needed, verify your email and sign in through Kai. Leave it running. The green launcher color shows your chosen mode. The **XLink Kai** tile at the bottom shows sign-in status separately.
4. Match the host's game and mod version. Choose **Launch with Kai** in the guide or **Play with Kai** on the game card. Check the path to Kai if prompted.
5. In Kai, open **Game Arenas → Xbox → Third Person Shooter** and check the room below. In the game, open **Multiplayer → System Link** and select your profile. For MA2, choose **Join Game**. Select a host from the list.

| Game | Game Night build in 0.3.23 | Kai arena |
| --- | --- | --- |
| MechAssault | Rebalance 1.3.1 | MechAssault → Rebalance Mod |
| MechAssault 2: Lone Wolf | Base Mod 0.2 | MechAssault 2 - Lone Wolf |

**Switching games?** Close xemu, leave Kai open and press **Play with Kai** on the other game. If the old room stays open, use **Arena guide → Open arena** on the correct card.

## Updates and backups

- **Launcher updates** are checked at startup by default. Choose **Update & restart** after closing xemu, or **Remind me later** to wait 24 hours. The gold **Update launcher** button stays on Games. Use **Setup → Updates → Check now** anytime. An existing folder override can be changed with **Use GitHub**. No GitHub account is needed.
- **Mod updates** have a separate toggle under **Games → Mod updates**. Select MA1 or MA2 to read release notes. A gold button on a game card identifies an available update. Check with your host before changing builds.
- **To update a mod**, close xemu and choose **Update mod**. Select the unmodified game if asked, then a new filename. Allow room for the download, backup and new copy. The launcher verifies a copy of the selected mod in **MAC Backups** beside the new image. To return to it, choose **Mod updates → Use backup**.
- You can turn off either automatic check separately. You approve each installation. Keep a separate backup of your saves.

## Quick fixes

| If you see this | Try this first |
| --- | --- |
| The launcher won't open or a DLL is missing | Extract the entire Windows ZIP again to a new local folder. Open `Troubleshooting.txt` and search with **Ctrl+F**. |
| A game isn't detected | Extract the image, check that it's a full Xbox XISO, then use **Setup → Game images** to choose it directly. |
| The controller doesn't respond | In xemu, open **Machine → Input → Port 1** and select the controller. Test **A** at the main menu. |
| The games list is empty | Confirm a host is online, check the arena and build, then keep System Link open. Check **Kai → Metrics → Found Consoles** for **Configured OK**. See the [xemu and Kai guide](https://www.teamxlink.co.uk/wiki/Xemu_XLink_Kai_Setup). |
| An update can't replace linked files | Close the launcher. Extract a fresh copy outside synced folders and create a new shortcut. Leave your game and save folders in place. |

## Help and feature requests

**[Join the MechAssault Community Discord](https://discord.gg/tEsCbNUvwp)** and send **Asbestos** (the server owner) a private message. Feature requests, bug reports and setup questions are welcome.

- **Idea** · Tell Asbestos what you'd like to do, where you'd expect to find it and how it would help.
- **Bug or setup question** · Include your launcher version, MA1 or MA2, Solo or Kai, the last button you clicked and what happened. If the launcher won't open, a short description is enough.
- **Optional report** · Choose **Feedback** or press **Ctrl+Shift+F**. Review **Preview report**, remove any personal details, then **Copy report** or **Save PNG**. Paste or attach it in your Discord message. Nothing is sent automatically.

Please keep passwords, private links, game images, firmware and save files out of reports.
