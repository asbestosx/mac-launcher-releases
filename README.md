# ![MechAssault Community Launcher](screenshots/banner.png)

Play **MechAssault** and **MechAssault 2: Lone Wolf** with xemu. Choose your computer to get started.

| Platform | Download | Player guide |
| --- | --- | --- |
| **Windows x64** | **[Download for Windows · 0.6.0 (ZIP)](https://github.com/asbestosx/mac-launcher-releases/releases/download/v0.6.0/MACLauncher-0.6.0-Windows.zip)** | [Install](#install-the-launcher) · [Screenshots](#screenshots) · [Quick fixes](#quick-fixes) |
| **macOS 14+ · Apple silicon** | **[Download for Mac · 0.1.6 Beta](https://github.com/asbestosx/mac-launcher-releases/releases/tag/macos-v0.1.6-beta)** | [Install](macOS.md#install-the-launcher) · [Screenshots](macOS.md#screenshots) · [Quick fixes](macOS.md#quick-fixes) |

**[MechAssaultCommunity.com](https://mechassaultcommunity.com/)** · [Game Night schedule](https://mechassaultcommunity.com/#nights) · [Your first Game Night](https://mechassaultcommunity.com/#first-night)

## Watch MAC Launcher in action

<p align="center">
  <a href="https://www.youtube.com/shorts/H-o8yUbBNdY"><img src="screenshots/launcher-short.jpg" width="23.4%" alt="Watch the 30-second MAC Launcher trailer on YouTube. Nat gives us 30 seconds to land an Alpha Strike."></a>
  &nbsp;
  <a href="https://youtu.be/UqDctdfDyQ8"><img src="screenshots/launcher-walkthrough.jpg" width="74%" alt="Watch the 3:15 Windows walkthrough on YouTube. Set up xemu, troubleshoot XLink Kai and join Game Night."></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/shorts/H-o8yUbBNdY"><strong>▶ Trailer (0:30)</strong></a>
  &nbsp; · &nbsp;
  <a href="https://youtu.be/UqDctdfDyQ8"><strong>▶ Windows walkthrough (3:15)</strong></a>
</p>

These videos preview **MAC Launcher 0.6.1 for Windows**. In 0.6.0, you can still open Lobby with **Ctrl+L**, but the new XLink Kai player counts and on-screen chat shortcut aren’t available yet.

## macOS beta

If **About This Mac** shows an Apple M-series chip, start with the **[Mac player guide](macOS.md)**. It covers the first-launch security prompt, controller setup, Solo and XLink Kai. This experimental build is for Apple silicon only.

<details>
<summary>Preview the Mac launcher</summary>

[![Mac game cards for MechAssault and Lone Wolf with Play with Kai selected.](screenshots/macos/games.jpg)](macOS.md#screenshots)

[See all 14 Mac screenshots](macOS.md#screenshots)

</details>

## Windows x64

**[Download 0.6.0 for Windows (ZIP)](https://github.com/asbestosx/mac-launcher-releases/releases/download/v0.6.0/MACLauncher-0.6.0-Windows.zip)** · [What’s new](https://github.com/asbestosx/mac-launcher-releases/releases/latest) · [Help and feedback](#help-and-feature-requests)

- **First time?** [Check which files you need](#before-you-start), [install the launcher](#install-the-launcher) and [try a game in Solo](#play-your-first-game). You can add [online play](#play-online-with-xlink-kai) later.
- **Already use xemu?** [Find your existing setup](#already-using-xemu) to keep your games, settings and saves in place.
- **Already use MAC Launcher?** Close xemu. In the launcher, select **Setup → Updates → Check now**, then **Update & restart**. You don’t need a GitHub account.
- **Got a code from Discord?** Open **Mech Wheel**. [See where to paste your code](#connect-discord-for-mech-wheel).

## Community Lobby in 0.6.0

Open **Lobby** or press **Ctrl+L** on Windows. If you’ve already linked Mech Wheel, choose **Join lobby**. Otherwise, [link your PC with /launcher](#connect-discord-for-mech-wheel) and open Lobby again.

- **One shared conversation** · [#community-lobby](https://discord.com/channels/1563385310417657966/1582912483398516736) on Discord and the launcher share recent messages. Everyone with channel access can see what you send. MechAssault Command posts launcher messages under your Discord display name and includes your Discord user ID. Keep private details and link codes out of chat.
- **Find a game** · Choose **Looking to play** or draft an **MA1** or **MA2** invite. Press **Send** to post it. A recent invite offers a Play button for 30 minutes. After the game opens, choose the host in System Link.
- **Stay connected** · Closing the panel keeps you in the lobby. Use **Leave lobby** to end your session. Joining shows your Discord name to other lobby members. Sounds start muted. Lobby never reads or sends XLink Kai chat.
- **Counts** · The launcher count uses a new random session ID each time the app opens. It starts on. To opt out, clear **Include this launcher in the anonymous count** on the Lobby welcome screen. The lobby count shows only people who joined. Neither count measures how many players are in a match.

## Screenshots

These Windows examples show the 0.5.0 layout. Version 0.6.0 adds Lobby to the footer. Select any picture to enlarge it. Player names, folders and activity are examples.

On **Games**, choose **Solo** (violet) or **XLink Kai** (green) in the upper right. The checkmark shows which mode you picked. The **XLink Kai** tile at the bottom shows whether you’re signed in.

[![Both games are ready with XLink Kai selected. Each game has a Play with Kai button and a Check my setup link.](screenshots/games.png)](screenshots/games.png)

### Added in 0.5.0

| [Connect Discord for Mech Wheel](#connect-discord-for-mech-wheel) | [Join Game Night](#game-night) |
| --- | --- |
| [![Mech Wheel with the one-time Discord code box, Paste code and Connect Discord.](screenshots/link-discord.png)](screenshots/link-discord.png) | [![Game Night in progress with buttons to play Lone Wolf, join voice and open Community.](screenshots/game-night.png)](screenshots/game-night.png) |

| [Pick your reminders](#game-night) | [Find a fix or ask for help](#help-and-feature-requests) |
| --- | --- |
| [![Optional reminders for Game Night, streams and updates.](screenshots/notifications.png)](screenshots/notifications.png) | [![Get help offers shortcuts for game, controller and online issues.](screenshots/help.png)](screenshots/help.png) |

### Getting started

| Choose one game or both | Keep your existing setup |
| --- | --- |
| [![Choose a game to start, with buttons to set up folders and find an existing setup.](screenshots/welcome.png)](screenshots/welcome.png) | [![Review the suggested xemu, game and Kai files before saving your choices.](screenshots/existing-setup.png)](screenshots/existing-setup.png) |

| Test the game offline | Check your controller |
| --- | --- |
| [![Test launch lets you try the game menu and finish in Solo.](screenshots/test-launch.png)](screenshots/test-launch.png) | [![The controller test shows buttons lighting up, trigger levels and both sticks moving.](screenshots/controller.png)](screenshots/controller.png) |

### Playing online

| Install Npcap and Kai | Check your Kai browser tab |
| --- | --- |
| [![The Play online step lists both downloads and the Kai account link.](screenshots/online-setup.png)](screenshots/online-setup.png) | [![The launcher asks you to look for your player name in Kai and choose Check my setup.](screenshots/check-kai.png)](screenshots/check-kai.png) |

| Confirm your sign-in | Find your first match |
| --- | --- |
| [![Choose Yes, I'm signed in only if you see your player name and arena list.](screenshots/confirm-kai.png)](screenshots/confirm-kai.png) | [![Game Night check shows the room and the game menu to use after you confirm Kai.](screenshots/game-night-check.png)](screenshots/game-night-check.png) |

### Around the launcher

| Mech Wheel | Community |
| --- | --- |
| [![A sample spin lands on Prometheus and shows its class, loadout and equipment.](screenshots/mech-wheel.png)](screenshots/mech-wheel.png) | [![Sample Game Night broadcast and Discord voice rooms with shortcuts to join.](screenshots/community.png)](screenshots/community.png) |

| Field Manual · Mad Cat | Team Spawns · Snowbound |
| --- | --- |
| [![The Mad Cat in MA1 Rebalance 1.3.1, with its mass, top speed, heat capacity, cooling rate and loadout.](screenshots/mad-cat.png)](screenshots/mad-cat.png) | [![Blue and Green start as close as 194 map units on Snowbound. Red and Blue have 1,215 units between their nearest starts.](screenshots/snowbound.png)](screenshots/snowbound.png) |

**Hosting a 4v4?** On Snowbound in Team Destruction, Blue and Green can start just **194 map units** apart. With Red and Blue, the nearest starts are **1,215** units apart. Check the map before you pick colors.

## What you can do

| Open | What you'll find |
| --- | --- |
| **Games** | Launch either game. Violet means **Play Solo**. Green means **Play with Kai** and requests the selected game's arena. A checkmark shows which mode you picked. |
| **[Game Night](#game-night)** | On Games, see the next event in your time zone and launch the featured game when the event starts. |
| **[Setup](screenshots/setup.png)** | Find your games, xemu and Kai, create a shortcut, check for updates or turn on reminders, backups and Start with Windows. |
| **Mod updates** | Compare installed versions with the latest releases, read changes, build a separate copy and switch back to a backed-up mod. |
| **Field Manual** | Compare mechs and builds, check map lineups, and explore spawn points, pickups and objectives by mode. The manual works offline. |
| **Match Generator** | Inside the Field Manual, plan a map rotation, split players into teams and suggest starting positions. The plan doesn't change your game. |
| **Community** | Find players, check Discord voice activity, see upcoming Game Nights and watch community videos. |
| **Mech Wheel** | [Connect Discord](#connect-discord-for-mech-wheel) to roll a random MA1 mech. Each roll posts publicly in **#mechassault-1**. |
| **Diagnostics** | Check game files, controller and network status, review the last arena request or search for a symptom. |

In **Field Manual → MA1 Maps → Team Spawns**, pick a map and compare two team colors before assigning teams. In **MA2 Maps → Tactical Map**, turn on Red and Blue starts. The closest pair of starts helps you spot a crowded opening. Distance alone can't tell you whether terrain blocks the view.

The interactive maps use [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). If it’s unavailable, the classic manual opens instead.

## Before you start

**xemu** runs original Xbox games on your PC. **XLink Kai** lets you play with other people online through the game’s **System Link** menu. Start with Solo to make sure your game and controller work.

You’ll need a Windows x64 PC with .NET Framework 4.8. Connect your controller by USB or Bluetooth before opening xemu. For a new setup, bring the files below from your own Xbox and games. The launcher ZIP contains no games, Xbox firmware or saves.

| What you need | Where it goes in a new setup |
| --- | --- |
| MCPX boot ROM, usually `mcpx_1.0.bin` | `Xemu\BIOS` |
| A compatible Xbox BIOS, such as `Complex_4627v1.03.bin` | `Xemu\BIOS` |
| A full Xbox data-partition image in `.iso` or `.xiso` format for each game you want to play | `Xemu\Games` |

**Install xemu** downloads the emulator and a blank virtual Xbox drive for new players. Already have a working drive? Keep it. Your saves may be on `xbox_hdd.qcow2`. Back it up with xemu closed before moving your setup.

See xemu's [required files](https://xemu.app/docs/required-files/) and [disc image guide](https://xemu.app/docs/disc-images/). A ZIP, a standalone mod, a bonus disc or a raw disc dump won't work as a game image. Renaming a file doesn't convert it.

## Install the launcher

1. [Download the Windows ZIP](https://github.com/asbestosx/mac-launcher-releases/releases/download/v0.6.0/MACLauncher-0.6.0-Windows.zip). Close any older copy, including its icon by the clock.
2. Right-click the ZIP and select **Extract All**. Use a writable local folder outside OneDrive, such as `C:\Games\MACLauncher`. Keep all extracted files together.
3. Open the extracted folder and double-click **MACLauncher.exe**. Keep Windows protections on. This build has no Windows publisher signature. The launcher verifies its own signed update notices and ZIP checksums.
4. Once it opens, **Setup → Create shortcut** adds a desktop shortcut. Leave the launcher folder where it is.

**Want the launcher to start with your PC?** In [Setup](screenshots/setup.png), turn on **Start with Windows**. When you sign in, click the gold M by the clock to open the launcher. This leaves xemu and Kai closed. To keep the launcher available when you click X, turn on **Close to system tray**.

### Already using xemu?

You can keep your current installation and Xbox drive. [See how to review the files the launcher found](screenshots/existing-setup.png).

1. **Find your files.** On a fresh setup, open **MACLauncher.exe** and let it search. If you've already used MAC Launcher, choose **Setup → Game files → Find existing setup**.
2. **Check the matches.** Review the paths for xemu, MA1, MA2 and XLink Kai. If you have multiple copies, select **Choose** beside an item to switch copies. Check the mod version for each game. One game is enough to start.
3. **Save your choices.** Select **Use my existing setup**. If something essential is missing, select **Use matches and continue** and follow the remaining steps. **Set up manually** skips the suggestions. The search leaves your game files, xemu settings and saves in place.
4. **Play.** Close any running xemu window first. On **Games**, choose **Solo** or **XLink Kai**. For online play, sign in through Kai and check the [online steps](#play-online-with-xlink-kai) if needed.

**Missing a match?** The search checks running apps, desktop shortcuts, xemu's last disc and common local folders such as `Games`, `Emulators` and `Xbox` on other drives. It skips network locations and cloud-only files. For a custom installation, use **Setup → Locate xemu** or **Locate Kai**. Under **Game files**, choose each game directly or select **Set up folders → Choose existing**, review the matches and select **Use files**.

## Play your first game

Open the [first setup screen](screenshots/welcome.png). If the guide is closed, open **Setup → Guided setup** or **Resume setup**. Press **F1** for help with the current step or **F6** to move to the next action.

1. **Set up folders.** Select **Set up folders → Create folders** and choose a local folder. In the new **Xemu** folder, put both Xbox startup files in **BIOS** and your game file in **Games**. [Check the filenames](#before-you-start) if you’re unsure.
2. **Check the files.** Return to the launcher, select **Scan and verify**, review the matches and select **Use files**. Already picked a game on the first screen? Use **Scan folder** on the next screen to find your files.
3. **Set up xemu.** Choose **Install xemu** for a new installation. After it finishes, select **Recheck** if needed. Continue to **Add games**, **Review game** or **Review games**.
4. **Check your game.** One game is enough. If asked, select **Choose game file**. If you see **Continue with MA1 only** or **Continue with MA2 only**, you can use it to skip the other game. The original game works for Solo. For Game Night, match the host’s version. If you need a mod, choose **Build** beside the game, give the copy a new filename and keep the original.
5. **Check the controller.** Open [Test launch](screenshots/test-launch.png) and choose [Test buttons](screenshots/controller.png). Press and release **A**, squeeze and release both triggers, then move each stick and let it return to the center. When all five respond, select **Done**.
6. **Try the game.** Select **Launch MA1** or **Launch MA2**. If a mod menu appears, choose **MechAssault Mod** or **MechAssault 2 Mod** and press **A**. Try moving through the main menu with the D-pad. If it doesn’t move, see [Quick fixes](#quick-fixes).
7. **Close xemu** and select **Finish in solo mode**. On **Games**, look for the checkmark beside **Solo** and the **Play Solo** button. You can add the other game later.

## Play online with XLink Kai

Solo works without Kai, Npcap or a Discord account. For online play, first confirm that the game reaches its menu in Solo.

1. **Open [online setup](screenshots/online-setup.png).** Choose **Set up online play** in the guide or select **XLink Kai** on **Games**.
2. **Install the two programs.** [Npcap](https://npcap.com/#download) helps Kai find your game. Check **WinPcap API-compatible Mode** during installation. Next, install [XLink Kai for Windows](https://www.teamxlink.co.uk/download). Return to the launcher and choose **Recheck**. If needed, select **Locate Kai** and choose `kaiEngine.exe`.
3. **Sign in to Kai.** [Create a Kai account](https://teamxlink.co.uk/u/register) if you need one and verify your email. Your **XTag** is your Kai username. Open Kai from the Windows Start menu, sign in through its browser tab and leave it open.
4. **Check your setup.** Choose **Check my setup** for your game. If the launcher says [Check Kai in your browser](screenshots/check-kai.png), look for your player name and the arena list in Kai. If you see both, select **Check Kai → [Yes, I'm signed in](screenshots/confirm-kai.png)**. That answer applies only to this check.
5. **Launch the game.** Match the host’s game and mod version. Choose **Launch with Kai** in the guide or **Play with Kai** on the game card. In Kai, check the room under **Game Arenas → Xbox → Third Person Shooter** using the table below.
6. **Join a match.** In the game, open **Multiplayer → System Link** and select your profile. For MA2, choose **Join Game**. Select a host from the list. [Game Night check](screenshots/game-night-check.png) shows these steps for your game.

| Game | Game Night build | Kai arena |
| --- | --- | --- |
| MechAssault | Rebalance 1.3.1 | MechAssault → Rebalance Mod |
| MechAssault 2: Lone Wolf | Base Mod 0.2 | MechAssault 2 - Lone Wolf |

**Switching games?** Close xemu, leave Kai open and choose **Play with Kai** for the other game. If the room doesn't change, choose **Check my setup → Arena guide → Open arena** for that game.

**Is Kai blank or still showing the old room?** Save any unsent chat and press **Ctrl+R** once in the Kai tab. If the path at the top only says **Arena**, open **Game Arenas → Xbox → Third Person Shooter**, then choose the room in the table. [See the Lone Wolf arena guide](screenshots/arena-ma2.png).

## Game Night

The **Games** screen shows a countdown and times in **your time zone**. When the banner says **Game Night now**, choose **Play with Kai** for that game, **Join voice** to talk to other players or watch the stream if one is live. The banner follows the schedule. A host still needs to open a lobby.

| Day | Game | Eastern time |
| --- | --- | --- |
| Wednesday | Midweek Mayhem · MA2 | 7 PM to 9 PM |
| Friday | MA2 · Lone Wolf | 9 PM to 1 AM Saturday |
| Saturday | MA1 · Rebalance | 9 PM to 1 AM Sunday |

**Want a heads-up?** Choose **Setup → [Notifications](screenshots/notifications.png)**, pick **15 minutes before Game Night** or **When Game Night starts**, then **Save choices**. You can also choose alerts for livestreams and updates. Reminders start off and need the launcher open or running by the clock.

## Connect Discord for Mech Wheel

Already have a code? [Open Mech Wheel and look on the right](screenshots/link-discord.png). Skip to step 3.

1. Open **Mech Wheel → Open Discord**. In the [MechAssault Community server](https://discord.gg/tEsCbNUvwp), type `/launcher` and send the command.
2. Copy just the code from the private reply. Keep it to yourself. If three minutes have passed, run `/launcher` again and use the newest code.
3. Back in **Mech Wheel**, choose **Paste code** or type it into **Your one-time Discord code**, then choose **Connect Discord**. Linking this PC replaces your previous PC.
4. Check your Discord name. Linking alone posts nothing. Each **Spin the Wheel** or **Spin Again** shares a roll publicly in **#mechassault-1**. If a roll isn't confirmed, check the channel and use **Retry same roll**.

You can play both games without linking Discord. To switch accounts, choose **Unlink Discord**.

## Updates and backups

- **Launcher updates** are checked at startup by default. Choose **Update & restart** after closing xemu, or **Remind me later** to wait 24 hours. The gold **Update launcher** button stays on Games. Use **Setup → Updates → Check now** anytime. An existing folder override can be changed with **Use GitHub**. No GitHub account is needed.
- **Mod updates** have a separate toggle under **Games → Mod updates**. Select MA1 or MA2 to read release notes. A gold button on a game card identifies an available update. Check with your host before changing builds.
- **To update a mod**, close xemu and choose **Update mod**. Select the unmodified game if asked, then a new filename. Allow room for the download, backup and new copy. The launcher verifies a copy of the selected mod in **MAC Backups** beside the new image. To return to it, choose **Mod updates → Use backup**.
- **Save backups** are optional. In **Setup → Backups**, turn on **Back up after playing**. Start your game from the launcher and leave the launcher running until xemu closes and the backup finishes. It keeps the last three automatic copies of your Xbox drive on this PC. Allow space for four copies while the newest one is checked.
- You can turn off either automatic check separately. You approve each installation. Keep a separate backup of your saves.

## Quick fixes

| If you see this | Try this first |
| --- | --- |
| The launcher won't open or a DLL is missing | Extract the entire Windows ZIP again to a new local folder. Open `Troubleshooting.txt` and search with **Ctrl+F**. |
| A game isn't detected | Extract the image, check that it's a full Xbox XISO, then use **Setup → Game files** to choose it directly. |
| The launcher can’t read your saved choices | Select **Find existing setup** and review the matches. Your games and saves stay in place. |
| The controller doesn’t show up | For Bluetooth, check that Windows says **Connected**. Try a USB data cable if needed. Open **Controller** at the bottom of the launcher and [test the buttons](screenshots/controller.png). |
| Buttons work in the launcher but the game asks you to reconnect | In xemu, open **Machine → Input → Port 1**, select your controller and press **Start** in the game. |
| xemu freezes at startup or keeps asking you to reconnect | Close xemu. In the launcher, select **Controller → [Controller fix](screenshots/controller-fix.png) → Turn on controller fix**. Launch again. To switch back, choose **Controller → Undo controller fix**. |
| You’re signed in through Firefox or another browser but the launcher says **Check Kai** | Leave the Kai tab open. Choose **Check my setup → Check Kai**. If you see your name and the arena list in Kai, [confirm your sign-in](screenshots/confirm-kai.png). |
| The games list is empty | Confirm a host is online, check the arena and build, then keep System Link open. Check **Kai → Metrics → Found Consoles** for **Configured OK**. See the [xemu and Kai guide](https://www.teamxlink.co.uk/wiki/Xemu_XLink_Kai_Setup). |
| An update can't replace linked files | Close the launcher. Extract a fresh copy outside synced folders and create a new shortcut. Leave your game and save folders in place. |

## Help and feature requests

Select **[Get help](screenshots/help.png)** at the bottom of the launcher. Choose the problem that fits or select **I'd like help from a person** for help on Discord.

**[Join the MechAssault Community Discord](https://discord.gg/tEsCbNUvwp)** and send **Asbestos** (the server owner) a private message. Feature requests, bug reports and setup questions are welcome.

- **Idea** · Tell Asbestos what you'd like to do, where you'd expect to find it and how it would help.
- **Bug or setup question** · Include your launcher version, MA1 or MA2, Solo or Kai, the last button you clicked and what happened. If the launcher won't open, a short description is enough.
- **Optional report** · Open [Feedback](screenshots/feedback.png) or press **Ctrl+Shift+F**. Screenshots and recent launcher errors are off by default. Choose what to include, then select **Preview report** and check for private details. Use **Copy report** for text or **Save PNG** for a screenshot you chose to include. You decide what to share in Discord. Nothing is sent automatically.

Please keep passwords, private links, game images, firmware and save files out of reports.
