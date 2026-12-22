# Changelog

Changes in each release of the Madhouse Mods pack, newest first.

## Release 1.4 (22 December 2026)

Changes since Release 1.3. For Flyout 0.2504 with MelonLoader 0.7.3.

### Versions

| File | Mod | 1.3 | 1.4 |
|---|---|---|---|
| MadhouseMultiplayer.dll | Madhouse Multiplayer (with Jimfantry) | 0.6.21 | 0.6.51 |
| LoyalWingman.dll | NextSpawn with Drone Core | 0.7.21 / 0.3.83 | 0.7.34 / 0.3.86 |
| MadhouseDiagnosticSuite.dll | Diagnostic Suite (RCS, Aero, Engine) | 1.0.1 | 1.0.9 |
| FlyoutRefuelRearm.dll | R+R | 0.1.66 | 0.1.69 |
| FlyoutCraftFolders.dll | Craft Organizer | 0.2.2 | 0.3.9 |
| FlyoutHudCycle.dll | HUD Cycle | 0.3.1 | 0.3.13 |
| FlyoutExhaustFX.dll | Exhaust FX | 0.1.37 | 0.1.39 |
| SharedModSettings.dll | Shared Mod Settings | 0.2.34.3 | 0.2.35 |

### Installing

- Replace all eight DLLs in `Flyout\Mods`. The hashes are in `MadhouseModsRelease-1.4.sha256`.
- The link protocol is unchanged (22), so 1.4 links with 1.3. Players on 1.3 get a notice to update, and several fixes below need both players on 1.4.
- The mods no longer move or rename old files in `Mods` or `UserData`. If you still have DLLs from before Release 1.2 (JimmyRig.dll, NextSpawn.dll, FlyoutDroneCore.dll, the separate RCS, Aero or Engine Diagnostic DLLs, GifMeLoading.dll), delete them by hand, or both copies will load.
- A HUD layout from before Release 1.2 that is still at `UserData\FlyoutHudLayout.json` is no longer moved; HUD Cycle starts from its default layout.

### All mods

- **Verbose log, off by default.** Every mod has a "Verbose log" switch in its settings. With it off, the log holds the start line, warnings and faults only. Turn it on before reporting a problem. A setting you saved earlier stays as you left it.
- Test tools, probes and timing lines are no longer in the public builds.
- Code left over from old versions (file movers, settings hand-overs) is removed.

### Madhouse Multiplayer 0.6.51

**Radar and locking**
- Fixed: the radar could stop working for the rest of a flight (no lock, no tone) the moment it was switched on near another player's craft.
- Another player's craft that was never scanned now has a smallest radar size of 0.001 m² per face. Before, a zero in front or on top made it invisible from every direction.
- A craft counted as a ground target can no longer be locked or held in air mode, and the other way round. A lock is let go when the target lands and slows, or takes off.
- The Radar Soft Lock key, pressed while a lock is held, moves the lock to the next contact.

**Weapons and damage**
- Another player's missiles in flight are no longer removed from your screen when that player rearms.
- Rockets now belong to the player who fired them, and their damage is sent like a missile's.
- One damage table for all players: gun rounds by caliber, warheads by explosive mass and distance, direct hits add the missile's energy, and a craft's health scales with its weight class.

**Craft transfer and paint**
- Another player's craft is placed as soon as its craft files arrive, with plain paint; the paint images are put on as they come in.
- Your position updates go out ahead of your craft files, so your stand-in shows on other screens within seconds while a large craft is still sending.
- Paint over your paint limit is shrunk in the background, one image a frame, in place of one long freeze.
- Every received paint image is checked before it is used (structure, checksums, size). An image that fails is left out and that part keeps plain paint. Interlaced PNGs are refused.
- With Loyal Wingman on both PCs, the scan of your craft at launch is sent to linked players, so their game does not scan the copy again.
- The stand-in keeps your pilot's suit after your craft is destroyed.
- The lobby list's craft card shows the right size.

**Lobby and notices**
- A notice on screen and in chat when a player links with an older or newer Madhouse.
- The notices and your health bar are now part of the flight HUD: they hide with it, and HUD Cycle can move them.
- "Lua scripts" (running other players' craft scripts) is off again at every game start.
- The editor's craft size warning counts the craft's parts correctly.
- A Steam account number is no longer written to the log.

**Jimfantry**
- "Jimmy Rig" is now named "Jimfantry" everywhere. Its settings start at their defaults once.
- The orbit camera follows his head, not his feet.

### Loyal Wingman (NextSpawn 0.7.34, Drone Core 0.3.86)

- Less spawn lag: a kept scan that no longer matches a craft is replaced at the next placing, so later placings of that craft skip the scan again.
- A spawned craft whose physics goes bad is put back to its last good step, or frozen if it goes bad again.
- New setting "Steady hinges" (off by default) on NextSpawn's settings page.
- The autopilot hold uses the game's own autopilot targets, mode and speed unit.
- One Drone Core settings page. A switch to Tanker in flight is previewed with hold-fire.
- Drone Core has its own "Verbose log" switch on its settings page.

### Craft Organizer 0.3.9

- **Folder colors.** "Change color" in a folder's right-click menu opens a color wheel; the folder's header and its crafts take the color.
- Folders can be dragged to another place in the list.
- **Folders in the editor's Subassembly list**, with New folder, rename, color, and drag to file.
- **Pictures for subassemblies** in place of the "?".
- **A card beside the Subassembly list** on hover: parts, weight, size and size on disk; for a missile, its seeker, warhead and fuse.
- **Search and sort** above the parts list: search by name across parts and subassemblies; sort Default, A-Z, Z-A, Weight or Date.
- No limit on the number of folders or filed crafts.
- A save you press while a picture is being taken is held, and the game's message line says so.
- Fixed: the folders disappeared from the Subassembly list after a subassembly was deleted.
- "Save Optimized" and the Assembly Assembler settings are no longer part of this mod.

### HUD Cycle 0.3.13

- The layout editor lists every part of the flight HUD, including what other mods add, not only the ten stock widgets. Each part is moved and hidden as one piece.
- "Ignore in editor" per widget, to take a box out of the editor's preview without changing it in flight.
- Parts the game is not showing at the moment are drawn dim and behind the others.
- Lower cost per frame: the full look at the HUD runs only when its objects change.

### Diagnostic Suite 1.0.9

- Aero: jet engines are part of the air flow picture in the editor (intake and exhaust), with the engine off when its throttle is at zero. Missile engines are left out.
- RCS: a "Verbose log" button on its Settings panel.

### R+R 0.1.69

- "Verbose log" row on the settings page.
- The settings status shows Fuel, Cannon and Missile.

### Exhaust FX 0.1.39

- New "Exhaust FX" page in Mod Settings (editor) with the "Verbose log" switch.
- The "Effect" entry no longer shows on the Subassembly tab when every Craft Organizer folder is closed.

### Shared Mod Settings 0.2.35

- The Drone Core row opens Drone Core's own settings page; the second copy of that page is gone.
- Its own HUD layout editor and cockpit settings page are removed. HUD Cycle has the layout editor.
