Mods change what the [game window](Game-Window) plays and shows: a FLAC soundtrack in place of the game's music, hi-res backgrounds, objects and actors, a 16:9 widescreen view, or repainted images and cels. A mod holds only what it changes, laid out as an [export](Exporting) writes it, so an exported file can be edited and dropped into a mod.

## Installing mods

Click **Mods** in the game window's toolbar. The Mods view opens over the game, and the game pauses until you close it with the same button.

- The list shows the mods in the repository and the ones already in your `_mods` folder, with their kind, version, whether they're installed and their size. Search them, or filter by kind: Installed, Updates, Tester, Widescreen, Music, Images, Hi-res or Other. **⟳** reads the repository again.
- **Tick a mod** to switch it on, and untick it to switch it off. Ticking one that isn't installed downloads it. Unticking it before the download finishes stops the download. Up to three downloads run at once; the rest wait as Queued.
- **Click a mod** for its description. **Install**, **Update** or **Reinstall** downloads the repository's version in place of yours, staying on or off as it was. **Open Folder** shows the mod's folder.

Each download is checked against the SHA-256 the repository lists for it before it's installed. A mod can't write outside its own folder.

### Settings (⚙)

| Setting | What it does |
|---|---|
| **Repository** | The address of the `mods.json` that lists the mods. It's MMUCS's own ([MMUCS-mods](https://haywirephoenix.github.io/MMUCS-mods/mods.json)) unless you change it. **Test** checks an address, and **Default** goes back to MMUCS's. Anyone can host a repository: see [Publishing Mods](Publishing-Mods). |
| **Tester key** | Shows a repository's encrypted tester versions, if you have their key. They appear in the list as Tester and install like any other mod. A tester version takes the public one's place unless the public one is newer. |
| **Mods folder** | Where the mods are: `_mods` beside the game's `COMI.LA0`. **Create** makes it, **Open** shows it, and **Read again** picks up mods you copied in by hand. |

### Music mods need your own audio

Mods are shared without the game's art or music in them. A music mod brings the mapping of the soundtrack's files to the game's tracks, but you supply the audio: put your copy of the files in the mod's `music/` folder. A track whose file isn't there plays the game's own.

## How a mod is laid out

A mod is a folder in `_mods` with a `mod.json`:

```
_mods/COMI_FLAC_Music/mod.json                  "tracks": which audio plays for each game track
_mods/COMI_FLAC_Music/music/…/01 - ….flac        the audio, in any folder under music/
_mods/WideScreenMod/mod.json                     { "enabled": true, "widescreen": true }
_mods/WideScreenMod/rooms/022_clring-a/objects/041_clring-a-haggis-caber_f0.png
_mods/WideScreenMod/rooms/022_clring-a/objects/041_clring-a-haggis-caber_f0.meta.json
_mods/WideScreenMod/rooms/022_clring-a/costumes/akos_02A4A050/cel_048.png
_mods/WideScreenMod/rooms/022_clring-a/costumes/akos_02A4A050/meta.json
_mods/UpscaledBackgrounds/mod.json               { "enabled": true, "scale": 4 }
_mods/UpscaledBackgrounds/rooms/014_fortbase/background.png
_mods/UpscaledBackgrounds/rooms/069_stancrpt/objects/048_stans-office_f0.png
```

Mods are read in folder-name order. Where two replace the same thing, the first wins, except that a hi-res mod's costume cel wins over a palette mod's. A folder whose name starts with `.` isn't a mod.

### mod.json

```json
{
  "enabled": true,
  "name": "Upscaled Backgrounds",
  "version": "1.2.0",
  "category": "Hi-res",
  "description": "Every room's background at 4×.",
  "scale": 4,
  "widescreen": false,
  "tracks": { }
}
```

| Field | What it does |
|---|---|
| `enabled` | `false` switches the mod off. The Mods view's tick box sets it. |
| `name`, `version`, `category`, `description` | Shown in the Mods view. `description` can be a string or an array of lines. |
| `scale` | Over 1 makes a [hi-res mod](#hi-res-mods): that many of its pixels to a game pixel |
| `widescreen` | `true` turns on the [16:9 view](#widescreen) while the mod is on |
| `tracks` | Maps the game's music tracks to audio files ([music mods](#music-mods)) |

## Kinds of mod

### Music mods

`tracks` maps a game track, named by its number as the export names it (`"1100"` or `"1100-Hold1"`), to a file under the mod's `music/` folder. A file is found by its path there, or by its name in any folder under it. The value is the file's name, or an object that says which stretch to play and how to loop it:

```json
"tracks": {
  "1099-Menu": "01 - The Adventure Continues.flac",
  "1100-Hold1": { "file": "03 - The Curse of Monkey Island.flac", "start": 12.5, "end": "2:31", "loopStart": 20, "loop": true, "fadeMs": 500 }
}
```

- Times are seconds, or `m:ss.s`. The track plays from `start` to `end`, by default the whole file.
- When it loops, it jumps from `loopEnd` (by default `end`) back to `loopStart` (by default `start`), crossfading over `fadeMs`.
- Without `loop`, it loops when the game's own track loops, so an interlude that ends still ends.
- A blank file is a track still to be mapped, and is skipped.

Tracks decode as they play, so a long FLAC starts at once.

### Palette mods: object images and costume cels

A PNG named as the export names an object image or a costume cel is drawn in its place, in the game's colours. It can be any size.

- **Object images** go in `rooms/<room>/objects/`. The object's `.meta.json` beside it can give its top-left in the room, `{ "x": 232, "y": 392 }`, and `"shadowTable": 7` picks the shadow table its shadow pixels use.
- **Costume cels** go in `rooms/<room>/costumes/akos_<offset>/`. The folder's one `meta.json` gives each cel's offset from the game cel's top-left: `{ "cels": { "cel_048": { "x": -13, "y": 0 } } }`. A cel it doesn't list stays at the game cel's corner.

Each pixel is taken into the game's palette: the room's for objects, the costume's for cels. A dark pixel at least a fifth opaque (the export's 40% black) is a shadow, drawn as the game draws shadows. The Inspector's **Position** section in MMUCS moves a palette mod's image or cel and saves its offset.

### Hi-res mods

A mod with `"scale"` over 1 has that many of its pixels to a game pixel, so a 4× mod's 640×480 room is 2560×1920. Its pictures are drawn at their own resolution and in full colour:

- `rooms/<room>/background.png` replaces the room's background.
- Object images replace the objects', including drawn objects such as the credits' pages and the inventory's backdrop. The cursor uses them too when the game makes it an object's image, such as an inventory item held.
- Costume cels, laid out as for a palette mod, each PNG the cel's area times the scale. They're placed, scaled and mirrored as the game's cel, cut by its z-planes and shaded by the game's own shadows.

When the game changes its colours (fades, lights, the night), each hi-res pixel is tinted by how the colour under it changed, so the art fades and lights with the room. The game window's **Even actor tint** option tints a hi-res actor by the room's light as a whole (see [Game Window](Game-Window#options)).

A hi-res actor scaled small (below 96 of 255, by default) is drawn from the game's own cels, which keeps memory down. Ctrl+R in the game window changes the scale.

### Overlays

An object image's `.meta.json`, or a cel's entry in its costume's `meta.json`, can say `"base": "game"`:

```json
{ "x": 224, "y": 392, "base": "game" }
{ "cels": { "cel_048": { "x": -13, "y": 0, "base": "game" } } }
```

The PNG is then drawn over the game's own image or cel instead of in its place, so it needs only the pixels its author drew. A pixel with an alpha of exactly 1 (of 255) erases the game's pixel under it. This is how a mod is shared without holding the game's art.

### Widescreen

`"widescreen": true` makes the game window show a 16:9 view while the mod is on. Wide rooms fill the canvas beside the 640-wide screen, and the camera keeps the whole canvas inside the room. Without such a mod, every room is seen through the 640×480 screen, as ScummVM shows it. The flag works on its own, so a widescreen mod needs no pictures, though it usually brings extended art for the rooms' edges.

### Sprite sheets

A costume or objects folder can hold sprite sheets as the export writes them: a sheet's PNG with its `<same name>.sheet.json`. A sheet gives the mod every image its layout lists, so an upscaled sheet goes into a mod as it comes out of the upscaler, without cutting it up. Its picture can be the layout's size times any whole number. A PNG at an image's own path wins over the sheet's.

### Packs

A mod's costume folders, objects folders and backgrounds can be packed into one `images.mmpack` per folder. Packs read much faster than PNGs, and their pixels are cleaned as they're packed, so they're smaller too. A loose PNG beside a pack wins over the pack's.

The [Modding Tools](Modding-Tools)' Pack tool packs and unpacks a mod, and can copy a hi-res mod at a lower scale for smaller screens. Packs have versions: packing an older pack again brings it up to date, and takes out images made from an older export (see [Modding Tools](Modding-Tools)).

## Seeing mods in the viewers

The Room viewer and Costume view draw mods too while their **Mod images** toggle is on, hi-res cels at their own resolution. A mod switched in the game window, or made by the modding tools, is read again by the viewers without a restart.

## Making and checking mods

- [Modding Tools](Modding-Tools) upscales the game into a hi-res mod, places upscaled art, checks mods and packs them.
- [Publishing Mods](Publishing-Mods) covers sharing a mod without the game's art and hosting a repository.
- `mprobe mods` does all of this from the command line. Its [README](https://github.com/haywirephoenix/MMUCS/blob/avalonia/tools/mprobe/README.md#mods) has every option.
