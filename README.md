# EmergeNYC Command Board 1.0.4

[Latest Windows release](https://github.com/Blackbeard375/EmergeNYC-Command-Board/releases/latest) — Choose the All-in-One ZIP matching the release tag. The instructions below cover 1.0.4.

[Download the all-in-one Windows ZIP](https://github.com/Blackbeard375/EmergeNYC-Command-Board/releases/download/v1.0.4/EmergeNYC-Command-Board-1.0.4-All-in-One.zip?full=104)

Run a Brooklyn or Manhattan call from a folding command board. Drag numbered company magnets between assignments, track several companies on one task, mark milestones and share notes. The case includes a folding notes table and a working lamp.

**Experimental release for Steam build 27776994, Windows x64.** Back up your mods first. Earlier builds caused crashes. Automated multiplayer and updater tests passed. Live testing is still needed for this BepInEx package, non-host sync, AI staging, voice and F2 uniform recovery.

## Updating to 1.0.4

This release updates the roll-call check for Steam build 27776994. With automatic updates enabled, BepInEx versions 1.0.2 and 1.0.3 download the signed board runtime at launch. If the download finishes in the background, restart once more. Check BepInEx/CommandBoard/board.txt for CommandBoard1|1.0.4. The startup plugin and Mods screen can still show their earlier version.

For the latest Mods menu entry and startup plugin, follow step 4 below with the game closed. Apply menu changes and restart. Standalone beta users need a one-time manual upgrade.

## Install once

1. Close EmergeNYC. If you used the old standalone board, run its Disable-AutoLoad.ps1 first to stop the old watcher. Keep your previous files as a backup.
2. Extract the all-in-one ZIP. In Steam, use Manage → Browse local files for EmergeNYC.
3. For a fresh installation, copy everything **inside** the Game folder beside EMERGENYC.exe. The ZIP includes BepInEx 6 IL2CPP be.794, its runtime and Unity base libraries.
4. Already using that BepInEx version? Copy only Game/BepInEx/CommandBoard plus Game/BepInEx/plugins/CommandBoardStartup.dll and Game/Mods/local.emergenyc.commandboard to their matching locations. Preserve other mods and loader settings. Check compatibility before changing any other loader.
5. Launch normally through Steam. Allow extra time on first launch. No command prompt or separate watcher is needed.

Only the all-in-one ZIP is for manual installation. The two smaller board files are for automatic updates. GitHub source archives contain documentation only.

## Upgrading from the standalone beta

Close the game before switching loaders. Run Disable-AutoLoad.ps1 from the old board folder, or disable and stop **EmergeNYC Command Board Auto Loader** in Windows Task Scheduler. Keep the old folder until you have tested the upgrade.

To keep saved boards, copy the map-specific incident-*.txt, multiplayer-last-*.txt and multiplayer-previous-*.txt files from the old bin folder to BepInEx/CommandBoard. Back up any existing saves first. Leave the old DLLs and scripts in place in the old folder. All participating players should upgrade together because this release uses a new multiplayer board channel.

## Verify the installation

After starting through Steam, check BepInEx/LogOutput.log for **Requested Command Board 1.0.4** or a newer version. Check BepInEx/CommandBoard/board.log for **Hooks ready** and, after entering a playable map, **Planning runtime initialized**. If the startup log reports a build mismatch, wait for a compatible update. Leave the old loader disabled.

The [release page](https://github.com/Blackbeard375/EmergeNYC-Command-Board/releases/tag/v1.0.4) lists the SHA256 checksum for the all-in-one download.

## Controls

| Input | Action |
| --- | --- |
| Left Ctrl near a battalion or chief vehicle | Grab Items → Grab Command Board |
| Left Ctrl while carrying | Deploy Command Board or return it near the vehicle |
| E near the open case | Enter or leave the board outside text entry |
| Left click and drag | Move a company magnet to a task or back to the bank |
| Left click | Edit notes, check a milestone or toggle the lamp switch |
| Hold middle mouse | Look around |
| Numpad 1 / Numpad 2 | Tactical / dispatch push-to-talk with game voice enabled |
| GRAB | Fold and carry the case |
| Left Ctrl → Finish Command Board Editing | Hand off editing to another player |

## Work a call

Import the call and select a building and floor. Move companies to staging, interior attack, search, ventilation, exposures, FAST, water supply or command support. Move a tag again to request reassignment. A question mark means pending, an exclamation mark means declined or unconfirmed, and P means planning only. Check the crew status before assuming an order went through.

Any modded player, including the chief’s aide, can deploy and edit the board. Install the same version on each participating PC. One person edits at a time without a host approval prompt. The shared board can select a modded coordinator even when the host plays without the mod. Players without the mod cannot see the modded board.

Use Players Only for human crews. AI orders require an authorized chief and eligible units. The game host retains simulation authority. For crew dismount, movement to staging and command delegation, install the mod on the host too.

## Updates and removal

On launch, the plugin checks this repository for signed board updates matching GameAssembly. Slow downloads apply on the next launch. Offline play uses the installed compatible build. The updater does not replace BepInEx, the startup plugin or other mods. Set Automatic = false under Updates in BepInEx/config/local.emergenyc.commandboard.cfg to opt out.

To remove the board, close the game and move BepInEx/plugins/CommandBoardStartup.dll and BepInEx/CommandBoard and Mods/local.emergenyc.commandboard outside the game. Keep that folder for saved notes. Leave shared BepInEx files in place. For troubleshooting check BepInEx/LogOutput.log and BepInEx/CommandBoard/board.log.
