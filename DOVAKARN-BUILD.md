# Dovakarn's build of InventoryReforged.dll

Inventory Reforged for SkyUI 1.5.0 by LayMovi (Nexus 195826, file 824645). The first commit on this branch is the plugin
source exactly as the mod ships it in its archive's `source` folder (`plugin/`, `licences/`, `readme.txt`), and the commit
that adds `panel/` is the rest of that folder, also as shipped; everything else is Dovakarn's.

## What Dovakarn changed

All of it is built only with the CMake option `IR_DOVAKARN` (ON by default in this fork; OFF builds the mod as shipped,
which then needs `SKSEMenuFramework.h`, see Build), except the doll's pose, which is in every build.

- **The doll holds its pose** (`plugin/equipment-panel/source/PlayerView.cpp`, `Hold`, `Restore`, `WholeBodyMoves`): the
  doll keeps the pose it was made in when it is copied again from the same body. The mod sets only the 26 bones of its
  standing pose on a copy; every other node (skirt and cloak bones, fingers, bones physics or idles move) is copied as
  the live body has it at that moment. For 3 seconds after any change of gear the doll is copied every 300 ms (`Fresh`,
  so body mods that reshape a body a moment later are caught), so those parts jumped 2 to 3 times a second to wherever
  the live body had them. Under menus that keep the world running (Skyrim Souls RE) the doll looked like it updated at
  2 FPS. Now each node named once keeps its turn and place from the copy before (a node a new piece brings is taken
  once), so a copy again from the same body looks the same unless the body itself changed shape. The skeleton's `NPC`
  node and every node above it are always taken from the new copy: that is where body mods move the whole body (RaceMenu's
  high heels lift `NPC` by the heel height of the shoes worn), and a change of gear changes that for real. A new menu,
  or another body (a follower), starts from the body as it is.
- **No SKSE Menu Framework pages** (`ModMenu.cpp`, `Settings.cpp`): Dovakarn's online server has no mod menu. The build
  reads no `SKSE/Plugins/InventoryReforged/pages.json`, registers no section, page, key handler or test-stand window
  (`[Debug] bPagesWindow` is not read), and does not include `SKSEMenuFramework.h`. `ModMenu::Reload` (the settings read
  again when the journal closes) stays.
- **Hiding worn gear is refused** (`Hidden.cpp`, `SetOn`, `SetPieceOn`, `Read`, `ReadFollowers`): the panel's
  `SetHidden` and `SetHiddenPiece` calls can show a hidden slot or piece again but never hide one, whatever the panel
  movie or its settings ask, and no hidden slot or piece is read back from a save. Online, a hidden piece vanished in the
  player's own game only; every other player still drew it from what the server says they wear.
- **A spell, a power or a shout in a slot shows its effect in 3D** (`ItemView.cpp` `DisplayObject`, `Animate`;
  `main.cpp` `MenuDisplay`, `SlotClock`), in every build: `ShowSlots` given a spell, a shout or a magic effect draws its
  menu display object, the STAT whose art Skyrim's magic menu shows (the record's own; a spell without one, its costliest
  effect's; never an editor marker), and every frame of the item, container, magic, barter and gift menus each such slot
  model in sight is updated with the game's clock (`NiAVObject::Update`, time `GetDurationOfApplicationRunTime() / 1000`,
  dirty) as `Inventory3DManager::Render` updates the game's own preview, so its particles and controllers play. Before,
  a spell or a shout got no slot model, and no slot model was ever ticked. At its first frame the art has no particles
  and is sized by its glow alone (Flames' fire stood at a third of its square), so from 0.5 to 1.2 s of play the places
  of its live particles are gathered and it is fitted again to their core (the 10th to 90th percentile each way, 1.05
  of the square, every shape at most 2.4 times the square; a growth outside 0.5 to 3 is a bad measure and not made;
  ribbon systems, `BSStripParticleSystem`, are left out). The log says both measures (`effect art ...`).
- **An item's model stays in its room in a chest and at a crafting bench** (`main.cpp` `MenuDisplay`, `ItemView.cpp`
  `PlacePreview`, `PutUp`), in every build: a chest's frame now fits the model to the room its window gave it, as the
  inventory, the shops and the gift menu do. The frame of a container with no follower in it returned before the fit. The
  crafting menu has no frame of the panel's: a model already up when the window says its room again (the row's card came
  taller than the one before) is put up again by the game's own step (id 51773), so its size follows the room as well as
  its place; it was only moved, and kept the size of the room before. A model the fit holds is moved as before.
- **A weapon, an arrow or a torch in a slot runs from corner to corner** (`WornView.cpp` `FitLong`, `ItemView.cpp` `Build`),
  in every build: a model at least twice as long as it is thick is turned about the line of sight to the turn that fills the
  square the most and is sized by its vertices (as the preview's fit measures). It stood upright as its file's menu marker
  turns it, sized by a sphere: a sword was a thin dark line up the middle of its slot. The log says `slot fit: ... leans`.
- **Where each resistance comes from** (`Stats.cpp` `FillResists`; `main.cpp` `Resists`), in every build: a new movie
  call `Resists()` answers `{ cap, rows: [{ key, total, sources: [{ name, kind, value, left }] }] }` for the six
  resistances of the one the panel shows (magic, fire, frost, shock, poison, disease, the order of the character
  sheet's Defense block), `cap` the game's `fPlayerMaxResistance`. Each active effect that is not inactive or dispelled
  and modifies a resistance (value, peak value or dual value modifier; a harmful one counts against it) is one share,
  named by where it comes from: `race` (a spell of the race's own list, named by the race: a Nord's frost is "Nord"),
  `perk` (the ability of a perk the actor has, by the perk's name), `gear` (a worn piece's enchantment, by the name the
  piece shows), or `effect` (a potion, spell, blessing or disease, by its own name, with `left` its seconds to go, -1
  for none). What those do not add up to is `base` (the value's base) and `other`. Dovakarn's item menus draw it as
  their RESISTANCES block; the panel here does not call it.
- **Skyrim 1.6.1170 only** (`main.cpp`, `SKSEPluginLoad`): on any other game version the plugin writes one line to
  `InventoryReforged.log` ("runs on Skyrim 1.6.1170 only, this game is ...") and does not load. It is built and checked
  for the one game version Dovakarn's server runs.

## Build

- Visual Studio 2022 or 2026 with the C++ tools (MSVC, CMake and Ninja come with it). Built with Visual Studio 2026.
- vcpkg at or after the preset's builtin-baseline `127402f1c75bb3d5ff6bce04b285faa4930a5aca`. `build.cmd` uses
  `VCPKG_ROOT` when it is set, otherwise it clones and bootstraps https://github.com/microsoft/vcpkg into `vcpkg\` next to
  itself on the first build (the vcpkg inside Visual Studio can be older than the baseline).
- `build.cmd`: finds Visual Studio with vswhere, runs vcvars64, then the mod's own preset in `plugin/equipment-panel`:
  `cmake --preset skyrim-17` and `cmake --build build`. Output: `plugin/equipment-panel/build/InventoryReforged.dll`
  (RelWithDebInfo, x64-windows-static-md: the same C runtime imports as the mod's own DLL).
- Only an `IR_DOVAKARN` OFF build (`cmake --preset skyrim-17 -DIR_DOVAKARN=OFF`) needs
  `plugin/equipment-panel/include/SKSEMenuFramework.h`, which is not in this repository: it is SKSE Menu Framework's
  header for mod authors, "SKSEMenuFramework Header" 3.15 (Nexus 120352, file 806270).

The sha256 of the DLL Dovakarn serves is in Dovakarn's player file list and in the commit of Dovakarn's server
repository that adds it (`server-admin/player-settings/SKSE/Plugins/InventoryReforged.dll`).
