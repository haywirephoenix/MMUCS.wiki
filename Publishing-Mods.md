A mod is shared through a **repository**: a `mods.json` that lists mods and their zips, on any web host. The game window's Mods view installs from MMUCS's own repository, [MMUCS-mods](https://haywirephoenix.github.io/MMUCS-mods/), unless a player points it at another (see [Mods](Mods#settings-)). This page covers getting a mod ready to share, and running a repository of your own on GitHub Pages.

## Share only your own work

A mod is shared without the game's art or music, so that players use their own copy of the game:

- **Palette mods** become overlays: each picture keeps only the pixels you drew, and is drawn over the player's own game.
- **Music mods** keep their `mod.json` and an empty `music/` folder. Players add their own soundtrack files.
- **Hi-res mods** keep their `mod.json` and folders but none of their pictures or image packs, since an upscale is the game's art all through. Share how you made them instead: which upscaler and model, and the [Modding Tools](Modding-Tools) settings. Players can then make the same mod themselves.

`mprobe mods --strip` does this. mprobe isn't in the release packages, so run it from MMUCS's source (see [Building from Source](Building-from-Source)):

```bash
dotnet run --project tools/mprobe -c Release -- mods --strip                          # every enabled mod, to _mods_shared/ beside the game
dotnet run --project tools/mprobe -c Release -- mods --strip WideScreenMod --out shared  # one mod, somewhere else
```

- Pixels that come out the same as the game's are made see-through. Game pixels the picture left out are marked to be erased, and the picture is widened if it needs to reach them.
- Each overlay is drawn again and checked against the mod as it was. Any difference is reported, and the run fails.
- A picture where little matches the game's is flagged as **a repaint, or the game's art moved**. The tool can't tell these apart, so check it's your own work before publishing it.
- Every folder is kept, even an empty one, so the copy shows players where their files go.
- Image packs (`images.mmpack`) are always left out. To share a packed palette mod, unpack it first (Modding Tools ▸ Pack ▸ **Unpack**) so its images become overlays.
- Lower-scale copies, such as a `_2x` mod, aren't worth sharing: players make their own with the Pack tool.

To start a costume cel mod with every costume's folder ready to fill, `mprobe mods --layout DIR` writes `rooms/<room>/costumes/akos_<offset>/` into DIR for each costume, each with a `.gitkeep`.

## Your own repository

MMUCS's source has a template for a repository on GitHub Pages in `mods-repo-template/`. It holds:

| File | What it is |
|---|---|
| `mods.json` | The list MMUCS reads |
| `index.html` | A page listing the mods for people browsing |
| `deploy.py` | Publishes the mods under `mods/`. It needs only Python and git. |
| `mods/<id>/` | Each mod's folder, laid out as it goes in `_mods` |
| `zips/<id>-<version>.zip` | Each mod zipped, written by `deploy.py` |
| `.gitignore`, `.nojekyll` | Keep tester versions out of git, and serve the files as they are |

### Set it up

1. Make a new repository on GitHub and copy the template's files into it. A repository named `<you>.github.io` is served at `https://<you>.github.io/`. Any other name is served at `https://<you>.github.io/<name>/`.
2. In the repository's **Settings ▸ Pages**, serve from the main branch's root folder.
3. In MMUCS, open the game window, press **Mods**, then **⚙**, and set the repository to `https://<you>.github.io/<name>/mods.json`. **Test** reads it.

### Add a mod

Give the mod's `mod.json` what the list shows:

```json
{ "enabled": true, "name": "Wide screen", "version": "1.1.0", "category": "Images",
  "description": [
    "Haggis' caber reaches past the edge of the 640 screen.",
    "Each line is joined to the next with a space;\n",
    "a line ending in \\n ends there."
  ] }
```

`description` can also be a plain string. `category` is `Widescreen`, `Music`, `Images`, `Hi-res` or `Other`, or several joined by ", ".

Then strip it, bring it in and publish it:

```bash
mprobe mods --strip WideScreenMod --out shared   # a copy without the game's art or music
./deploy.py import shared/WideScreenMod          # into mods/WideScreenMod
./deploy.py --dry-run                            # what would be packed
./deploy.py                                      # pack, commit, push, and wait for Pages to serve it
```

`import` leaves out audio, and pictures unless you add `--allow-pictures`. It puts a `.gitkeep` in empty folders, since git doesn't keep empty folders. The zip leaves the `.gitkeep` out but keeps the folder, so the folder is made on install.

### Update a mod

Edit it in `mods/<id>/`, raise its `version`, and run `./deploy.py` again.

The Mods view offers an update only when a mod's version is newer than the one installed. So `deploy.py` refuses a mod whose files changed without a higher version. It packs only the mods that changed, writes the new zip and its `mods.json` entry with the zip's SHA-256 and size, and removes the old zip. The same files always make the same zip.

| Option | What it does |
|---|---|
| `--dry-run` | Says what would happen and changes nothing |
| `--allow-pictures` | Publishes (or imports) pictures: PNG, JPEG, WebP, BMP, SVG cels and image packs. Check they're your own work. |
| `--no-push` | Commits, but doesn't push |
| `--no-wait` | Doesn't wait for Pages to serve the new list |
| `--force` | Replaces a changed mod at its version, without raising it. The Mods view then offers no update for it, which suits a change such as a description: an update replaces the player's mod folder, and with it any pictures they put there. Mods that haven't changed are left alone. |
| `--prune` | Takes mods that no longer have a folder under `mods/` out of `mods.json` |
| `-m MESSAGE` | The commit message. By default it's `mods: <id> <version>, …`. |

Problems stop `deploy.py` before it writes anything: audio files, pictures without `--allow-pictures`, a broken `mod.json`, or a changed mod without a raised version.

The first Pages deploy of a new repository can take a few minutes to appear after GitHub says it's built.

## Tester versions

A repository can hold versions only testers can see, encrypted with a key you give them.

1. Put the tester version in `tester/<id>/`, laid out like `mods/<id>/`. It can share a public mod's id.
2. Put the key in `.tester-key` at the repository's root, or in the `MMUCS_TESTER_KEY` environment variable.
3. Run `./deploy.py`. It zips and encrypts each tester mod into `zips/tester/` under names that say nothing about the mod, lists them in an encrypted `tester.json.enc`, and points `mods.json` at that.

Testers type the key in the Mods view's **⚙ ▸ Tester key**. The tester versions then show in the list as *Tester*, in place of the public ones unless those are newer. Without the key, nothing of them shows, not even their names.

`tester/` and `.tester-key` must stay out of git. The template's `.gitignore` sees to that, and `deploy.py` won't publish tester mods unless `tester/` is ignored. To change the key, run `./deploy.py --new-tester-key` with the new key in place, and give testers the new one.

To make a tester version public, copy its folder to `mods/<id>/` with the same or a higher version, remove `tester/<id>`, and run `./deploy.py --prune`.

## mods.json

`deploy.py` writes this for you. For reference:

```json
{ "name": "My MMUCS mods",
  "mods": [
    { "id": "WideScreenMod", "name": "Wide screen", "category": "Images", "version": "1.1.0",
      "description": "…", "zip": "zips/WideScreenMod-1.1.0.zip", "sha256": "…", "size": 114845 } ] }
```

- `id` is the mod's folder name under `_mods`.
- `zip` is relative to `mods.json`, or a full address, such as a GitHub release's asset.
- A zip can hold the mod's folder (`WideScreenMod/mod.json`, …) or just its files.

MMUCS checks every download against its `sha256`. Installing replaces the mod's folder, and a mod that was off stays off.

`mprobe mods --pack DIR --to REPO` also zips mods into a repository's `zips/` and `mods.json`, without `mods/` or the version check.
