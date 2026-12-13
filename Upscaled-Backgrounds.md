The **Upscaled Backgrounds** mod draws the game's rooms from 4× pictures, in full colour, in place of the 640×480 originals. The pictures are the game's own art, so the published mod ships without them: it holds the `mod.json` and a README listing every file it expects. This page covers making the pictures and getting them into the mod.

There are three ways in:

- **[Upscale in MMUCS](#1-upscale-in-mmucs).** The [Modding Tools](Modding-Tools) upscale the backgrounds straight from the game into the mod. This is the quickest way.
- **[Upscale with your own tools](#2-upscale-with-your-own-tools),** such as a de-dither pass and then ESRGAN in chaiNNer, and sort the results into the mod.
- **[Use a set you already have](#3-sort-a-set-into-the-mod).** Upscaled COMI sets are passed around with names like `1 - flKQzeB.jpg` that don't say which room is which. MMUCS works that out from the pictures.

## What you need

- MMUCS and the game's resource files (`COMI.LA0` and the others beside it).
- For the published mod's `mod.json` and file list: the **Upscaled Backgrounds** mod from the game window's **Mods** view. It goes in `_mods/UpscaledBackgrounds/` beside the game. You can also let the Modding Tools make the mod from scratch in the same folder.

Installing or updating the published mod replaces its folder, pictures and all, so move your pictures out before an update.

## 1. Upscale in MMUCS

1. Open the game in MMUCS, then **Window ▸ Modding tools** (Ctrl+-) ▸ **Backgrounds**.
2. Choose **Upscale with a model**.
3. Pick an upscaler and model:
   - **Real-ESRGAN**, **Real-CUGAN** or **waifu2x** run on the GPU through Vulkan. **Install** fetches the program the first time.
   - **Built-in** offers MMUCS's own xBRZ and Trace, on the CPU, with nothing to install.
4. Leave the scale at ×4 and the destination at **Default** (`_mods/UpscaledBackgrounds`), and press **Upscale**.

It upscales each room's background and its object images (as a sprite sheet per room), then packs the mod. Rooms 73 and 76 are left as they are, since they're meant to look low-res. Anything already in the mod is skipped, so a run can stop and carry on. To try a model first, tick **Only** and upscale a few rooms. See [Modding Tools](Modding-Tools#upscaling-with-a-model) for every setting.

The upscalers here don't remove the dither first (see below). If the dots bother you, use your own tools for that pass.

## 2. Upscale with your own tools

### Export the backgrounds

Choose **File ▸ Export…**. Tick **Room backgrounds** and **Room objects**, and untick **As sprite sheets** so each object image is a file of its own (see [Exporting](Exporting)). You get one picture per room, already named the way the mod expects:

```
rooms/014_fortbase/background.png
rooms/091_credits/objects/000_credit-page-2_f0.png
```

You only need the backgrounds and a handful of full-screen objects: the credits pages, the inventory backdrop and the save/load screens. The mod's README lists all 95.

### Upscale them

COMI's backgrounds are dithered. Upscaled as they are, the dither turns into a fine grid of dots. That's why the sets that look best use two passes:

1. **Remove the dither** with a 1× de-dithering model, at the game's own size.
2. **Upscale 4×** with an ESRGAN-family model (Real-ESRGAN, or a model trained for painted or pixel art).

Tools that run these models:

- **[chaiNNer](https://github.com/chaiNNer-org/chaiNNer)**: a node editor that chains the two models and runs a whole folder at once. Models are on [OpenModelDB](https://openmodeldb.info/) (search for "dither" and for a 4× model you like).
- **[Real-ESRGAN ncnn Vulkan](https://github.com/xinntao/Real-ESRGAN)**: one command for a folder, on any GPU (`realesrgan-ncnn-vulkan -i in -o out -s 4`). It has no de-dither step of its own, so run that first.

Things to keep to:

- **Every picture must come out at exactly one scale.** A 640×480 room must be 2560×1920 at 4×. A 2× model run twice is fine.
- **Keep the composition.** The pictures are matched to rooms by brightness, and they're drawn where the room's own pixels were. Cropping, padding or reframing breaks both.
- **Colour changes are fine.** Matching is done in greyscale, and the game tints the picture itself when a script fades or lights the room.
- PNG or JPEG both work.

If you upscaled the exported files in place, keeping their names and folders, the `rooms/` folder already is the mod: copy it into `_mods/UpscaledBackgrounds/`. Sorting it in anyway (below) is a good check, and it's what you need when the upscaler renamed or flattened the files.

## 3. Sort a set into the mod

MMUCS reads every room from the game files and matches each picture to a room by the picture itself, not by its name. Put all the upscaled pictures in one folder (subfolders and names don't matter), then:

1. In **Modding tools ▸ Backgrounds**, choose **I have my own upscaled images**.
2. **Source:** the folder of pictures. **Scale:** 4. **Destination:** **Default**, or the mod's folder.
3. Press **Match**. This writes nothing. Each line gives a picture, where it goes, its score (1.000 is a perfect match) and details such as the runner-up room. Look for low scores and close runner-ups.
4. When it looks right, press **Write mod**. Leave **Pack the mod when done** ticked.

From a clone of MMUCS, `mprobe backgrounds` does the same (see [Building from Source](Building-from-Source)):

```bash
dotnet run --project tools/mprobe -c Release -- --game /path/to/COMI/COMI.LA0 backgrounds /path/to/upscaled --scale 4
dotnet run --project tools/mprobe -c Release -- backgrounds /path/to/upscaled --scale 4 --out /path/to/COMI/_mods/UpscaledBackgrounds
```

### What it does with the pictures

- **One picture, one room:** the picture becomes `rooms/<room>/background.png`.
- **A room split across pictures:** a wide room shared out over two pictures is joined at their places into one background.
- **A room with an object drawn in:** a picture that shows an object's state on top of the background is matched against that room's objects at their places.
- **A full-screen object:** a picture that is all one object's frame is written to `rooms/<room>/objects/<frame>.png`, named as the export names it. This covers the credits pages, the inventory backdrop, the save/load screens, the recipe book and Stan's office.
- **Anything it couldn't place** (a score under 0.95, or a picture overlapping a better one of its room by more than a quarter) is copied to `_unplaced/` for you to sort by hand.
- **`mod.json`** gets `"scale": 4`, and its other fields are kept.

A complete 95-picture set gave 84 room backgrounds, 11 object images and nothing in `_unplaced`.

## 4. Check it and play

- **Modding tools ▸ Check mods** lists the hi-res backgrounds and object images by room, and flags any file whose name matches no room or object, or whose size is wrong for the scale.
- **Modding tools ▸ Pack** packs the mod if you didn't tick **Pack the mod when done**, so rooms open faster. It's worth doing for a set copied in by hand too.
- Open the [game window](Game-Window), turn the mod on in **Mods**, and play. The Room Viewer's **Mod images** toggle shows the pictures too (see [Room Viewer](Room-Viewer)).

A 4× set is large. For a 1080p screen, the Pack tool's **Copy at** ×2 makes a copy a quarter the size that reads four times faster, and switches the 4× mod off (see [Modding Tools](Modding-Tools#copies-at-a-lower-scale)).

## How the game draws them

- **Any mod whose `mod.json` has a `"scale"` above 1 is a hi-res mod.** Its pictures are drawn at their own resolution in full colour, not reduced to the game's palette.
- **Every file is optional.** A room without a `background.png` is drawn as the game draws it, so a partial set works.
- **Object images go at the object's place.** A `<name>.meta.json` beside one, with `{ "x": …, "y": … }` in game pixels, puts it elsewhere.
- **Fades and lighting:** when a script changes the room's colours, the picture is tinted by how the colours under it changed. It's left untouched when they haven't changed.
- **Characters and icons** are separate mods. Modding Tools ▸ **Actors** and **Icons** upscale them the same way (see [Mods](Mods#hi-res-mods)).
