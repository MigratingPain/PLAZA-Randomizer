Migrating's PLAZA Tool 0.15.1
=============================

A randomizer and mod maker for Pokémon Legends: Z-A and Pokémon Legends: Arceus.
It has one tab per game. Each game has its own game dump, mod folder, settings and
saved presets.

Supported game versions
- Pokémon Legends: Z-A: update 2.0.1 (Mega Dimension DLC optional). Title ID 0100F43008C44000.
- Pokémon Legends: Arceus: update 1.1.1. Title ID 01001F5010DFA000.

What you need
- Your own RomFS dump of the game, with the update applied. In Eden or Ryujinx:
  right-click the game > Dump RomFS. The tool only reads the dump; it never changes it.
- An emulator with mod support (tested with Eden), or a modded Switch (should work, but
  not tested yet; see "Modded Switch" below).
- Windows 10 or 11.

How to use
1. Unzip anywhere and double-click Migratings-PLAZA-Tool.exe. A window opens.
2. Pick the game at the top (Legends: Z-A or Legends: Arceus).
3. On the "Game and mod folders" tab, choose:
   - the game dump's romfs folder (Z-A: contains "arc"; Arceus: contains "bin"), and
   - your emulator's mod folder for that game (the folder named after the title ID above).
   Once one game's folders are set, the tool looks for the other game's folders next to
   them and offers to use them.
4. On the Randomizer tab, pick your options and click Randomize. Leave the seed empty for a
   random one, or enter a seed to repeat a run.
5. Start the game with the mod enabled. Start a new save, or use one you don't mind testing with.

To re-randomize, click Randomize again: it replaces only its own mod folder ("ZA Randomizer"
or "PLA Randomizer" by default). To uninstall, delete that folder or untick it in the emulator.

Modded Switch (Atmosphère) - should work, NOT TESTED YET
The mod is made the same way for a console, but the files go in different places on the
SD card. Make the mod on your PC as above (set the mod folder to any empty folder), then:
- Copy everything inside the mod's "romfs" folder to
  SD:\atmosphere\contents\<title ID>\romfs\  (title IDs are listed at the top).
- If the mod has an "exefs" folder (only with shiny multipliers x2-x1024), copy the .ips
  file inside it to SD:\atmosphere\exefs_patches\PLAZA Tool\ (any folder name works).
- To uninstall, delete those files again. Your game must be on the same update listed at
  the top. If you try it on a console, please report whether it worked.

Files next to the program
- ZA-Randomizer-settings.txt and PLA-settings.txt: your options, saved automatically.
- Presets\ (Z-A) and Presets\PLA\ (Arceus): saved option sets. Share one with a friend to
  give them the same options; loading a preset keeps your folders.
- Spoiler Logs\: what was changed for each seed. The window has buttons to open them.
- ZA-Randomizer-data\: the window's cache. It can be deleted at any time.
The window uses Microsoft Edge WebView2, which comes with Windows 10 and 11. Without it,
the tool opens in your web browser instead.


LEGENDS: Z-A
------------
Randomizer
- Starters: random (by default the first stage of a three-stage line, no legendaries), or
  pick any of the three yourself. The choice scene shows and names the new starters.
  Options: only main-series starters, shiny starters, legendary starters.
- Wild Pokémon in the Wild Zones, the city streets and Hyperspace Lumiose (DLC).
  Styles: one_to_one (each species becomes the same Pokémon everywhere), per zone, or random.
  The city streets can have their own style. Optional: similar strength, legendaries, keep
  DLC and main-game Pokémon apart, randomize the catch tutorial Pokémon.
- Shiny odds for wild Pokémon: normal, x2 to x1024, or always shiny. The multipliers add a
  small code patch that only works on update 2.0.1.
- Every wild Pokémon is an alpha (new in 0.15.0, off by default). Pokémon that were never
  alphas get +10 levels, so the early zones get harder. Story, side-quest and boss Pokémon
  and the Wild Zone 1 catch tutorial stay as they are.
- Trainer Pokémon (random or one_to_one), with separate switches for rank-up battles,
  story trainers, night battle trainers and Hyperspace rank trainers (DLC). Rivals keep one
  team all game. Trainer Pokémon evolve to fit their level. Mega Stone holders can stay or
  be replaced by another Mega-capable Pokémon.
- Trainer level handicap: every trainer Pokémon up or down 5 to 50 levels, or all level 1
  or level 100. Works with trainer randomizing off.
- Pokémon around Lumiose (the Pokémon NPCs keep in the city).
- Random evolutions, trade evolutions by level, catch rate multiplier.
- Softlock prevention (on by default): a Rock Smash Pokémon and only base-game Pokémon in
  Wild Zone 1, and a Pikachu in Wild Zones 1-3.
- Experimental, CAN SOFTLOCK (off by default): shuffle the story's rogue Mega battles.

Additional mods (can be added or removed with "Apply to current mod", no re-randomizing)
- Sell the online-only Mega Stones (Mega Shard exchange or the stone shop).
- All shop Mega Stones available at any time.
- All Mega Stones in the shops cost 1.

Notes
- Don't combine with other mods that change data.trpfd.


LEGENDS: ARCEUS
---------------
Randomizer
- Starters: random or picked yourself, with the same options as Z-A. With "Show the new
  starters before choosing" (on by default), the scenes before you choose show the new
  starters. Some of Laventon's lines may still name or describe the original three, and the
  Japanese text keeps the original names.
- Wild Pokémon in every area (one_to_one, per area or random), similar strength, legendaries.
- Shiny odds for wild Pokémon: normal, x2 to x1024, or always shiny. The multipliers add a
  small code patch that only works on update 1.1.1.
- Every wild Pokémon is an alpha (off by default).
- Gift Pokémon. Fixed encounters (off by default, untested).
- Trainer Pokémon (random or one_to_one), evolution stage matches level, similar strength,
  trainer level handicap. Volo's Giratina is never changed.
- Random evolutions, trade evolutions also by level, catch rate multiplier.
- Softlock prevention (on by default): Bidoof, Starly and Shinx stay in the Obsidian
  Fieldlands (Mission 2) and Dusclops in the Cobalt Coastlands (Mission 10).

Additional mods
- All shop Poké Balls available from the start (Great, Ultra, Feather, Wing, Heavy and
  Leaden Balls).

Known issues
- Game bug, not the randomizer: a shiny Giratina (Origin Forme) using Shadow Force crashes
  the game. Shiny options together with legendaries can make this possible.
- Noble and legendary battles are not randomized.


Credits and licences
- Oodle decompression: ooz by powzix (GPL-3.0), compiled to WebAssembly and run with
  wazero (Apache-2.0). Window: go-webview2 (MIT) and go-winloader (ISC) with Microsoft's
  WebView2Loader (BSD-3-Clause); golang.org/x/sys and the Go runtime (BSD-3-Clause).
  Game data layouts informed by pkNX (GPL-3.0) and Trinity Mod Loader.
  Full licence texts: THIRD-PARTY-NOTICES.txt.
- Because it includes GPL-3.0 code, this program is distributed under GPL-3.0 (LICENSE.txt).
  Its full source code is in the Source folder (build steps in Source\BUILD.txt); anyone
  you share the program with may have it.
- No game files are included. Pokémon is © Nintendo, Creatures Inc. and GAME FREAK inc.
  This is a fan-made tool and is not affiliated with or endorsed by them.
