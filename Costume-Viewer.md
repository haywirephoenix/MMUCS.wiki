The Costume viewer shows the selected costume (`AKOS` block) in the Inspector's **Costume** section. It has **Chores**, **Cels** and **Resolved palette** as tabs above a **Preview**. Drag the splitter between them to share the height.

A costume is drawn in the colours of the room the game shows it in. That's usually the room whose file holds it, but not always: the ship that room 14 shows is kept in room 30's file, and drawn in room 14's colours.

## Tabs

- **Chores** lists the costume's animations by animation and direction (4 or 8 directions, depending on the costume). Select one and press **▶ Play**; the slider sets the speed in frames per second. **■ Stop** stops it.
- **Cels** lists every cel (image) in the costume. Select one to preview it.
- **Resolved palette** shows the colours in use. Hover over one for its index and value.

## Preview

The preview shows the selected cel or the playing animation. **Fit** and **1:1** zoom to fit or show actual pixels. **Options ▾** holds:

| Option | What it does |
|---|---|
| **Mode** | **Shader**: colours resolved on the GPU, as the game shows them. **Index**: the encoded colour indexes. **Raw**: colours resolved on the CPU. |
| **Alpha** | Transparent background |
| **Shadow** and its slider | Draws shadow pixels as a darkening colour, by the amount set |
| **Linear** | Smooth scaling instead of sharp pixels |
| **CelInfo** | The cel's size and offsets in the corner |

With the Room viewer's **Mod images** on, the preview draws the [mods'](Mods) cels in place of the game's. A hi-res mod's cels are drawn at their own resolution in Shader and Raw mode. Index mode still shows the game's data.

## Play in place

With **Play in place** ticked in Chores, a playing chore also appears in the [Room Viewer](Room-Viewer), at the place the open room puts this costume. It's on by default, and stops when playback stops. A mod's cel playing in place can be moved there (see [Moving a mod's image or cel](Room-Viewer#moving-a-mods-image-or-cel)).

## Exporting cels

**File ▸ Export costume cels…** writes the costume's cels as PNG files, with the Alpha, Shadow and Linear settings applied. To export every costume, or to export them as sprite sheets for upscaling, use [Exporting](Exporting).
