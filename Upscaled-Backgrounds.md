The **Upscaled Backgrounds** mod draws the game's rooms from 4× pictures, in full colour, in place of the 640×480 originals. The pictures are the game's own art, so the published mod ships without them. It contains the `mod.json` and a README listing every file it expects. This page covers making the pictures and sorting them into the mod.

There are two ways in:

- **[Make your own set](#1-make-the-pictures)** from the game's backgrounds with an upscaler such as ESRGAN.
- **[Use a set you already have](#2-sort-them-into-the-mod).** Upscaled COMI sets are passed around with names like `1 - flKQzeB.jpg` that don't say which room is which. `mprobe backgrounds` works that out from the pictures.

## What you need

- The game's resource files (`COMI.LA0` and the others beside it).
- The **Upscaled Backgrounds** mod, from the game window's **Mods** view (**Install**). It goes in `_mods/UpscaledBackgrounds/` beside the game. Installing or updating it replaces that folder, so move your pictures out before an update.
- To sort a set: a clone of MMUCS and the .NET 10 SDK (see [Building from Source](Building-from-Source)). `mprobe` is a command-line tool in `tools/mprobe` that isn't part of the release packages.

## 1. Make the pictures

### Export the backgrounds

Open the game in MMUCS and choose **File ▸ Export…**. Tick **Room backgrounds** and **Room objects** (see [Exporting](Exporting)). You get one picture per room, already named the way the mod expects:

```
rooms/014_fortbase/background.png
rooms/091_credits/objects/000_credit-page-2_f0.png
```

From a clone, `mprobe export OUT --images` writes the same files.

You only need the backgrounds and a handful of full-screen objects: the credits pages, the inventory backdrop and the save/load screens. The mod's README lists all 95.

### Upscale them

COMI's backgrounds are dithered. Upscaled as they are, the dither turns into a fine grid of dots. That's why the sets that look best use two passes:

1. **Remove the dither** with a 1× de-dithering model, at the game's own size.
2. **Upscale 4×** with an ESRGAN-family model (Real-ESRGAN, or a model trained for painted or pixel art).

Tools that run these models:

- **[chaiNNer](https://github.com/chaiNNer-org/chaiNNer)**: a node editor that chains the two models and runs a whole folder at once. Models are on [OpenModelDB](https://openmodeldb.info/) (search for "dither" and for a 4× model you like).
- **[Real-ESRGAN ncnn Vulkan](https://github.com/xinntao/Real-ESRGAN)**: one command for a folder, on any GPU (`realesrgan-ncnn-vulkan -i in -o out -s 4`). It has no de-dither step of its own, so run that first.

Things to keep to:

- **Every picture must come out at exactly one scale.** A 640×480 room must be 2560×1920 at 4×. A 2× model run twice is fine. For a 2× or 8× set, pass that `--scale` below instead.
- **Keep the composition.** The pictures are matched to rooms by brightness, and they're drawn where the room's own pixels were. Cropping, padding or reframing breaks both.
- **Colour changes are fine.** Matching is done in greyscale, and the game tints the picture itself when a script fades or lights the room.
- PNG or JPEG both work.

If you upscaled the exported files in place, keeping their names and folders, the `rooms/` folder already is the mod: copy it into `_mods/UpscaledBackgrounds/`. Running step 2 anyway is a good check, and it's what you need when the upscaler renamed or flattened the files.

## 2. Sort them into the mod

`mprobe backgrounds` reads every room from the game files and matches each picture to a room by the picture itself, not by its name. Put all the upscaled pictures in one folder (subfolders and names don't matter), then from the MMUCS clone:

```bash
dotnet run --project tools/mprobe -c Release -- --game /path/to/COMI/COMI.LA0 backgrounds /path/to/upscaled --scale 4
```

This only prints the matches and writes nothing. Each line gives a picture's room, its score (1.0 is a perfect match), its place in the room and the runner-up room. Look for low scores and odd runner-ups. When it looks right, write the mod:

```bash
dotnet run --project tools/mprobe -c Release -- backgrounds /path/to/upscaled --scale 4 --out /path/to/COMI/_mods/UpscaledBackgrounds
```

(mprobe remembers the game after the first `--game`, so you can leave it out from then on.)

### What it does with the pictures

- **One picture, one room:** the picture becomes `rooms/<room>/background.png`.
- **A room split across pictures:** a wide room shared out over two pictures is joined at their places into one background.
- **A room with an object drawn in:** a picture that shows an object's state on top of the background is matched against that room's objects at their places.
- **A full-screen object:** a picture that is all one object's frame is written to `rooms/<room>/objects/<frame>.png`, named as the export names it. This covers the credits pages, the inventory backdrop, the save/load screens, the recipe book and Stan's office.
- **Anything it couldn't place** (a score under 0.95, or a picture overlapping a better one of its room by more than a quarter) is copied to `_unplaced/` for you to sort by hand.
- **`mod.json`** gets `"scale": 4`, and its other fields are kept.

A complete 95-picture set gave 84 room backgrounds, 11 object images and nothing in `_unplaced`.

## 3. Check it and play

```bash
dotnet run --project tools/mprobe -c Release -- mods
```

This lists the hi-res backgrounds and object images by room, and flags any file whose name matches no room or object.

```bash
dotnet run --project tools/mprobe -c Release -- boot --boot 14 --png out.png
```

This draws room 14 the way the game window does, and says whether the hi-res background is drawn as made or tinted.

Then open the game window, turn the mod on in **Mods**, and play. The Room Viewer's **Mod images** toggle shows the pictures too (see [Room Viewer](Room-Viewer)).

## How the game draws them

- **Any mod whose `mod.json` has a `"scale"` above 1 is a hi-res mod.** Its pictures are drawn at their own resolution in full colour, not reduced to the game's palette.
- **Every file is optional.** A room without a `background.png` is drawn as the game draws it, so a partial set works.
- **Object images go at the object's place.** A `<name>.meta.json` beside one, with `{ "x": …, "y": … }` in game pixels, puts it elsewhere.
- **Fades and lighting:** when a script changes the room's colours, the picture is tinted by how the colours under it changed. It's left untouched when they haven't changed.
- **Not covered yet:** characters and other costumes are still drawn at the game's resolution.
