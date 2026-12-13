MMUCS can play The Curse of Monkey Island. It runs the game's own scripts and draws rooms, objects and actors as the engine draws them. It plays the videos, speech, subtitles and Digital iMUSE music, and it saves and loads games. It also draws any [mods](Mods) you have installed, such as hi-res backgrounds and actors or a FLAC soundtrack.

## Opening the game

There are three ways to open it:

- **In MMUCS:** open a game, then **Window ▸ Game** (Ctrl+0).
- **MMUCS Player:** a program of its own, with only the game window and no editor. It comes as a separate download on the [Releases](https://github.com/haywirephoenix/MMUCS/releases/latest) page. Start it with a game file (`MMUCSPlayer path/to/COMI.LA0`). Without one, it opens the game you opened last, in the Player or in MMUCS, or asks you to choose `COMI.LA0`.
- **From the command line:** `MMUCS --game [FILE]` opens just the game window, as MMUCS Player does.

The game doesn't start on its own. Press **►** (Play) or Space to boot it.

### Command-line options

MMUCS Player takes these options, and so does `MMUCS --game`.

| Option | What it does |
|---|---|
| `--boot N` | Starts the game at once with boot parameter N, as ScummVM's `-b` does. COMI uses it to start in a room. |
| `--load SAVE` | Starts the game and loads a save: a slot's number (as the F1 menu numbers them), `quick` for the quick save, or a save file's path. |
| `--record [OUT]` | Writes every input that reaches the game to OUT, or by default to a dated file in the `recordings` folder. When you quit, it prints the `mprobe` command that replays the recording without a window. |
| `--replay [REC]` | Plays a recording back in the window, by default the latest one. When the recording ends, the game is yours to play. Not with `--load`. |
| `--verbose` | Logs more as it happens: rooms, videos, sounds and inputs, each with the game's time. |
| `--frame-stats` | Logs frame timing every two seconds, as Ctrl+F does. |

`--boot`, `--load` and `--replay` start the game straight away, without waiting for Play.

## Playing

Click the picture to capture the mouse. The system pointer hides and stays inside the picture, and the game draws its own cursor. Press **Ctrl+Alt**, Pause, Stop, or leave the window to let it go.

The game plays as the original does: hold the button on a hotspot for the verb coin, and use the inventory, dialogue and cutscenes as usual. A few things are handled by the window, not the game:

| Keys | Action |
|---|---|
| Space | Starts the game, then pauses and carries on where the game allows it |
| Esc | Skips a video, or a cutscene where the game allows it |
| F1 | The game's menu: save, load, sliders for effects, voice and music, and quit |
| F6 / F4 | Quick save / quick load. A note in the top right says whether it worked. |
| Ctrl+T | Voice modes: speech only, speech and subtitles, subtitles only |
| F11 | Full screen. F11 again comes back. |
| F12 | The [debug console](#debug-console) |
| Ctrl+Alt | Lets the mouse go |

## Toolbar

| Button | What it does |
|---|---|
| **►** / **❚❚** | Play / Pause. Pause stops the game where it is and lets the mouse go. |
| **■** | Stops the game, as its own Quit does. Play boots it afresh. |
| **Options** | The options below |
| **Mods** | Shows the Mods view over the game, which pauses meanwhile: install and update mods and switch them on or off. See [Mods](Mods). |
| **Full screen** | Fills the screen, borderless and without the toolbar (F11) |

### Options

The options are remembered for next time.

| Option | Default | What it does |
|---|---|---|
| **Show Info** | On | A status line under the toolbar: the room, the music playing and what the game is doing |
| **Smooth camera** | On | The camera eases after its target, and walking actors glide with it while it moves. Off: they step as SCUMM's do. |
| **Smooth walk** | On | Walking actors glide between frames all the time, and their size changes as smoothly as their position. Off: they step as SCUMM's do, so their feet stay planted. Needs Smooth camera. |
| **Smooth scaling** | On | Actors further away are drawn from their full-size frame and scaled down smoothly. Off: they're shrunk as SCUMM shrinks them, dropping rows and columns, which change at every step. Ctrl+U switches it. |
| **Even actor tint** | On | A hi-res actor takes a room's light as a whole, so one lit in only some of its colours (Lafoot's skin at night) has no patches. An effect on one colour, like Bill's glow, is kept. Off: each colour is tinted as the game tints it. |
| **Font** | Caslon Antique | What the game's text is drawn in: the game's own fonts, a typeface or a font mod. See [Media Player](Media-Player#subtitles-and-credits). |

None of these change what the scripts see. The game plays the same either way.

## Saves

Saves are kept in the `saves/<game>` folder under MMUCS's data folder (see [Getting Started](Getting-Started#where-mmucs-keeps-its-files)): `slot-NNN.mmucs-save` for the F1 menu's slots, each with a thumbnail, and `quick.mmucs-save` for the quick save. MMUCS Player and the game window in MMUCS share them.

## Debug console

F12 opens a console over the game, and F12 or Esc closes it. The game goes on while it's open, but the console has the keys. Enter runs a line, Up and Down go through the history, and Tab completes command names and variable names.

| Command | What it does |
|---|---|
| `help [command]` | Lists the commands, or says what one does |
| `room` | Shows the current room |
| `room n` | Goes to room n as the game's own code does, with Guybrush at a door or spot, or left out of a close-up |
| `room n doors` | Lists room n's ways in |
| `room n k` | Goes to room n by the k-th way in that `doors` lists |
| `room n scummvm` | Goes to room n as ScummVM's console does, taking Guybrush along where he stood |
| `actor [n [x y \| costume c \| show \| hide]]` | Lists the room's actors, shows actor n, or moves, dresses, shows or hides it |
| `object [n [state s \| owner o \| pickup]]` | Lists the room's objects, shows object n, or sets its state or owner, or has Guybrush pick it up |
| `scripts` | Lists the running scripts |
| `script n run\|kill` | Starts script n, or stops every copy of it |
| `var n\|name [value]` | Shows or sets a global variable. Part of a name lists the names that contain it. |
| `bitvar n\|name [0\|1]` | Shows or sets a bit variable |
| `camera [x y]` | Shows the camera, or moves it |
| `pause [on\|off]` | Pauses or carries on, as the toolbar does |
| `debug [on\|off]` | Switches the verbose trace in the log |
| `faults` | Says how many script faults there were, and the last one |

Commands that change the game are recorded with `--record`, so a replay goes where the game went.

Variable names come from the variable map. See [Naming Variables](Naming-Variables).

## For testing

These keys are for working on MMUCS and its mods:

| Keys | Action |
|---|---|
| Ctrl+F | Shows the frame rate and render time graph, and logs frame timing every two seconds |
| Ctrl+H | Holds actors' animation frames, to tell walk animation from movement |
| Ctrl+U | Switches Smooth scaling |
| Ctrl+R | Steps the scale at which actors start using a mod's hi-res cels: 0 (always), 64, 96, 128, 160, 192, 256. Below it, an actor is drawn from the game's own cels. The default is 96 (of 255), and the choice is remembered. |
