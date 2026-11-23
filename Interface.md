## Panels

| Panel | Shows |
|---|---|
| **Blocks** | Every block in the open files, as a tree you can filter |
| **Metadata** | The selected block's fields |
| **Hex** | The selected block's bytes |
| **Room** | The selected room, with its objects and costumes |
| **Costume** | The selected costume: its cels, preview, chores and palette |
| **Script** | The selected room's scripts, decompiled |

Selecting a block shows it in the matching viewer. A room's scripts appear in the Script panel when the room is selected, and a script picked there selects its block in the tree.

Drag a panel's tab to move it, dock it beside another panel, or float it in its own window. **Window** lists every panel; untick one to hide it, and tick it to bring it back (for example after closing a floating window).

## Layouts

MMUCS saves your layout and window position when it closes, and restores them when it starts. **Layout ▸ Reset to default** goes back to the default arrangement: Blocks, Metadata and Hex on the left, Room and Script as tabs above the Costume viewer.

The default layout is stored in the repository as `src/MMUCS.Desktop/Layouts/layout.default.json`. To change it, arrange the panels, then copy the `Root` and `Costume` sections from your `layout.json` into it.

## Menus

| Menu | Items |
|---|---|
| **File** | Open…, Open Recent, Reopen last file on startup, Export…, Export room background…, Export costume cels…, Clear decode caches, Exit |
| **Window** | A checkbox for each panel, Media player |
| **Layout** | Reset to default |

## Keyboard shortcuts

On macOS, use Cmd in place of Ctrl.

| Where | Keys | Action |
|---|---|---|
| Anywhere | Ctrl+O | Open a game |
| | Ctrl+E | Export… |
| | Ctrl+M | Media player |
| | Ctrl+F | Filter the Blocks tree |
| | Ctrl+1 / Ctrl+2 / Ctrl+3 | Show the Room / Costume / Script viewer |
| Blocks filter | Enter / Esc | Go to the tree / clear the filter |
| Room and costume previews | Mouse wheel | Zoom around the cursor |
| | Middle- or right-drag, or Space + left-drag | Pan |
| | F or double-click | Zoom to fit |
| | 1 | Actual pixels |
| | + / − | Zoom in / out |
| Room objects list | Space | Show or hide the selected object |
| Script code | Ctrl+wheel, Ctrl + / − | Larger / smaller text |
| | Ctrl+0 | Reset the text size |
| | Ctrl+A / Ctrl+C | Select all / copy |
| Hex | Arrow keys, Page Up/Down, Home/End | Move the cursor (Ctrl+Home/End for the start or end) |
| | Ctrl+A / Ctrl+C / Esc | Select all / copy / clear the selection |
