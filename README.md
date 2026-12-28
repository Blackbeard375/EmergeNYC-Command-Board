# EmergeNYC Command Board

Run a fireground from a folding command board in Brooklyn or Manhattan. Drag color-coded company magnets onto an assignment, keep multiple crews together, and record progress on the incident checklist. The folding side panel gives you space for scene notes, and the overhead lamp has a clickable switch.

**[Download the Windows x64 beta](https://github.com/Blackbeard375/EmergeNYC-Command-Board/releases/tag/v1.0.0-beta.1)** · Steam build **27719740** only

Unofficial, experimental mod. Earlier versions caused crashes. This candidate has passed automated checks and still needs live testing for AI reassignment, multiplayer sync, radio audio and Battalion Chief role changes. Try it in singleplayer first.

## Install

1. Close EmergeNYC. Download the **EmergeNYC-Command-Board-v1.0.0-beta.1.zip** release asset. GitHub's source archives contain documentation only.
2. Extract the entire folder to a permanent writable location outside the game directory. Keep the bin folder alongside the scripts. No BepInEx installation is required.
3. Right-click **Enable-AutoLoad.ps1** and choose **Run with PowerShell**. This creates or replaces the current user's **EmergeNYC Command Board Auto Loader** scheduled task. It starts immediately and at Windows sign-in.
4. Launch through Steam. The background watcher checks the game build before loading the native DLL into EmergeNYC. If the game updates and the check fails, wait for a compatible release.

For a single session, skip automatic loading and run **Load-CommandBoard.ps1** at the main menu instead.

## Working a call

Near a chief vehicle, use **Left Ctrl > Grab Items > Grab Command Board** and deploy it from the action menu. Press **E** to work the board or leave it when you finish typing. Hold the middle mouse button to look around. Use **GRAB** to pack up.

Import the call, select the building and floor, then drag a company to staging, fire attack, search, ventilation, exposures, FAST, water supply or command support. Move the magnet again to request a different assignment.

- **AI + Players** requests orders for eligible AI companies. A magnet shows your intended assignment. The game can decline an order. A blue question mark means pending, an amber exclamation mark means unconfirmed or declined, and P means planning only.
- **Players Only** lets the chief coordinate human crews without issuing AI orders. Tags can stay on the board even when no AI has spawned.
- **Numpad 1** is tactical radio and **Numpad 2** is dispatch. Game voice and mute settings still apply.

## Multiplayer

The host and participating players should all install the same version. One person edits at a time while others can follow the shared tags and notes. Editing passes automatically without a host approval prompt. The mod attempts to hide the stock board locally while playing Battalion Chief.

## Remove or troubleshoot

Close the game and run **Disable-AutoLoad.ps1** with PowerShell before moving or deleting the folder. This removes the scheduled task. Restart the game to unload an active DLL.

If something goes wrong, check bin/auto-loader.log and bin/board.log. When reporting a bug, include your Steam build, role, game mode and steps to reproduce. Remove personal information from log excerpts.

Includes MinHook. See MinHook-LICENSE.txt in the download.
