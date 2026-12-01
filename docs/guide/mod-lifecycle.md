# Mod lifecycle and sharing

## Manage mods (Mod menu)

| Studio | CLI |
|---|---|
| Mod > Rename, copy or delete mods... | `mod <project> --rename NAME --to NEW`, `--duplicate NAME --to NEW`, `--delete NAME` (to `jadestudio/trash/`) |
| Mod > Merge another mod into this one... | `mod <project> [--mod INTO] --merge FROM [--theirs]` (one undo step; a file both change keeps yours unless `--theirs`; conflicts listed) |
| Mod > Import a .jtmod as a new mod... | `mod <project> --import FILE.jtmod --name NAME` |
| Mod > Check the mod against the game (rebase)... | `mod <project> --rebase [--check]` (files that no longer apply move to `<mod>/rebase-left/`) |
| Mod > Check mods together... | `mod <project> --overlaps [--mods A,B]` (files two mods change, rooms both add to, exits into one room) |
| Mod > Install into my openjade folder... | `mod <project> --install DIR`, `--uninstall DIR` |
| Mod > Mod properties... (changelog, "Needs other mods") | `mod <project> --properties [--changelog TEXT] [--depends A,B]` |
| Mod > Mod properties... > Allow models over 65k (openjade only) | `mod <project> --properties --wide-models on\|off` |
| Changes panel: Revert a row | `revert <project> <file>`, `mod --additions`, `mod --revert-addition N` |
| Edit > Undo / Redo (also after a restart) | `mod <project> --history`, `--undo`, `--redo` |
| Mod > History... (every step, Go here undoes or redoes to it; Forget the history... asks first) | `mod <project> --history`, `--go-to N`, `--forget-history` |
| Mod > Compact the mod... (Check what goes, then Compact; one undo step) | `mod <project> --compact [--room ROOM] [--drop-unread-views]` |

The Changes panel's search shows the rows whose change, place or file holds every word typed. Tasks opened from the Tasks panel
start on the level open in the level view.

When the workspace opens on another base archive (another install, a patched game), run the rebase check.

A removed zone can leave unused files: `mod <project> --clean-leftovers` deletes them.

## Sharing

**Build > Build and share...**: the card, the checks, the conflict check (with your other mods and with `.jtmod` files
you add), then the `.jtmod`.

```cli
jtmod <project> [out.jtmod]
mod --conflicts [--with X.jtmod] [--mods A,B]
```

**Custom maps.** When the mod adds a level with checkpoints, its `.jtmod` also lists that level in openjade's main
menu (Custom maps): it adds `CustomMaps/<mod>.json` to the game folder, with the card's title, author, description and
version, the `checkpointId` the map starts at and that checkpoint's `worldKey` (the level it loads), and
`CustomMaps/<mod>.png`, the card's thumbnail (when the card has an image). A mod that adds several levels gets one
pair per level, `<mod>_<level>`. The map starts at the level's own start checkpoint; pick another under **Custom
maps** in **Build .jtmod...** or the last step of **Build and share...** (kept in the mod).

```cli
jtmod <project> --maps   # lists the maps and their checkpoints
# picks one (a .gao name, object key or checkpointId; default goes back to the level's
# start)
jtmod <project> --map-checkpoint [LEVEL=]CHECKPOINT
```

**Build > Check .jtmod against the cook...** applies the `.jtmod` onto the base archive and compares it with a cook
(`check-jtmod <project> <mod.jtmod> <reference.bf>`).

## Several mods

A workspace holds many mods; only the active one is edited. Each mod folder holds only what changed: it is small and
fits in git.

## Scripting a whole mod

A mod can be built from a script: a text file with one `jadestudio-cli` command per line. Run it with
`jadestudio-cli run build.steps --project P --mod M --timing`, or in the Studio with **Mod > Create new > Run a steps
file...** (Tasks panel, Full mode). Every line does exactly what it does typed alone (one undo step, its own Changes
row and history entry), but the workspace stays open between lines, so a long script runs in a fraction of the time
of the same commands started one by one.

```
# build.steps: a Blockout zone with checkpoints, kit items, a mood and the Sands of Time's Prince
zone ${PROJECT} --mod ${MOD} --template blockout --name Yard --file ${STEPS_DIR}/yard.glb
create ${PROJECT} --mod ${MOD} --what checkpoint --into Yard@2,2,0 --local
create ${PROJECT} --mod ${MOD} --what kill-zone --into Yard@-3,-3,-2 --local
kit ${PROJECT} --mod ${MOD} --place t2t-column --at Yard@3,-2,0 --local
kit ${PROJECT} --mod ${MOD} --from ww --source ${WW} --place ww-column --at Yard@4,4,0 --local
mood ${PROJECT} --mod ${MOD} --room Yard --preset ww-night-fortress
dress ${PROJECT} --mod ${MOD} --room Yard --palette ww-fortress --count 2 --seed 3 --ww-project ${WW}
player-look ${PROJECT} --mod ${MOD} --level Yard --add-look sot --source ${SOT}
light ${PROJECT} --mod ${MOD} --room Yard --match
```

`jadestudio-cli run build.steps --project J:\Mods\T2T --mod Yard --set WW=J:\Games\WW --set SOT=J:\Games\SoT --timing`

- `${PROJECT}` and `${MOD}` come from `--project` / `--mod` (the Studio passes its workspace and active mod),
  `${STEPS_DIR}` is the file's folder, other names from `--set NAME=VALUE` or the environment.
- The run stops at the first failed line (`--keep-going` goes on) and exits with that line's exit code. `--dry-run`
  only reads the file and prints the command lines.
- `--timing` prints each line's seconds and a table at the end.
- The run's edits are one undo step (Edit > Undo, or `mod <project> --undo`, takes them all back); their saves are
  written together, which makes a long file several times faster. "One undo step per line" in the Studio
  (`--undo-per-line`) steps back through the lines one at a time instead.
- `jadestudio-cli run -` reads the lines from the standard input.
