## Download

Download the latest build for Windows, Linux or macOS from [Releases](https://github.com/haywirephoenix/MMUCS/releases/latest). The packages are self-contained, so you don't need to install .NET.

To build it yourself, see [Building from Source](Building-from-Source).

## Open a game

1. Start MMUCS.
2. Open one of the game's resource files, such as `COMI.LA0`, with **File ▸ Open…** (Ctrl+O), by dragging it onto the window, or by passing it on the command line. MMUCS finds the other `.LA` files in the same folder.
3. The **Blocks** panel fills with the files' blocks. Select a room (`LFLF`) to show it in the [Room Viewer](Room-Viewer), a costume (`AKOS`) for the [Costume Viewer](Costume-Viewer), or a script for the [Script Viewer](Script-Viewer).

**File ▸ Open Recent** lists recent files. With **Reopen last file on startup** ticked, MMUCS opens the last game when it starts, and restores the room and block you had selected.

## Where MMUCS keeps its files

Everything is in `%LocalAppData%/MMUCS` on Windows, or `~/.local/share/MMUCS` on Linux.

| File or folder | What it holds |
|---|---|
| `settings.json` | Preferences: recent files, view options, export choices, the last room and selection |
| `layout.json` | Your panel layout and window position |
| `cache/` | Decoded images, so rooms and costumes open faster the next time. **File ▸ Clear decode caches** empties it. |
| `variables.json` | Your own variable names, if you add any (see [Naming Variables](Naming-Variables)) |
| `crash.log` | Details of any crash, for bug reports |
