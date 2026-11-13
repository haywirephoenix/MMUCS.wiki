The Room viewer shows the selected room: its background, its objects, and the costumes its scripts place. MMUCS reopens the last room you viewed when it next opens the game.

## Toolbar

| Control | What it does |
|---|---|
| **View ▾** | Layers and overlays to show (below). Your choices are remembered. |
| **Background** | The room's own background (0), then each full-width (640px) object image, which some rooms use as alternative backgrounds |
| **Palette** | Which of the room's palettes to use |
| **Fit** / **1:1** | Zoom to fit, or show actual pixels |
| **Objects** | Show or hide the Objects panel |

The line under the picture shows the room coordinates under the cursor, and what's there.

## View options

| Option | Shows |
|---|---|
| **Background** | The room background |
| **Objects** | Object images, in the state the room starts with |
| **Full-screen objects** | All 640px-wide object images over the background, such as overlays and alternative scenes |
| **Unmatched costumes** | Costumes the room's scripts place that no object claims, such as the player in a cutscene costume |
| **Hotspots** | Each object's clickable area |
| **Walkboxes** | The areas actors can walk |
| **Labels** | Object names on the picture |
| **Room bounds** | The room's edges |

## Objects panel

Lists the room's objects. Gold names have an image, red names have a costume placed on them, and grey names are hotspots only. The second line gives a summary, such as states or the actors and costume shown.

- Tick or untick an object to show or hide it, or select it and press Space. The box at the top shows or hides them all.
- Selecting an object selects its costume or image block in the Blocks tree. A costume also opens in the [Costume Viewer](Costume-Viewer).

## Costumes in rooms

Many objects are animated by costumes rather than images, such as Wally at the cannon or the waterwheel in town. MMUCS reads the room's scripts to find which actors wear which costumes, where they're placed, which way they face and which animation they play, then draws each one at its place. It handles:

- costumes with 4 or 8 directions
- actors layered on top of each other, such as the five banjo strings, which are merged into one entry
- scripts that place an actor at 0,0 or change its costume part-way through

Costumes it can place but can't match to an object are listed as **Unmatched costumes**.

## Play in place

While a costume plays in the [Costume Viewer](Costume-Viewer) with **Play in place** ticked, the Room viewer shows that animation at the costume's place in the room. It's a quick way to check an animation in its scene. It's on by default.
