The Costume viewer shows the selected costume (`AKOS` block). It has its own panels, which you can rearrange like the main ones: **Cels**, **Preview**, **Chores** and **Palette**.

## Toolbar

| Control | What it does |
|---|---|
| **Mode** | **Shader**: colours resolved on the GPU, as the game shows them. **Index**: the encoded colour indexes. **Raw**: colours resolved on the CPU. |
| **Alpha** | Transparent background |
| **Shadow** and its slider | Draws shadow pixels as a darkening colour, by the amount set |
| **Linear** | Smooth scaling instead of sharp pixels |
| **Palette** | Which of the room's palettes to use |
| **Fit** / **1:1** | Zoom to fit, or show actual pixels |

## Panels

- **Cels** lists every cel (image) in the costume. Select one to preview it.
- **Preview** shows the selected cel or the playing animation, with the cel's size and offsets in the corner.
- **Chores** lists the costume's animations by animation and direction (4 or 8 directions, depending on the costume). Select one and press play; the slider sets the speed in frames per second.
- **Palette** shows the colours in use. Hover over one for its index and value.

## Play in place

With **Play in place** ticked in Chores, a playing chore also appears in the [Room Viewer](Room-Viewer), at the place the open room puts this costume. It's on by default, and stops when playback stops.

## Exporting cels

**File ▸ Export costume cels…** writes the costume's cels as PNG files, with the Alpha, Shadow and Linear settings applied. To export every costume, use [Exporting](Exporting).
