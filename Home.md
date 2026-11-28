MMUCS (Modular Media Unpacker Content Studio) is a desktop tool for exploring, viewing and exporting the data of SCUMM v8 games. It was built for **The Curse of Monkey Island** (COMI) and is tested only with it.

It opens the game's `.LA` files and shows:

- every block in the files, with its metadata and bytes
- rooms, with their objects, hotspots, walkboxes and the costumes their scripts place
- costumes (AKOS), with their cels, palettes and animations
- scripts, decompiled to readable SCUMM source
- cutscenes with their sound and subtitles, music and speech, in its media player

It also exports backgrounds, objects, costume cels, scripts, room data, cutscenes, audio and fonts in bulk.

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Downloading, opening a game, and where MMUCS keeps its files |
| [Interface](Interface) | Panels, menus, layouts and keyboard shortcuts |
| [Blocks, Metadata and Hex](Blocks-Metadata-and-Hex) | Browsing the block hierarchy and inspecting raw data |
| [Room Viewer](Room-Viewer) | Backgrounds, objects, costumes, hotspots and walkboxes |
| [Costume Viewer](Costume-Viewer) | Cels, shading, palettes, chores and Play in place |
| [Script Viewer](Script-Viewer) | Decompiled scripts, instructions, colours and variable names |
| [Media Player](Media-Player) | Cutscenes, subtitles, music, speech and font mods |
| [Exporting](Exporting) | The export wizard and what it writes |
| [Upscaled Backgrounds](Upscaled-Backgrounds) | Making a 4× backgrounds mod with ESRGAN, and sorting an upscaled set into it |
| [Naming Variables](Naming-Variables) | The variable map and the mscripts tool |
| [Building from Source](Building-from-Source) | Building, testing and making a release |
| [Contributing](Contributing) | Where help is most useful |

## Scope

MMUCS focuses on COMI, so it most likely won't work as expected with other SCUMM games. Adapting it to other titles is possible. It's shared early at the community's request and is not complete.

The legacy Godot version is on the `godot` branch.
