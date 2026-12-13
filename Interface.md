## The main window

The main window has three columns:

| Column | Panels |
|---|---|
| **Left** | **Blocks**: every block in the open files, as a tree you can filter |
| **Middle** | **Room** and **Script**, as tabs: the selected room with its objects and costumes, and its scripts decompiled |
| **Right** | **Inspector**: the selected block's details, in sections that fold open and closed |

The Inspector's sections are:

| Section | Shows |
|---|---|
| **Metadata** | The selected block's fields |
| **Position** | Where the selected object image or costume cel is drawn. For a mod's image or cel, it moves it and saves where it goes (see [Mods](Mods#palette-mods-object-images-and-costume-cels)). Shown only when there's something to place. |
| **Costume** or **Object** | The [Costume Viewer](Costume-Viewer) for a costume, or the object image viewer for an object |
| **Hex** | The selected block's bytes (see [Blocks, Metadata and Hex](Blocks-Metadata-and-Hex)) |

Selecting a block shows it in the matching viewer. A room's scripts appear in the Script tab when the room is selected, and a script picked there selects its block in the tree. A tab that gets new content while it's behind the other shows a dot.

Panels stay in their columns. The **Window** menu shows and hides them, and a column with nothing shown folds away. Drag the splitters between columns to resize them.

The [Media Player](Media-Player), [Game Window](Game-Window) and [Modding Tools](Modding-Tools) open in windows of their own.

## Layout

MMUCS saves which panels and sections are shown, the column widths, the splitters inside the viewers and the window's position when it closes, and restores them when it starts. **Layout ▸ Reset to default** shows Blocks, Room, Script and the Inspector again at their default widths.

## Menus

| Menu | Items |
|---|---|
| **File** | Open…, Open Recent, Reopen last file on startup, Export…, Export room background…, Export costume cels…, Clear decode caches, Exit |
| **Window** | Room, Script, Blocks, Inspector · Costume, Object, Metadata, Hex · Media player, Game, Modding tools |
| **Layout** | Reset to default |

In the Window menu, the panels and Inspector sections are tick boxes, ticked while they're shown.

## Keyboard shortcuts

On macOS, use Cmd in place of Ctrl. The number keys on the number pad work too.

| Where | Keys | Action |
|---|---|---|
| Anywhere | Ctrl+O | Open a game |
| | Ctrl+E | Export… |
| | Ctrl+F | Filter the Blocks tree |
| | Ctrl+1 / Ctrl+2 | Room / Script tab |
| | Ctrl+3 / Ctrl+4 | Blocks / Inspector panel |
| | Ctrl+5 – Ctrl+8 | Costume, Object, Metadata, Hex section of the Inspector |
| | Ctrl+9 | Media player |
| | Ctrl+0 | [Game window](Game-Window) |
| | Ctrl+- | [Modding tools](Modding-Tools) |
| Blocks filter | Enter / Esc | Go to the tree / clear the filter |
| Room and costume previews | Mouse wheel | Zoom around the cursor |
| | Middle- or right-drag, or Space + left-drag | Pan |
| | F or double-click | Zoom to fit |
| | 1 | Actual pixels |
| | + / − | Zoom in / out |
| Room preview, moving a mod image | Arrow keys | Nudge it a pixel, or ten with Shift |
| | Esc | Put it back where the drag began |
| Room objects list | Space | Show or hide the selected object |
| Script code | Ctrl+wheel, Ctrl + / − | Larger / smaller text |
| | Ctrl+0 | Reset the text size |
| | Ctrl+A / Ctrl+C | Select all / copy |
| Hex | Arrow keys, Page Up/Down, Home/End | Move the cursor (Ctrl+Home/End for the start or end) |
| | Ctrl+A / Ctrl+C / Esc | Select all / copy / clear the selection |

A panel's shortcut brings its tab to the front, or hides it if it's already in front. A section's shortcut opens or folds it. While the script code has the keys, Ctrl+0 and Ctrl+- size its text rather than opening the game window or the modding tools.

The game window has shortcuts of its own: see [Game Window](Game-Window#playing).
