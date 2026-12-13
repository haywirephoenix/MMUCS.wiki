## Download

Download the latest build for Windows, Linux or macOS from [Releases](https://github.com/haywirephoenix/MMUCS/releases/latest). The packages are self-contained, so you don't need to install .NET. Each platform has two:

- **MMUCS** (`MMUCS_<platform>`): the editor, with the viewers, the exporter, the media player, the game window and the modding tools.
- **MMUCS Player** (`MMUCS_Player_<platform>`): just the game window, for playing the game with mods.

To build it yourself, see [Building from Source](Building-from-Source).

## Open a game

1. Start MMUCS.
2. Open one of the game's resource files, such as `COMI.LA0`, with **File ▸ Open…** (Ctrl+O), by dragging it onto the window, or by passing it on the command line. MMUCS finds the other `.LA` files in the same folder.
3. The **Blocks** panel fills with the files' blocks. Select a room (`LFLF`) to show it in the [Room Viewer](Room-Viewer), a costume (`AKOS`) for the [Costume Viewer](Costume-Viewer), or a script for the [Script Viewer](Script-Viewer).

**File ▸ Open Recent** lists recent files. With **Reopen last file on startup** ticked, MMUCS opens the last game when it starts, and restores the room and block you had selected.

## Play the game

**Window ▸ Game** (Ctrl+0) opens the [game window](Game-Window). Press **►** or Space to start. MMUCS Player opens the same window on its own: start it with `COMI.LA0`, or without a file to open the game you opened last, here or in MMUCS.

To add mods, such as a FLAC soundtrack or hi-res art, press **Mods** in the game window's toolbar. See [Mods](Mods).

## Where MMUCS keeps its files

Everything is in `%LocalAppData%/MMUCS` on Windows, `~/.local/share/MMUCS` on Linux, or `~/Library/Application Support/MMUCS` on macOS. MMUCS Player shares it.

| File or folder | What it holds |
|---|---|
| `settings.json` | Preferences: recent files, view options, export choices, the game window's options, the mods repository, the last room and selection |
| `layout.json` | Which panels are shown, the column and splitter sizes, and the window position |
| `cache/` | Decoded images, so rooms and costumes open faster the next time. **File ▸ Clear decode caches** empties it. |
| `saves/<game>/` | The game's saves: `slot-NNN.mmucs-save` for the F1 menu's slots, and `quick.mmucs-save` for F6 |
| `recordings/` | Input recordings made with `--record` (see [Game Window](Game-Window#command-line-options)) |
| `tools/` | Upscalers installed from the [Modding Tools](Modding-Tools) |
| `review.json` | Objects and costumes marked for review in the Room viewer |
| `variables.json`, `scripts.json` | Your own variable and script names, if you add any (see [Naming Variables](Naming-Variables)) |
| `crash.log` | Details of any crash, for bug reports |

Mods aren't kept here. They live in `_mods` beside the game's `COMI.LA0`.
