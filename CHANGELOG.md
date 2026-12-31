# Changelog

## [0.3.5.0 Full](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/v0.3.5.0_Full) - 2026-12-31

### Full features now included in the free download

If you're upgrading from v0.3.4.7 Free, the same download now includes these previously Full-only systems:

- **Custom shops and item editing.** Flexible Wep-Item-Merchant and the WIM Tool let you create merchant profiles, edit offers and upgrades, and configure weapons, items, and inventories.
- **Room object control.** AEV Type 0D ETS events can spawn, hide, show, toggle, or check supported objects.
- **Breakable padlocks and chains.** Build custom locks with configurable strength, sounds, and linked events.
- **Animated room mechanisms.** AEV Type 0F and the ANM Tool let you build SMD animations with loops, saved playback state, and supported collision, item, and event attachments.
- **Startup quote customization.** Set the quote text and color in the INI.

### What's new since v0.3.4.7

- **Cameras and events.** Play room cameras and messages together, choose how long a shot stays up, and run linked events when it starts or ends. Control which lights and effects stay visible during a shot.
- **Custom shops and starting equipment.** The updated WIM system supports conditional shop offers, rewards across rooms, and starting loadouts by difficulty. The included WIM editor can open older MER catalogues.
- **Gameplay controls.** Use **F3** for Enemy Freeze and **F4** for Manual Checkpoint. Both keys are configurable. The update also adds Quickturn during supported QTEs and an optional Sprint QTE Lock.
- **Enemy and weapon options.** Set U3 forms and HP, preserve the HP authored for Regenerators, control Verdugo teleport in custom rooms, and set starting upgrades and ammo on placed weapons.
- **Room modding.** SideLoading improves numbered room banks and checkpoint handling. Breakable Padlocks & Chains has a new controller and improved sound handling.
- **Room limits and settings.** The new CNS minimums give larger rooms more room for enemies, objects, and effects while preserving higher limits set by the room. Existing INI choices carry over when updating.
- **Extra options for UHD 1.0.6.** Includes real-time messages and additional event, gameplay, and visual controls.
- **Tools, guides, and examples.** Includes the compiled WIM and ANM tools, an updated showcase room, and guides for the new features.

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
