# Player7z Advanced DLL for Resident Evil 4 UHD

# [DOWNLOAD THE FREE DLL](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/latest)

Open **Assets** on the release page and download `Player7z_DLL_v0.3.4.7_Free.rar`.

**v0.3.4.7 Free RAR** · Resident Evil 4 UHD Steam 1.0.6 and 1.1.0 · Windows x86

[Install or update](#installation) · [What's new](#whats-new-in-v0347-free) · [Changelog](CHANGELOG.md) · [Free modding features](#features-in-free-and-full) · [Full edition](#full-paid-edition)

**Build custom rooms and encounters, or tune gameplay on Steam RE4 UHD.** SideLoad loose room assets, trigger enemy waves with AEV events, and carry encounter state across checkpoints. Player-facing options include keyboard menu controls, enemy audio fixes, and a death and restart counter.

This repository distributes the **Free** edition. Configure features in `Player7zDLL.ini` and restart the game to apply changes. See the [Full edition overview](#full-paid-edition) for the separately distributed modding tools and systems.

## What's new in v0.3.4.7 Free

- **F11 World Stats** shows the room, player coordinates, HP, and game version, with optional FPS. It previews for 10 seconds at startup. Press F11 to keep it open or hide it.
- **F10 Enemy Freeze** toggles movement for supported enemies during gameplay.
- **Enemy audio** fixes save crashes with expanded enemy banks and groups the related settings under `[EnemyAudio]`.
- The version label defaults to white with a thin black outline. Existing INI settings carry over during migration.

## Installation

1. Close the game and back up your existing Player7z DLL and INI.
2. Click **DOWNLOAD THE FREE DLL** at the top of this page. Under **Assets**, download the Free RAR, then extract it and open `START_HERE.txt`.
3. Copy `Bin32/xinput1_3.dll` beside the game's `bio4.exe`. Keep one Player7z DLL installed. If another mod uses that filename, consult `DLL Names.txt` for the supported alternatives.
4. Put `Player7zDLL.ini` beside the DLL. Keep your existing INI when upgrading to preserve your settings. The DLL backs up an older INI layout before migration and creates a default INI when one is absent.
5. Merge the optional `BIO4` example files for the features you intend to use. Restart the game after changing the INI. With gameplay patches and Debug Stats enabled, press **F12** to check feature status.

### Companion downloads

- [Enhanced Master ETM-ITM by Player7z](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/enhanced-master-etm-itm) is optional and highly recommended.
- [RE4 UHD EXE Options](https://github.com/Player7z/re4UHD_Advanced_DLL/releases/tag/exe-options) contains the original and 4 GB builds for Steam 1.0.6 and 1.1.0.

### Compatibility and saves

- Use the Steam UHD **1.0.6** or **1.1.0** 32-bit executable. **re4_tweaks is optional.**
- If your EXE already modifies enemy room audio or enemy bank selection, turn off the matching DLL option under `[EnemyAudio]`.
- Custom events need their corresponding room files and assets. Keep your native saves and the matching SideLoad save folders together when changing a setup that uses persistence.

## A note from Player7z

> This project took me a long time, all the resources used, tutorials created and tools + utilities that were created over the years allowed for this creation. I aimed for maximum quality to ensure the Companion DLL and Qingsheng DLL features in one place and more. This DLL not only allows for most of the stuff inside both Companion and Qingsheng but also comes with many new never-before-seen features. I wanted to share the Free edition with everyone. Full is the paid edition and includes the advanced features listed below. Thank you. If you would like to purchase Full, contact me on Discord at player7z or through Patreon.

## Features in Free and Full

### Raw Files First and SideLoading

**Raw Files First** gives loose files priority on supported direct-file and asynchronous pack requests. **SideLoading** lets you replace individual assets separately. For a room chunk, it checks the room scope, then Global, then the native asset. For example, `BIO4/SideLoad/Room/r103/0000.AEV` takes priority over `Room/Global/0000.AEV`. Supported chunks are read again during room initialization, including ordinary checkpoint reloads. Persistent texture packs can require a full restart.

| Asset | What you can override |
| --- | --- |
| Room chunks | AEV, ITA, ETS, ETM, ITM, CNS, LIT, ESE, FSE, DSE, MDT, EMI, SMD, SHD, SMX, TEX, SAT, EAT, RTP, SND, SAR, EAR, EFF, CAM, and OSD. Most use `0000`. LIT and SMD also support `0001`. RTP accepts raw PTR2 route data. |
| Whole UDAS archives | Room, enemy, and player archives under `BIO4/SideLoad/UDAS`, including supported `.udas.lfs` variants. Use the basename the game requests, such as `r103.udas`, `em10.udas`, or `pl08.udas`. Loose chunks can override entries inside a replacement room archive. |
| Texture packs | Room and Global `.pack` or `.pack.lfs` files. Automatic discovery uses the eight-digit hexadecimal pack name. The model's TPL still controls the pack ID and texture entries. |
| Audio | Matching room XWB/XSB pairs under `BIO4/SideLoad/Sounds`. Persistent categories such as core, player, weapon, and streaming banks use Global overrides. Room SND is loaded separately as `0000.SND` from the extracted UDAS END sound container. |

**Player Refresh** reloads the requested character or costume archive at destination room setup. **DX10 DDS Compatibility**, enabled by default, supports ordinary single 2D DX10-header BC1, BC2, and BC3 textures, including sRGB-tagged variants, through the native Direct3D 9 loader.

### Enemy encounters, numbered banks, and checkpoints

- **Default and numbered enemy banks.** `r103_00.ESL` can replace the default list. Additional lists use matching bank IDs, such as `r103_01.ESL` with numbered AEV and ITA bank 01. Banks `01` through `FF` can have gaps. Extra ESL banks support up to 256 authored placements from supported enemy families. The game's shared actor pool still governs simultaneous actors.
- **AEV Type 04.** Use a room event to activate a specific group of dormant enemy placements. Separate groups can activate at different points in an encounter. Supported placements can apply authored speed and scale settings at spawn.
- **Native Checkpoints.** Encounter activation, membership, and saved kills follow the matching checkpoint. Surviving actors are rebuilt from ESL definitions. Keep `BIO4/SideLoad/SaveState` with the matching game saves.
- **AEV-ESL resource cache.** Retains reusable file bytes and decoded texture-pack data from supported preload requests. Auto starts at 96 MiB and follows Linked memory sizing. Manual accepts 0 to 256 MiB, with 0 disabling the cache. The game creates its own resources from the cached bytes when the room loads.
- **Reload Native ESL.** Rereads native enemy placements from `BIO4/Etc` during room setup, including checkpoint retry. SideLoaded ESL overrides keep priority. Enabled by default.
- **GUID ITA identity.** Keeps a GUID-spawned enemy's native waiting number available to AEV death conditions when matching GUID spawn support is present.

[Watch the SideLoading and numbered-bank demonstration](https://www.youtube.com/watch?v=IotXEPQehxs)

### AEV event authoring

**Type 02 — SFD Movies.** Play an SFD through the native movie path. The `HH` field selects the movie, `HK` controls one-time or repeat behavior, and Escape can skip native playback. The feature guide includes example events.

**Type 07 — Custom key and item locks.** Create a lock prompt in a trigger zone. The supported modes include manual item use, automatic inventory, direct item check, and keyless activation. Configure whether the key stays in the inventory and author separate feedback for locked and unlocked states. Messages, camera entries, and sounds can be set independently. Supported rooms save the unlock state by room and stable event index.

**Type 09 — Cinematics and saved event continuity.** Create touch or check events with optional camera, MDT message, and sound, or use silent progression markers. Choose temporary or saved completion. A saved master event can restore related event states in its own room and bank without replaying the opening sequence. Type 09 requires Type 07 and supports compatible marked events in numbered SideLoading banks.

### Memory, inventory, rendering, and enemy resources

| Feature | Purpose |
| --- | --- |
| **Memory Pools and Linked sizing** | Configure the main heap, player and weapon UDAS regions, vertex workspace, temporary asset buffer, and shared asset pool. At bundled asset sizes, Auto starts with 256 MiB main, 160 MiB shared, and 64 MiB temporary memory. Linked sizing adjusts the Auto room reserve and preload cache as main memory grows. Manual mode provides independent sizing. |
| **Existing Memory Policy** | Override, Add, or Skip controls how the DLL handles a recognized existing heap expansion. The default is Override. |
| **Inventory and rendering** | Expand the inventory asset and weapon reservations and configure the native primitive buffer and palette handling. Both depend on Memory Pools. Legacy Extended Weights is an optional parser mode for deliberately authored assets. |
| **Enemy Resources** | Manages distinct loaded enemy resources and cleanup. The default is 64 slots, configurable from 4 to 128. Multiple actors can share a resource. |
| **Stage Reserve and Allocation Multiplier** | Control the minimum supported room-stage allocation and the scale of other intercepted file allocations. Auto stage reserve starts at 192 MiB. The multiplier defaults to 1. |
| **CNS Values** | Set the supported allocation inputs for enemies, objects, effects, and other room systems. Use INI defaults where needed, force the supported values across rooms, or apply a multiplier to the selected values. The override switch defaults to OFF. |

### Enemy and room audio

**Missing Enemy Room Audio** uses the loaded room SND and XACT bank. For a complete native repair, keep the repaired SND in the room UDAS with its matching XWB/XSB pair under `BIO4/Snd/room`. For a SideLoaded repair, put the extracted END sound container at `BIO4/SideLoad/Room/rXXX/0000.SND` and the matching pair under `BIO4/SideLoad/Sounds/rXXX`. Use the actual requested bank basename, which can be a native alias. The game selects the SND and XWB/XSB pair independently.

**Individual Enemy Banks** supports filename-based overrides such as `em20.xwb` and `em20.xsb` for Mega. An edited enemy XWB can reuse its matching original XSB when an override XSB is absent. Room-bank overrides still use a pair, so put the original XSB beside an edited room XWB. The separate **Enemy Bank Limit** controls simultaneous bank pairs. See both audio guides in the archive for precedence and stock donor requirements.

### Gameplay, menus, and quality-of-life fixes

- **Native Menu Controls v1.4** gives one confirmation per keyboard Action press and lets Aim or right mouse button go back in supported menus. The attaché case keeps its normal item-menu controls.
- **Quick Weapon Equip** optionally equips a highlighted weapon or grenade with the bound keyboard Action key. Shoot or left mouse button still opens the regular item menu.
- **Pause Menu Selection** opens gameplay pause with Retry/Load selected. The optional **One Second Lock** holds that selection briefly and allows immediate confirmation.
- **Remake Movement + Aim** provides optional directional movement while aiming and adjusts related movement, camera, menu, puzzle, and boat input paths.
- **Disable Radio Calls**, **Auto Skip Cutscenes**, and **Fast Loading** are independent optional switches. Fast Loading shortens the native fade delays.
- **EM Compatibility**, **Mixed Enemy Families**, and **Gray Screen Fix** address enemy setup and room stability. **Persistent Asset Refresh** checks for changed resident assets during supported room or checkpoint setup.
- **Direct Pickup** and **Auto Pickup** are optional. **Dropped Loot Persistence** uses the native saved-item records. **Loot Never Disappears** controls the separate ground-loot countdown.
- **Combat Knife Fix**, optional **Knife Turn Mode**, and the **QTE Shooting**, **QTE Aim**, and **QTE Pause Menu** fixes address camera, input, and pause behavior. **Magnum Ammo Drop Fix** corrects explicit enemy Magnum ammo drops.
- **Human Saddler Enemy Fix** lets Leon encounter `EM 3F 00` as a regular enemy with the native death animation, sound, effects, kill count, death links, and loot. **Human Saddler Death Camera** defaults to **OFF**.
- **Companion Sleep Hook** is an optional compatibility setting for supported Companion loading states.

### Death Counter and F12 diagnostics

The **Death Counter** displays deaths and manual checkpoint retries from the loaded save. Choose gameplay, pause, or both, and configure its anchor, offsets, and color. The bundled preset is Gameplay, TopLeft, X 0, Y -37.

Press **F12** for feature status and recent events. **Page Up** and **Page Down** switch pages. On **Positions**, use **Ctrl+Home** to select an axis, **Ctrl+Page Up** or **Ctrl+Page Down** to adjust it, and **Ctrl+End** to save. Hold **Shift** for steps of ten.

Free shows its built-in *Advanced Modding DLL* quote for **13 seconds** and keeps the built-in version label. Both stay active with the global gameplay patch switch off. Fonts, sizes, bold settings, and the label's color and placement are configurable.

## Full (paid) edition

Full includes the shared features above, plus tools for custom shops, room animations, object control, and breakable locks. Contact Player7z on Discord at `player7z` or through Patreon for Full access.

### Full v0.3.5.0 preview

- **Type 09 camera and MDT playback** runs the camera and text together in the main and numbered banks. Use `HM=FFFF` to follow a moving camera's timeline or choose a fixed hold.
- **Flexible Wep-Item-Merchant v1.1** uses the WIM editor for custom shop profiles, conditional offers, item combinations, and new-game loadouts.
- **Camera visibility** adds control over attached lights, effects, and EAR visibility, with a separate option for EARs after death.
- **Gameplay and room controls** include Verdugo No Teleport, Sprint QTE Lock, labeled CNS minimums, and guarded options for UHD 1.0.6.

The current Free download above is **v0.3.4.7**. The Full overview below also documents the earlier format for existing projects.

### AEV Type 0C — Flexible W-I-M System v1.0 and MER Tool

Use a room event with the MER1 marker and a Merchant ID to open a selected merchant profile. A single `BIO4/SideLoad/Merchant/0000.MER` can hold multiple profiles. The event's AEV bank and Merchant ID are independent. In the supplied r103 example, two triggers in `0003.AEV` open profiles 10 and 20.

- **Merchant profiles and Buy offers.** Enable Buy, Sell, and Tune Up per merchant. Set item order, initial native stock, quantities, prices, and the NEW marker.
- **Weapons and Tune Up.** Define the starting upgrade levels and loaded ammunition for purchases. Set per-merchant upgrade limits and prices, plus global stat curves for supported weapons.
- **Items, ammo, and attachments.** Configure supported item values, stack sizes, default pickup amounts, reserve-ammo priorities, and compatible stock or scope mappings.
- **Inventory and Combine.** Edit supported case footprints and model fitting. Keep, add, or replace ordinary item recipes. Configure inventory and merchant appearances independently using supported models or texture assets.
- **MER Tool.** Edit merchant profiles, stock, upgrade levels, and global definitions. Preview compatible textured models from your selected game folder. Native saved stock remains shared by item ID, and the game's restock rules apply.

### AEV Type 0D — ETS Spawn and object control

Use **Spawn**, **Hide**, **Show**, **Toggle**, or **Check** with supported native ETS objects. Spawn can defer construction until a trigger fires. Hide and Show handle the object's owned meshes, bodies, and supported collision while restoring captured position and HP. Check ties a deliberate interaction to a Room or Core MDT message. Author the required room assets for each object.

### AEV Type 0D — Universal Padlocks and Chains v1.0

Author padlock and chain setups with the Type 0D event fields. Configure lock visuals, break behavior, feedback, and linked events using the current component guide.

[Watch the Universal Padlocks demonstration](https://www.youtube.com/watch?v=eaElKByo3Sg). The example uses an older lock configuration format.

### AEV Type 0F — SMD Animations v1.9 and ANM Tool v3.0

Build animated room mechanisms with ANM6, including playback controls, looping, saved playback state, supported rotating collision, and item or event attachments. The ANM Tool extracts and repacks the current format. Type 0F requires Types 07 and 09 enabled.

[Animation demonstration](https://www.youtube.com/watch?v=tazRjY9NW9Q) · [Additional animation examples](https://www.youtube.com/watch?v=tI4Crn_jd5U)

### Other Full features

- **ITA-AEV Pickup Links** lets a marked item pickup activate linked events in the room's default AEV table. This option defaults to **OFF**.
- **Full display controls** let you configure startup message visibility, duration, and appearance alongside the version-label controls.

## Documentation and reporting issues

Start with `START_HERE.txt`, then open `Docs/INDEX.txt` or `Docs/Guides/DLL Tutorial.txt` in the archive. Component guides cover event fields, INI switches, room file paths, ownership, examples, and rollback.

When reporting an issue, include the UHD version, DLL version and edition, and steps to reproduce it. For room-specific issues, include the room ID, affected enemy or asset, and whether you used native files or SideLoading. Mention any other mods or EXE changes affecting the same feature.

## Credits

- [Spoonman](https://www.youtube.com/@spoonm4n), [Scoovy](https://www.youtube.com/@scoovyhd3879), [mearfull7](https://www.youtube.com/@MeaRFuLL7), and [Nawaf Ruxf](https://www.youtube.com/channel/UC0DdpoI9873vhn4yS9BcwQw) for ideas, testing, and modding resources.
- [Al-Yamani Modder](https://github.com/YEMENI-modder), [flexible_x](https://www.youtube.com/@Flexible_M), and [JADERLINK](https://github.com/JADERLINK) for ideas, code, and modding resources.
- [emoose](https://github.com/emoose/re4-research) and [nipkownix](https://github.com/nipkownix/re4_tweaks) for re4_tweaks work and RE4 research.
- [MrCurious](https://www.youtube.com/@MrCuriousModding) for modding resources and tutorials.
- [kreed](https://nia.kreedy.net/) for code and inspiration, [Qingsheng](https://www.youtube.com/@qingsheng4762) and [Raz0r](https://www.nexusmods.com/residentevil4/mods/32) for their DLLs and code.
- [Player7z](https://github.com/Player7z) for the toolkit, code, utilities, guides, and modding resources.
