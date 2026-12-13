**Window ▸ Media player** (Ctrl+9) plays the game's cutscenes, music and speech with MMUCS's own decoders and mixer, the same pieces the [game window](Game-Window) uses. It reads the `.san` and `.bun` files in the game's `resource` folder, so open the game (`COMI.LA0`) first.

## The library

Pick **Cutscenes**, **Music** or **Speech** at the top of the list, and type in the filter box to narrow it by number, code, title or the words spoken. Speech has two more filters: the **scene** and the **speaker**, taken from the line's code (`BC·CB·301` is scene `BC`, speaker `CB`, line 301). Their names come from `Names/voice.json`, and the spoken text from the game's scripts.

Selecting an item plays it. **Space** plays and pauses, **Stop** goes back to the start, and the slider seeks.

## Music and speech

The timeline shows the sound's map: its regions, the jumps between them and its markers. Click it to seek.

Music loops as in the game. A jump with a **hook** is only taken once that hook is set: enter the number and press **Set hook**. **Leave loop** sets hook 128, so the next loop falls through once. The events list shows each marker, region, jump and skipped jump as it's heard, newest first.

## Cutscenes

The picture follows the cutscene's sound as it's heard. **Fit** and **1:1** size the picture, and **Frame info** shows the frame number and time over it.

### Subtitles and credits

Cutscene text is drawn over the picture in the game's own fonts and colours. It takes its colours from the palette on screen, so it fades with the picture.

- **Subtitles** shows or hides the spoken lines. Credits and captions ("Deep in the Caribbean") always show, as in the game.
- The **font list** chooses what the text is drawn with:

| Choice | What it does |
|---|---|
| **Game fonts (NUT)** | The game's fonts, pixel for pixel |
| **Typeface: …** | A TrueType or OpenType font, drawn smoothly at any zoom |
| **Folder: …** | An edited font folder (see [Font mods](#font-mods)) |

- **Font file…** adds any `.ttf`, `.otf` or `.ttc` file to the list. The typefaces in MMUCS's `fonts` folder are listed already: Caslon Antique and Weatherd SF, which COMI's fonts are drawn from, plus Roboto and Geist Mono.
- **Folder…** adds a font folder.

A typeface is sized so its capitals are as tall as the game font's, and sits on the game font's baseline, so lines land where the game puts them. It takes the game font's colours, including its dark outline where the font has one. A wider typeface wraps long lines sooner.

The choice is remembered for next time. The line under the frame readout says what the text is drawn with, or why a font couldn't be used.

## Font mods

The game's fonts are `resource/font0.nut` … `font4.nut`. **Export ▸ Fonts** unpacks each into a folder you can edit:

```
font/0000/font.json          line height, ink and outline values, each glyph's size
font/0000/glyph/0065.png     one PNG per character number (65 is A, 233 is é)
```

Cutscene subtitles use font 0. Captions and credit headings use font 4.

Edit the PNGs, or replace them with new ones of any size, then load the folder with **Folder…**. Pick a single `font/NNNN` folder, or the export folder that holds `font/`, to load every font in it.

- **Indexed PNGs** keep the game's values, so the glyph is coloured as the game colours it. The exported palette only makes the values visible: ink white, outline black, transparent clear. On screen, the colours come from the cutscene. Paint with the palette's existing entries, and keep the transparent entry clear.
- **Full-colour PNGs** (RGB, RGBA or greyscale) are drawn as painted, multiplied by the text's colour. White art takes the colour the game would have used, which is white for subtitles and black for the credits' names.
- **Missing glyphs** fall back to the game's, so a mod can change only a few characters.
- **A glyph's width** is how far the text moves on after it. In `font.json`, a glyph can also be given an `advance` (to move on by a different amount) and `x` and `y` offsets.
