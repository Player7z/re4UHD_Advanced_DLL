# Changelog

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

- Expanded enemy audio capacity now uses a matching ARAM table. This fixes the r103 typewriter save failure that could occur with the crowded Saddler encounter. The DLL also repairs the recognized older 16-bank layout in memory and preserves its capacity.
- Individual Enemy Banks reads the correct XSB header length and delegates matching stock pairs to the native loader.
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
