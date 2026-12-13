The Modding Tools make and look after [mods](Mods). They upscale the game into a hi-res mod, sort art you upscaled yourself into one, pack a mod so it loads faster, and check what each mod replaces.

Open them with **Window ▸ Modding tools** (Ctrl+-) once a game is open. The tools are listed on the left:

| Tool | What it does |
|---|---|
| [Backgrounds](#backgrounds) | Upscaled room backgrounds and object images into a hi-res mod |
| [Actors](#actors) | Upscaled costume cels into a hi-res mod |
| [Icons](#icons) | Inventory icons and cursors into a hi-res mod |
| [Pack](#pack) | Packs a mod's images so they load faster, unpacks them, or copies a mod at a lower scale |
| [Check mods](#check-mods) | What each mod replaces, and what's wrong |

A long run shows its progress at the bottom of the window, with **Cancel**. Closing the window cancels it too.

## Upscaling with a model

Backgrounds, Actors and Icons can each upscale straight from the loaded game, with no export first. Choose **Upscale with a model**.

| Setting | What it does |
|---|---|
| **Upscaler** | Which program upscales. See [Upscalers](#upscalers). |
| **Model** | The upscaler's model. Each tool remembers its own, so the icons can use a different model from the backgrounds. |
| **Scale** | The mod's scale: ×4 makes a 640×480 room 2560×1920. The scales offered are the model's. |
| **More models** | Ready-made models to fetch with **Get**, from Upscayl's custom models, each under its author's licence |
| **Destination** | The mod folder to write. **Default** is `_mods/UpscaledBackgrounds`, `_mods/UpscaledActors` or `_mods/UpscaledIcons`. |
| **Which** | **Only** N **from #** M upscales a few, to try a model or to go in chunks. The start moves on after each run. |
| **Redo** | Upscales again what's already in the mod. Without it, anything already there is skipped, packed mods included, so a stopped run carries on where it left off. |
| **Pack the mod when done** | Packs the mod's images once they're written (see [Pack](#pack)). On by default. |

**Upscale** runs it, listing each picture with its size, time and any problem. A new mod gets a `mod.json` with the scale, switched on. An existing mod keeps its `mod.json` and gets the new scale. If its scale changes, upscale what's already in it again with Redo, or use another mod.

What each tool upscales:

- **Backgrounds:** each room's background, and its object images as a sprite sheet. The inventory's backdrop counts as a background.
- **Actors:** each costume's cels, as a sprite sheet per costume. The verb coin's included.
- **Icons:** the inventory icons and cursors, as one sheet. They're drawn in a style of their own, so they get a model of their own.

Some things are left out:

- A room the game has on both discs is upscaled once, and the mod covers both.
- Rooms 73 and 76 are meant to look low-res, so nothing of theirs is upscaled.
- The logo room's background and objects never reach the screen, so they're skipped. Its costumes are used everywhere, so they're kept.

### Upscalers

| Upscaler | Notes |
|---|---|
| **Real-ESRGAN** | Default model `realesrgan-x4plus-anime`. Has the most ready-made models to fetch. |
| **Real-CUGAN** | Trained on anime drawings: cleaner lines and flat fills |
| **waifu2x** | Cleans up and enlarges drawings: flat colours with clean edges |
| **Built-in** | MMUCS's own pixel-art scalers, **xBRZ** and **Trace**. They run on the CPU, with nothing to install. |

The neural upscalers aren't part of MMUCS. **Install** fetches the program's portable build (35–46 MB) from its GitHub release into the `tools` folder in MMUCS's data folder. **Choose program…** uses a copy you already have, and one on the PATH is found too. They run on the GPU through Vulkan.

MMUCS handles see-through pixels itself: a picture with transparency goes through the upscaler twice, once for its colours and once for its alpha, and the two are put back together.

## Using your own upscaled art

Backgrounds and Actors can also take art you upscaled yourself, in any program. Choose **I have my own upscaled images** (or **cels**).

For a step-by-step guide to making a backgrounds set with ESRGAN and sorting one into a mod, see [Upscaled Backgrounds](Upscaled-Backgrounds).

1. **Source:** the folder of upscaled images.
2. **Scale:** how much larger they are than the game's.
3. **Destination:** the mod to write.
4. **Match** works out where each image goes, without writing anything. Review the list: a score of 1.000 is a perfect match, and a runner-up close behind is worth a look.
5. **Write mod** makes the mod. Images that matched nothing are copied to `_unplaced` in the mod, to sort by hand.

How images are matched:

- **Backgrounds:** the images can have any names. Each is shrunk to the game's size and matched with every room by its picture, in grey, so the upscaler's colours don't matter.
- **Actors:** cels kept in the export's folders and names (`rooms/…/costumes/akos_…/cel_NNN.png`) go straight to their cel. Any other image is shrunk and matched against every cel of that size, in colour and with its see-through parts. A drawing several costumes share goes to all of them. A cel drawn larger than the game's needs its offset in a `meta.json` beside it, as the export's folders keep them.

## Pack

Packing puts each costume folder's and objects folder's images (PNGs, sheets and their layouts) into one `images.mmpack`, and a room's background into its own. The game reads a pack about four times faster than the PNGs, so rooms open sooner. What the game never shows, such as the colour under see-through pixels and an opaque picture's alpha, is left out, so a pack is often smaller than its PNGs.

The tool lists the mods in `_mods` with their images and size on disk. Pick one:

- **Pack** packs it. Older packs in it are packed again, which cleans and shrinks them.
- **Unpack** writes the PNGs back, with the same pixels as shown, to edit them.
- **Open mod folder** shows it.

A PNG or sheet put into a packed folder is used before the pack's, so an image can be changed without unpacking. Pack again to take it in. A folder whose sheets have problems (see [Check mods](#check-mods)) is left as it is.

### Packs made from an older export

Two fixes to the export changed what upscaled art should be made from:

- Costumes were exported with the palette's black see-through, so upscaled cels had gaps where their black outlines should be (costume 318).
- Some objects were exported in the wrong palette, so they upscaled in the wrong colours (Stan's desk and paper, and the credits' pages).

The Pack tool flags packs made before these fixes. Packing one checks it, keeps what was made right and takes out what wasn't, listing each. The game draws what was taken out in game pixels until it's upscaled again: run the upscaler again, and it redoes just those.

### Copies at a lower scale

A 4× mod is large. A 2× copy is a quarter of the pixels, reads four times faster, and is enough for a 1080p screen.

For a hi-res mod, **Copy at** a lower scale, **named** and **in _mods/** make a new mod beside it. Every picture is halved as the game halves a far-away actor's, and the original is only read. With **Turn this mod off once the copy is made** ticked (the default), the original is switched off so the copy takes its place.

When the copy exists already, the button reads **Rebuild copy** and makes it again in its place. Use it after the original changes, or to take in a newer MMUCS's fixes. The copy keeps its name and stays on or off as it was. It's built in a hidden folder and swapped in only when it's complete, so a cancelled or failed rebuild leaves the old copy as it was.

The result's lines scroll in a box of their own. **Clear** takes them away.

## Check mods

**Check** reads the mods in `_mods` as the game reads them and reports what each one replaces, and the files the game won't use:

- a name that's no room, object or costume cel
- a picture that won't read, or is the wrong size for the mod's scale
- a sheet that doesn't match its layout
- a music track with no audio yet

A mod that's off isn't checked. Where two mods replace the same thing, the first by folder name wins, as in the game. **Also decode every FLAC and check its MD5** checks a music mod's audio against the soundtrack it was made for. It's slow.

## From the command line

`mprobe mods` does all of this from the command line, and more: placing cel offsets, stripping a mod to share, comparing a copy with its original. See [the mprobe README](https://github.com/haywirephoenix/MMUCS/blob/avalonia/tools/mprobe/README.md#mods).
