# Changelog

## [0.3.5.0 Full](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.5.0_Full) - 2026-12-31

The compiled Full build is now available as a free download.

### Added

- **Type 09 cinematic controls.** Use `TN` to run a linked event chain at camera start or finish. Eligible Type 04 spawners can activate immediately if the player is already inside the trigger. `HM=FFFF` adds automatic duration for moving cameras.
- **Camera Playback-Visibility Controls v1.1-R.** Author camera-specific effects and attached-light settings. Keep Guide-linked EAR/EFF effects playing through supported shots and their return to gameplay. The separate Keep EARs Visible After Death switch starts off.
- **Manual Checkpoint and configurable hotkeys.** Press **F4** to save a checkpoint where supported. Enemy Freeze now defaults to **F3**. Both keys are configurable, and the overlays show their bindings and status.
- **ITA Weapon Pre-Upgrades.** Give placed weapons their own starting upgrades and ammo. Pick the default fill, an exact round count, an empty magazine, or an overfilled one without changing normal reload capacity.
- **U3 Enemy Compatibility.** Set U3's starting or transition form and HP in ESL, including a second-to-final transformation at half the authored maximum HP.
- **Regenerator HP Linked to ESL.** Keep authored current HP during Regenerator initialization.
- **Verdugo No Teleport.** Toggle custom-room teleport suppression independently under `[FIXES]`. The original r221 teleport remains available.
- **QTE controls.** Use Quickturn during supported QTEs. Sprint QTE Lock lets you hold Sprint or Shift to suppress a shared dodge while keeping the prompt active and retaining aim and shooting.
- **Flexible Wep-Item-Merchant v1.1.** Add conditional merchant offers driven by saved room flags, including cross-room rewards, difficulty-specific New Game loadouts, and case-model rotation and scale controls. The compiled WIM Tool imports legacy MER catalogues and adds session undo and redo.
- **Breakable Padlocks & Chains v1.1.** Add the LOK3 controller and a room example. Lock sounds prefer working local room cues and can fall back to stock audio.
- **SideLoading v2.1-R.** Track default-bank encounters by room and validate numbered AEV and ITA entries independently. Native numbered event IDs reused in custom rooms continue to route to their native handlers.
- **CNS and display options.** Apply INI Minimums keeps higher room-authored values while enforcing the configured floors. Quote Text Color lets Full users color the startup quote.
- **Guides and examples.** Includes the updated showcase room, a CNS guide, and examples for camera chain timing, U3 forms and HP, ITA weapon presets, camera visibility, padlocks, and conditional merchant rewards.

#### Extra options for UHD 1.0.6

- **Event and room controls.** AEV-OSD, AEV Auto Type 05, AEV Option, AEV Timer, ETM Lever, and ETM Lever Timer.
- **Gameplay and room fixes.** HP Display Without HID, Allow EMs to Climb AEV Ladders, Remove Random Drops, and Fix Crash r100 Before the Cutscene.
- **Message and gameplay options.** RE4 Message RealTime v3, Rifle Keep Scope After Shooting, and Short Ladder Animation.
- **Optional visual and gameplay settings.** No Laser, Remove Chainsaw Smoke, No 1998 Cutscene, Maximum Draw Distance (effects), Close Inventory with ESC, Infinite Parasite Lifetime, and Freeze Main Menu.
- **Corpse Mode.** Choose Stock, Disappear, or Stay. Stock is the default.

The Extra Patches master switch controls this 1.0.6 group. F12 reports the status of each option.

### Changed

- **Flexible Wep-Item-Merchant v1.1** includes the WIM editor and examples for custom shop offers, conditional shops, item combinations, and new-game loadouts. The INI migrates the former feature key and retains explicit choices.
- **Camera Playback-Visibility Controls v1.1-R** is under `[Patches]`. The separate Keep EARs Visible After Death option defaults off.
- **CNS minimums** use labeled values and a 2× multiplier. Higher values authored for a room are preserved.
- **Fresh INI defaults** enable Sprint QTE Lock, ITA-AEV Pickup Links, and RE4 Message RealTime. Message RealTime is available on UHD 1.0.6.

### Fixed

- **AEV Type 09 Cinematic Continuity** plays CAM and MDT together. `HM=FFFF` follows a moving camera's timeline, `HM=0000` keeps the 90-tick default, and fixed holds still work. Dismissing an MDT message early preserves the selected camera hold.

Release history for Player7z DLL Free on RE4 UHD Steam 1.0.6 and 1.1.0.
Version dates follow the project changelog. Each heading links to its download.

## [0.3.4.7](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.7_Free) - 2026-12-19

### Added

- **Free** includes F11 World Stats with a 10-second startup preview, a persistent toggle, and optional FPS and frame time.
- **Free** includes F10 Enemy Freeze for supported enemies. It starts off and releases when you leave live gameplay or change rooms.

### Changed

- The bank limit, Individual Enemy Banks and Missing Enemy Room Audio are grouped under `[EnemyAudio]`. Pickup, loot and knife options sit together under `[Gameplay]`. INI migration carries over existing values and backs up the original file.
- The title-screen version label defaults to white with a fixed thin black outline.

### Fixed

- Fixed save crashes that could occur with expanded enemy audio banks and improved compatibility with older expanded layouts.
- Improved loading for stock and custom enemy audio banks.
- UTF-8 BOM INIs preserve first-section switches and Unicode values during startup and migration.

## [0.3.4.6](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.6_Free) - 2026-12-17

### Added

- **Free:** ITA-AEV Pickup Links lets a marked item pickup enable matching events in the room's default AEV table. Enable it under `[Patches]`. It defaults to **OFF**.
- **Free:** Room-specific Ashley control is available under `[No_Ashley]`. Replace the unused base-game room example `r777 = ON` with the room you want to configure.

### Changed

- The **CNS Values** switch now sits with its settings under `[CNSValues]`. Existing INIs keep their configured values when migrated.
- F12 shows separate installation results for **Pause Menu Selection** and **Pause One Second Lock**.

### Fixed

- Both Pause fixes now install when Windows loads the game at a different address.
- **Remake Movement+Aim** handles the verified overlapping input and camera hooks in re4_tweaks 1.9.1.
- **AEV Type 02 SFD Movies** preserves the re4_tweaks high-resolution Sofdec cleanup hook.
- **Missing Enemy Room Audio** no longer creates `RoomAudio_Trace.log`.

## [0.3.4.5](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.5_Free) - 2026-12-15

### Added

- **Missing Enemy Room Audio** restores missing room cues for Chainsaws, Garradors, and J.J.s using original game audio. Chainsaw attacks keep their male and female scream variants. Working local cues and repaired native or SideLoaded room audio keep priority.
- **Individual Enemy Banks** selects enemy sound banks by the `emXX` filename. A lone edited XWB can use its matching original XSB.
- Both features default to **ON** and have separate settings under `[FIXES]` and `[FileLoading]`.

## [0.3.4.4](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.4_Free) - 2026-12-13

### Added

- **AEV Type 02 SFD Movies** plays supported SFD movies through the native movie path. The default is **ON**.
- **Human Saddler Enemy Fix** supports `EM 3F 00` as a regular enemy in Leon's story, with native death animation, effects, and linked events. The fix defaults to **ON** and its optional death camera defaults to **OFF**.
- **XWB-XSB Enemy Bank Limit** is adjustable from 6 to 24 and defaults to 16. Use 6 for the native limit.

### Changed

- The Free edition shows its fixed startup quote for 13 seconds. The built-in version label remains active with the global gameplay patch switch off.

## [0.3.4.3](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.3) - 2026-12-11

### Added

- **DX10 DDS Compatibility** accepts ordinary single 2D DX10-header BC1, BC2, and BC3 textures through the native upload path.
- **Linked memory sizing** adjusts Auto stage reserve and the optional preload cache as fixed memory grows. Manual sizing remains available. F12 reports effective sizes and the largest free address range.

### Changed

- **Native Menu Controls v1.4** gives one confirmation per keyboard Action press in supported menus. The DLL recognizes matching menu edits already present in the EXE.

### Fixed

- Improved rollback when startup memory allocation fails.

## [0.3.4.1](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.1) - 2026-12-10

### Changed

- **Reload Native ESL** defaults to **ON** and rereads the selected native Etc enemy list during room setup, including checkpoint retry. SideLoaded ESL files keep priority.
- **CNS Values** remains available under `[FileLoading]` and defaults to **OFF**. Use `[CNSValues]` to set the twelve supported allocation inputs, force the INI values, or set the multiplier.

## [0.3.4.0](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.4.0) - 2026-12-07

### Added

- Includes SideLoading, configurable memory and resource limits, AEV-ESL enemy encounters, AEV Type 07 key locks, and AEV Type 09 cinematic continuity.
- Includes gameplay fixes, Native Menu Controls, the Death Counter, and Pause Menu Selection with the optional One Second Lock.
- Includes the GUID AEV-ITA enemy identity correction, configurable CNS Values, and Reload Native ESL.
