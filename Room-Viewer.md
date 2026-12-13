The Room viewer shows the selected room: its background, its objects, and the costumes its scripts place. MMUCS reopens the last room you viewed when it next opens the game.

Each object and costume is drawn in the palette the game shows it in. A room with several palettes draws most things in palette 0, and what its scripts show after switching palettes in that palette, such as Stan's desk in his office or the credits' pages.

## Toolbar

| Control | What it does |
|---|---|
| **View ▾** | Layers and overlays to show (below). Your choices are remembered. |
| **Show** | What the room starts with, and what **Reset** in the Objects panel goes back to (below) |
| **Background** | The room's own background (0), then each full-width (640px) object image, which some rooms use as alternative backgrounds |
| **Z-plane** | Which z-plane to draw, while **Draw z-planes** is on |
| **Fit** / **1:1** | Zoom to fit, or show actual pixels |
| **Objects** | Show or hide the Objects panel |

The line under the picture shows the room coordinates under the cursor, and what's there.

### Show

| Mode | Starts the room with |
|---|---|
| **Room start** | What the game shows when you enter the room |
| **Everything** | Every object image and placed costume, ignoring the entry scripts |
| **Hidden at start** | What the game hides on entry: the player, cutscene actors, later and closed states |
| **None** | Nothing |

## View options

| Option | Shows |
|---|---|
| **Background** | The room background |
| **Full-screen objects** | All 640px-wide object images over the background, such as overlays and alternative scenes |
| **Unused** | Object images the game never shows (listed in `unused-art.json`), in what the Show mode shows |
| **Mod images** | The [mods'](Mods) backgrounds, object images and costume cels in place of the game's, here and in the Costume viewer |
| **Hotspots** | Each object's clickable area |
| **Walkboxes** | The areas actors can walk |
| **Labels** | Object names on the picture |
| **Room bounds** | The room's edges |
| **Selection outline** | An outline round the selected objects |
| **Z-plane masking** | Hides the parts of actors behind the room's foreground, as the game does |
| **Draw z-planes** | Tints the room's z-planes: plane 1 red, 2 green, 3 blue, 4 yellow, 5 magenta, 6 cyan |

## Objects panel

Lists the room's objects. Gold names have an image, names in the Blocks tree's costume colour have a costume placed on them, and grey names are hotspots only. Hover over an object for a summary, such as its states or the actors and costume shown. A ⚑ marks one flagged for review.

- Click an object's eye to show or hide it, or select it and press Space. The eye at the top shows or hides them all. **Reset** goes back to what the Show mode starts with.
- Selecting an object selects its costume or image block in the Blocks tree, and opens it in the Inspector.

### Right-click menu

Right-click an object in the room or in the list, or several selected objects:

- **Show**, **Hide** or **Show only** it, and **Select** it. With nothing under the pointer: **Show all objects** or **Hide all objects**.
- **Link costume:** picks which costume an object shows, for costumes the matching can't place, such as an inventory item's placeholder hotspot. **Automatic** goes back to the match MMUCS works out, and **None** shows no costume. An unmatched costume gets **Link to object** instead. Links are saved.
- **Mark for review…:** saves a note on what looks wrong with an object or costume, with optional tags, for `tools/mroom`'s review command. **Clear review mark** removes it.

## Costumes in rooms

Many objects are animated by costumes rather than images, such as Wally at the cannon or the waterwheel in town. MMUCS reads the room's scripts to find which actors wear which costumes, where they're placed, which way they face and which animation they play, then draws each one at its place. It handles:

- costumes with 4 or 8 directions
- actors layered on top of each other, such as the five banjo strings, which are merged into one entry
- scripts that place an actor at 0,0 or change its costume part-way through
- the z-plane an actor's entry script leaves it behind

Costumes it can place but can't match to an object are listed as unmatched.

## Play in place

While a costume plays in the [Costume Viewer](Costume-Viewer) with **Play in place** ticked, the Room viewer shows that animation at the costume's place in the room. It's a quick way to check an animation in its scene. It's on by default.

## Mods in the Room viewer

With **Mod images** on, the room is drawn with the mods in `_mods` beside the game, as the [game window](Game-Window) draws them:

- A hi-res mod's background and object images, at their own resolution.
- Mod costume cels, a hi-res mod's at their own resolution, in the costume's own colours.
- A palette mod's object images and cels, taken into the game's colours.

The room shows the game's art at once when you switch rooms, then swaps in the mods' when they're loaded. A mod switched on or off in the game window, or made by the [Modding Tools](Modding-Tools), is read again without a restart.

### Moving a mod's image or cel

Select a mod's object image, or a mod's cel playing in place, and the room shows a move tool on it:

- Drag its centre or the image itself to move it both ways, or one of its arrows to move it one way. Hold Shift to keep to one way.
- The arrow keys nudge it a pixel, or ten with Shift. Esc during a drag puts it back where the drag began.

The Inspector's **Position** section shows where it's drawn: an object image's top-left in the room, or a cel's offset from the game's cel. Type there to move it too. **Save** writes the position to the mod's `meta.json`, and **Revert** goes back to the saved one. The game's own images and cels show their position, but it can't be changed.

## Object viewer

Selecting an object image block opens the Object viewer in the Inspector, with the object's **States** above a preview. Pick a state to preview its image, and to draw the object in that state in the Room viewer.
