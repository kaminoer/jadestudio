# CLI reference

This page is generated from `jadestudio-cli`'s own help, so it always matches what the CLI prints.
Every Studio action has a command here (and the reverse). `--dry-run` plans and prints only.
`<command> --help` and `<command> <subcommand> --help` print the usage on stdout and exit 0.
Results go to stdout; errors go to stderr as `error: ...`.

Exit codes, the same for every command:

| Code | Meaning |
|---|---|
| 0 | done (a list with nothing in it too) |
| 1 | usage error or failure (the error is printed) |
| 2 | refused: the data does not allow it (the reason is printed) |
| 3 | a check ran and found problems (check, level --check, mod --conflicts, cook --verify, check-jtmod, traversal, play log) |

A long list of commands runs much faster as one steps file: `run` below (mod-lifecycle.md, Scripting a whole mod).

**The Remaster as one job.** `scripts\remaster-job.ps1` runs the Remaster on one mod, unattended: `texture-pack --import`
(full mipmaps), `subdivide`, `normal-maps` and `relight` per level, then `check`, `cook --changed-only --verify` and
`jtmod` into the project's builds folder. Each step's command, output and time go to a log file; the job stops at the
first step that fails and shows its output; the mod is made when missing and the active mod is put back at the end:
`powershell -ExecutionPolicy Bypass -File scripts\remaster-job.ps1 -Project DIR -Mod NAME -Level 615_Forge [-Level ...]
-Pack DIR -Cli jadestudio-cli.exe [-SkipTextures] [-SkipSubdivide] [-SkipNormalMaps] [-SkipRelight] [-SkipCheck] [-SkipCook]
[-SkipJtmod] [-AllowOver65k] [-Log FILE] [-NormalMapArgs '--format','dxt1'] [-RelightArgs ...]`. It does not start
while the Studio is running (`-AllowStudioOpen` when the Studio has another project open).

## Conventions

**The project and the mod.** The first word after the command is the project: the folder you unpacked the game into
(it holds `bfcook.json`). Edits go into a mod, never into the project's own files. `--mod MOD` names the mod; without it
the workspace's active mod is used (`use-mod`). Most edit commands make a mod they are given that does not exist yet,
but only on a run that writes: a listing or a `--dry-run` never makes one. Every edit is one undo step with a Changes row, and `mod <project> --undo` takes
the last one back, also after a restart.

**Rooms.** `--room ROOM` (and the `ROOM` in `ROOM@X,Y,Z`) takes a room's pack name (`045_GueriteINT_wow_ff0b1a2c.bin`), its
stem (`045_GueriteINT`), or its key in hex. A room a zone of the mod adds is named the same way. Levels (`--level`) take
the level's name (`020_Beach_V01`).

**Objects and resources.** Keys are hex, with or without `0x` (`76000FE8`). Several keys are comma separated with no
spaces: `--objects 76000FE8,76000FE9`. `[ROOM:]KEY` names the copy of a resource in one room when several rooms hold it.

**Points.** `X,Y,Z` is in world metres unless the command says otherwise; `--local` makes it relative to the zone's
origin (as the panels' "From the zone's origin"). `ROOM@X,Y,Z` is a point in that room. `--yaw` is in degrees about
the vertical.

**Numbers.** A value that is not a number is refused with the option and the value named
(`error: --yaw takes a number (got x)`); nothing is written.

**--dry-run.** Every command that writes takes `--dry-run`: it plans the edit, prints what it would do, and writes
nothing (the mod folder stays as it was; files a plan prepared are deleted again). Commands that only read never write.

**Output and errors.** Results, listings and notes go to stdout. Errors go to stderr as `error: <what went wrong>`.
A refusal (the data does not allow the edit) prints `refused: <why>` on stdout and exits 2.

**Help.** `<command> --help`, `<command> <subcommand> --help` and `<command> --option --help` print the usage on stdout
and exit 0.

## Overview (`jadestudio-cli` with no arguments)

```
jadestudio-cli <command> ...

Workspace (a bfcook project; the studio keeps its data in <project>/jadestudio/):
  info <project> [--sha256]            game, archive, views, mods, active mod
  mods <project>                       the mods of the workspace (* = active)
  new-mod <project> <name> [--author A] [--version V] [--description D] [--title T] [--image card.png]
                                       creates a mod and makes it active
  use-mod <project> <name|->           makes a mod active (- : none, work on the base)
  media-folders <project> [--sound-base FOLDER|default] [--install FOLDER|default] [--video FOLDER|default]
                                       the game folders the mod's sound edits are made against (media-folders --help)
  mod <project> --delete|--rename|--duplicate|--merge|--import|--rebase|--conflicts|--overlaps|--install|
      --properties|--history|--undo|--redo|--go-to|--forget-history|--additions|--revert-addition|--compact ...
                                       the mod's life: delete, rename, merge, import a .jtmod, rebase, conflicts,
                                       install into openjade, card, undo history (mod --help)
  behaviour <project> --list | [--mod MOD] --template ID --set FIELD=VALUE... [--dry-run]
                                       Add a behaviour: the game's own pieces wired (behaviour --help)
  check <project> [--mod MOD]          every changed file imported as the cook will (scripts compiled)
  video <project> [--mod MOD] --list | --replace TARGET --with FILE | --revert ID...
                                       the mod's video replacements (sound replace/add <project> for sounds)

Edits (the active mod's overlay; the base project is never written):
  set <project> <relative> <file> [--mod MOD] [--label L] [--scope S] [--dry-run]
                                       the overlay copy of <relative> becomes <file> (in MOD, else the active mod)
  revert <project> <relative> [--dry-run]   drops the overlay copy: the base file again
  changes <project>                    the mod's change log and overlay files
  in-place <project>                   base files edited in place (bfcook or by hand)
  adopt-in-place <project>             moves those edits into the active mod, restores the base

Builds (default output: <project>/jadestudio/builds/<mod>/):
  cook <project> [out.bf] [--paranoid] [--force] [--verify] [--against ref.bf] [--changed-only] [--threads N]
                                       --changed-only: only the mod's changed and new entries, in a small
                                       archive of their own (quick to --verify and to schedule)
  jtmod <project> [out.jtmod] [--mod M]   the active mod (or M) as a sealed JTMod v9 .jtmod
      [--map-checkpoint [LEVEL=]CHECKPOINT]   start of a new level in openjade's custom map menu (CustomMaps/<mod>.json
                                              + .png in the .jtmod): .gao name, object key or checkpointId; default
      [--maps]                                list the mod's custom maps and their checkpoints, build nothing
  check-jtmod <project> <mod.jtmod> <reference.bf> [--applied out.bf] [--keep]
                                       applies the .jtmod onto the base archive with the JTMod
                                       engine and compares the result with <reference.bf>
  unpack <archive.bf> <dir> [--flat] [--no-scripts] [--no-views] [--text] [--png-dxt] [--game sot|ww|t2t] [--overwrite]
                                       a game archive into a workspace, as the Unpack dialog: --text also the
                                       archive's string tables (archive text), --png-dxt DXT textures as PNG too

Other:
  run <steps-file|-> [--set VAR=VALUE]... [--project P] [--mod M] [--keep-going] [--dry-run] [--timing]
                                       many command lines in one process, the workspace kept open (run --help)
  help guide [PAGE] | help tutorial [NAME]
                                       the user guide and its tutorials (docs/guide; Help > User guide)
  profile [sot|ww|t2t]                 the per-game facts the studio uses
  index <project> [--cache DIR] [--mod MOD] [--search Q] [--key HEX]
                                       the asset index (with the mod's layer, as the Studio has it): counts, a
                                       name search, one key's uses/used-by
  sound ...                            sound commands (jadestudio-cli sound --help)
  play ...                             play-testing in openjade (jadestudio-cli play --help)
  zone <project> --mod MOD --template empty|copy|blockout --name NAME [--from LEVEL] [--dry-run] | --list
       | --remove NAME | --connect ZONE --from-level LEVEL | --move NAME --by DX,DY,DZ|--to X,Y,Z
       | --rename ZONE --name NEW | --add-room NAME --level LEVEL [--at X,Y,Z] | --rooms LEVEL
                                       a new level of the mod: make, list, remove, connect, move, rename it (zone --help)
  zone <project> [--mod MOD] --visibility LEVEL | --room ROOM --object KEY --make-room | --make-portal A,B
       | --set-portal A,B | --make-occluder | --remove-visibility | --members KEY,... [--box ...] [--dry-run]
                                       rooms, portals and occluders of the visibility system (zone --visibility --help)
  mod <project> [--mod MOD] --clean-leftovers [--dry-run]
                                       the leftovers of removed levels taken out of the mod (mod --help)
  export-room <project> --room ROOM|--level NAME --out FILE.glb   a room as a .glb to build beside in Blender
  import-geometry ...                  level geometry from a glTF file (jadestudio-cli import-geometry --help)
  light <project> [--mod MOD] --room ROOM [--ambient R,G,B] [--shadows] [--occlusion] [--prefabs] [--game] [--dry-run]
                                       Light the room: bakes static geometry's vertex lighting (also: light-room; light --help)
  vertex-colors <project> [--mod MOD] --room ROOM --object KEY [--info] | --export F.glb | --import F.glb
       | --bake [--shadows] [--occlusion] | --fill R,G,B [--dry-run]
                                       Vertex lighting of one object (also: vertex-lighting; vertex-colors --help)
  relight <project> [--mod MOD] --room ROOM | --bin TEXT [--match light|mood] [--strength S] [--bounces N] [--dry-run]
                                       Relight a game room: a new bake that keeps its atmosphere (relight --help)
  normal-maps <project> [--mod MOD] --level L | --bin B | --room R | --all [--strength S] [--replace-existing] [--dry-run]
                                       Make normal maps from textures, wired into the world materials (normal-maps --help)
  subdivide <project> [--mod MOD] --model KEY | --bin NAME | --level NAME | --all [--max-level N] [--preview-only]
       [--export DIR] [--dry-run]
                                       Subdivide models: rounder where they curve, hard edges kept (subdivide --help)
  mood <project> [--mod MOD] --room ROOM --preset NAME | --from-room [GAME:]ROOM | --set NAME=VALUE ... [--box ...]
                                       Room mood: ambient, fog, key light, post effect, bake (mood --help)
  dress <project> [--mod MOD] --room ROOM --palette NAME | --props SOURCE,... --rule RULE [--count N] [--seed N]
                                       Dress the room: props by rule, the route kept clear (dress --help)
  sky <project> [--mod MOD] --room ROOM --use [GAME:]SKY [--reach M] | --remove | --list | --level L
                                       a room's sky: a retail dome of any of the three games (sky --help)
  light <project> [--mod MOD] --room ROOM --set KEY [--range A,B] [--colour R,G,B] [--kind K] [--enable|--disable]
       [--main-bank on|off] [--dry-run]   with --set: one light object's light, as the Inspector edits it (light --help)
  repair-views <project> [--mod MOD] [--dry-run]
                                       keeps both when a view and its object's raw data were edited (repair-views --help)
  prefab <project> --list [--mine] [--category C] [--search Q] | [--mod MOD] --place ID --at ROOM@X,Y,Z [--yaw D] [--dry-run]
       | --save NAME --room ROOM --objects KEY,... | --remove ID
                                       the prefab library: list it, place a prefab as the panel does, save objects
                                       as a prefab of your own, remove one (prefab --help)
  animation ...                        banks, clips, events, new clips, retargeting (jadestudio-cli animation --help)
  character ...                        a new enemy variant of a character (jadestudio-cli character --help)
  enemy <project> [--mod MOD] --enemy KEY --at ROOM@X,Y,Z [--at ...]... [--trigger X,Y,Z | --on-load] [--dry-run]
                                       enemies of the game through a spawner, no copy of them (enemy --help)
  waves <project> [--mod MOD] --room ROOM --centre X,Y,Z [--local] --wave FAMILY:N[,...] ... [--pause S] [--rounds N|forever]
        [--escalate N] [--on-load | --trigger X,Y,Z] [--name NAME] [--edit] | --list | --show NAME | --remove NAME
                                       endless enemy waves round an arena, one spawner wave after another (waves --help)
  results <project> [--mod MOD] --arena NAME [--stats LIST] [--cutscene NAME] [--replace] | --list | --remove NAME
                                       a waves arena's results screen after a death or a cutscene (results --help)
  boss-bar <project> [--mod MOD] --room ROOM --object KEY [--max-hp N] [--hp-variable NAME] | --remove | --show
                                       the game's boss health bar over a character (boss-bar --help)
  crowd <project> [--mod MOD] --room ROOM --ring X,Y,Z --inner R --outer R [--local] --count N [--keep-clear BOX]...
        [--keep-path X,Y;X,Y] [--groups KIND,...] [--seed N] [--name NAME] [--edit] | --list | --show NAME | --remove NAME | --groups
                                       a battle crowd: crew and pirates fighting round an area (crowd --help)
  boss-fight <project> [--mod MOD] --name NAME --room ROOM (--family ID --at X,Y,Z | --spawner KEY) ... | --list | --remove NAME
                                       a boss of your own: what happens as it starts, at so much health, when beaten
  rule <project> [--mod MOD] --name NAME --room ROOM --at X,Y,Z --when WHEN --do ACTION... | --list | --remove NAME
                                       when something happens in a level, something is done (rule --help)
  level-script <project> [--mod MOD] --room ROOM --at X,Y,Z --name NAME --file SCRIPT.txt | --list | --remove NAME
                                       a script running every frame from the level's load (level-script --help)
  culling <project> [--mod MOD] --room ROOM [--objects PATTERN]... [--near M] [--far M] [--margin F]
                                       activity culling: busy decorations asleep far away or off screen (culling --help)
  perf <project> [--mod MOD] --level NAME [--fix [--dry-run]] | --all-levels
                                       a level's performance: objects per world, particles, lights, collision, textures,
                                       enemies at run time, warnings against the game's busiest levels (perf --help)
  navigation <project> [--mod MOD] --room ROOM [--list] [--generate [--seed X,Y,Z]... [--new-grid|--replace KEY]]
       [--drop-ring] [--remove KEY] [--link] [--network [--at X,Y,Z] [--shape S]] [--dry-run]
                                       a room's enemy navigation grids and patrol networks (navigation --help)
  level <project> [--mod MOD] --level NAME --worlds|--check|--variants|--loadout ... [--dry-run]
       | --order ... | --special-load ...
                                       the worlds a level loads, its move kits, the level checks, the Prince's
                                       start, the level order, the Special Load order (level --help, level --order --help)
  traversal <project> [--mod MOD] --room ROOM [--jump X,Y,Z@DX,DY] [--object KEY [--surface KIND]]
                                       the Prince's jump / wall-run / column queries on a room (traversal --help)
  cameras <project> [--mod MOD] --level NAME | --room ROOM [--copy KEY --into ROOM[@X,Y,Z]]
                                       a level's retail alternate cameras (CAMALT), listed and copied (cameras --help)
  copy <project> [--mod MOD] --from ROOM --objects KEY[,KEY...] --into ROOM[@X,Y,Z] [--unique]
       [--links bring|clear|keep] [--also KEY,...] [--lighting room|source] [--no-worlds] [--dry-run]
                                       objects copied into a room with their linked objects (copy --help)
  import-from <project> --source <other-game-project> --object KEY --into ROOM@X,Y,Z [--yaw D] [--scale S] [--dry-run]
                                       a static prop (or --texture KEY: a surface) of another PoP game (import-from --help)
  blender <project> --status | --start --key MESH [--launch] | --push | --pull [--send N] | --stop   Edit in Blender's session
  swap <project> texture|model|animation --key KEY (--file F | --export F) [--room R] [--match-size]
                                       Replace a texture / model / animation (also: replace; swap --help)
  swap <project> whole --key K [--room R] (--list | --export F.glb | --file F.glb [--part PART=OBJECT|keep|hide]...)
                                       a whole character or object in one file (swap whole --help)
  texture-pack <project> (--export DIR | --import DIR) [--room R]   texture packs (any size)
  rebind <project> --room R --object KEY --behaviour MODEL          Run another behaviour on an object (also: run-behaviour)
  variables <project> --room R --objects K,... (--list | --set NAME=VALUE...)   stats / bulk variables
  variables <project> --behaviour MODEL --add NAME --type T | --every-copy NAME --times X   add a variable, every copy
  nav-paint <project> --room R --box X0,Y0,X1,Y1 --code walkable|blocked   paint the navigation grid
  import-behaviour <project> --from GAME (--list ROOM | --source ROOM:OBJ --to ROOM:OBJ,...)   a behaviour of another game
  import-character <project> --source <other-game-project> --character KEY --into ROOM[@X,Y,Z] [--base F] [--dry-run]
                                       a whole character of another PoP game on this game's closest enemy (--help)
  player-look <project> --level L --list | --add-look GAME | --zone ROOM@X,Y,Z --look NAME [--back NAME] | --start NAME
                                       the Prince's look per area: another game's Prince in a zone (player-look --help)
  particles <project> [ROOM:]KEY [--show] [--set FIELD=VALUE]... [--preview S] [--write-view FILE] [--dry-run]
                                       a particle generator as the particle editor shows and writes it (particles --help)
  effects <project> --post-effect [ROOM:]KEY [--set K=V]... | --other GAME [--search T] |
       --import GAME:KEY [--streaks] --room ROOM --at X,Y,Z   post effects; effects of another game (effects --help)
  object <project> [--mod MOD] --move KEY[,KEY...] --to ROOM@X,Y,Z [--yaw D] [--dry-run]
                                       objects moved as one, as the level view's gizmo writes it (object --help)
  object <project> [--mod MOD] --room ROOM --drop KEY[,KEY...] [--dry-run]   Drop to floor (object --help)
  object <project> [--mod MOD] --hide KEY[,KEY...] | --show KEY[,KEY...] [--room ROOM]   Hide / Show this part
  view <project> <view file> --get [POINTER] | --set POINTER=JSON... [--remove POINTER] [--dry-run]
                                       a view's fields, as the editors' forms set them (view --help)
  script <project> [--mod MOD] --list | --show KEY | --references NAME | --behaviour MODEL --new-function NAME |
         --new-file | --clone --objects ROOM:KEY
                                       the AI scripts as the game runs them with the mod, and their uses (script --help)
  material <project> --key KEY --list | --kinds | --add-layer KIND [--texture T] | --remove-layer N | --move-layer N --to I |
         --set-layer N FIELD=VALUE...      a material's texture layers (material --help)
  multimaterial <project> --key KEY --list | --add-slot MATERIAL|new | --remove-slot N [--replace-with I] | --move-slot N --to I |
         --set-slot N MATERIAL            a multi-material's slots, its meshes kept as they look (multimaterial --help)
  raw <project> --pack PACK --list | --block KEY --extract FILE | --override FILE | --revert
                                       a block's bytes exported, overridden in the mod or put back (raw --help)
  object <project> --room ROOM --object KEY --structure | --add PART --from DONOR | --remove PART |
         --add-controller ... | --remove-controller I   parts and controllers of an object (object --structure --help)
  object <project> [--mod MOD] --room ROOM --object KEY --reparent PARENT|none [--dry-run]
                                       re-parent an object, keeping its place in the world (object --structure --help)
  object <project> --room ROOM --object KEY --collision [--shape I --move X,Y,Z --scale X,Y,Z --turn D |
         --paint --at X,Y,Z --radius R --material TAG]   an object's collision shapes and faces (object --collision --help)
  create <project> --list | --describe ID | [--mod MOD] --what ID [--into ROOM@X,Y,Z [--local]] [--yaw D]
       [--name N] [--set KEY=VALUE]... [--dry-run]   a new, clean object or resource (create --help)
  kit <project> --list | [--mod MOD] --place NAME --at ROOM@X,Y,Z [--yaw D] [--start zone|load] [--dry-run]
       [--range A,B] [--colour R,G,B]  a parkour object, trap or light (torch, brazier...) of the Level kit (kit --help)
  kit <project> [--mod MOD] --item ID --at ROOM@X,Y,Z [--with X,Y,Z] [--yaw D] [--hold S] [--dry-run]
                                       an interactive Level kit object that works (kit --help-interactive)
  kit <project> --from GAME [--source PROJECT] --list [--check] | [--mod MOD] --from GAME --place ID --at ROOM@X,Y,Z
       [--behaviour auto|own|this-game] [kit options]  a Level kit item of another game, working here (kit --from sot --help)
  ui <project> --fonts | --font KEY [...] | --textures | --texture KEY --with PNG | --captions | --special-load | --not-data
       [--dry-run]
                                       fonts, menu / HUD textures, save captions, Special Load names renamed / hidden (ui --help)
  menus <project> [--mod MOD] --list | --font ROLE FILE | --loading PNG [--world KEY] | --special-load L --world KEY
        | --menu-entry PAGE ACTION TARGET --label T   the mod's data for openjade's own menus: a new Special Load entry (menus --help)
  live [--port N | --staging DIR] <command> ...   the running game: pick, teleport, camera, variables, breakpoints,
                                       unlocks, hot reload (live --help)
  level-wide <project> --level L --mood PRESET | --roster FROM:TO | --difficulty --health X --damage Y
                                       a level's mood, enemy roster swap, enemy difficulty (level-wide --help)
  simple <project> sound|video|text ...  the Simple-mode tasks: Replace a sound / a video, Change a text (simple --help)
  text <project> --list | --menu KEY|--tutorial KEY|--subtitle KEY|--line N --set TEXT | --cue N --start S --end S
       | --add-language NAME | --archive --list|--set TABLE:ID=TEXT|--add-views [--dry-run]
                                       the Text panel: menu text, tutorial hints, subtitle cues, languages, the
                                       archive's string tables (text --help)
  cutscene <project> [--mod MOD] --room ROOM --shot X,Y,Z@LX,LY,LZ[:S]... --line TEXT|ID [--trigger X,Y,Z] [--dry-run]
                                       an in-engine cutscene with a Prince line (cutscene --help)

Every command: <command> --help (and <command> <subcommand> --help) prints its usage.
--mod MOD on any command works in that mod for that call only (made when a writing command needs it);
the workspace's active mod changes only with use-mod or new-mod.
Output: results on stdout; errors on stderr as "error: ...".
Exit codes (every command):
  0  done (a list with nothing in it too)
  1  usage error or failure (the error is printed)
  2  refused: the data does not allow it (the reason is printed)
  3  a check ran and found problems (check, level --check, mod --conflicts, cook --verify, check-jtmod,
     traversal, play log ...)
```

## info

```
usage: jadestudio-cli info ...
  info <project> [--sha256]            game, archive, views, mods, active mod
```

## mods

```
usage: jadestudio-cli mods ...
  mods <project>                       the mods of the workspace (* = active)
```

## new-mod

```
usage: jadestudio-cli new-mod ...
  new-mod <project> <name> [--author A] [--version V] [--description D] [--title T] [--image card.png]
                                       creates a mod and makes it active
```

## use-mod

```
usage: jadestudio-cli use-mod ...
  use-mod <project> <name|->           makes a mod active (- : none, work on the base)
```

## media-folders

```
usage: jadestudio-cli media-folders <project> [--sound-base FOLDER|default] [--install FOLDER|default] [--video FOLDER|default]
  shows (and sets) the folders the mod's sound edits are made against: --sound-base a folder holding the
  game's ORIGINAL Sound/ (an untouched copy; default: the install folder), --install the game folder Play and
  installs use (default: the base archive's folder), --video the game's Video folder video edits are made against
  (the Videos panel's Change...). Set --sound-base when a mod installed into the game
  folder rewrote its Sound/sound.big and .fat.
```

## mod

```
usage: jadestudio-cli mod <project> <action> ...

The mods of a workspace (the Mod menu does the same):
  --delete NAME                     moves the mod's folder to <project>/jadestudio/trash/
  --rename NAME --to NEW            renames a mod (folder, card, builds, undo history, dependencies)
  --duplicate NAME --to NEW         a copy under a new name
  [--mod INTO] --merge FROM [--theirs] [--dry-run]
                                    mod FROM's changes added to INTO (the active mod) as one undo step; a file
                                    both change keeps INTO's version (--theirs: FROM's); the conflicts are listed
  --import FILE.jtmod --name NAME   a new mod made from a .jtmod, for further editing (becomes active)
  [--mod MOD] --rebase [--check]    checks the mod against this workspace's game archive; without --check the
                                    files that no longer apply move to <mod>/rebase-left/ and the mod is
                                    marked as made on this archive (one undo step)
  [--mod MOD] --conflicts [--with OTHER.jtmod]... [--mods A,B,...]
                                    the conflict check of Build and share: the mod built to a .jtmod and
                                    compared with other .jtmods and/or other mods of the workspace
  --overlaps [--mods A,B,...]       without building: files two mods both change, rooms both add objects
                                    to, and exits two mods add into the same room (exit code 3 when any)
  [--mod MOD] --install DIR         Install into my openjade folder: cooks the mod and puts it in DIR as the
                                    game's archive, the original kept as <archive>.jadestudio-original
  --uninstall DIR                   puts the original archive back
  [--mod MOD] --properties [--title T] [--author A] [--version V] [--description D] [--image F]
       [--changelog TEXT] [--depends A,B | --depends -] [--wide-models on|off]
                                    the mod card (prints it; changes what is given). --wide-models: the option
                                    "Allow models over 65k (openjade only)" (off: a model over 65,535
                                    vertices is refused; on: written as only openjade reads it)
  [--mod MOD] --history             the mod's undo history (it survives a restart; CLI edits are in it)
  [--mod MOD] --undo | --redo       one step of that history back or forward
  [--mod MOD] --go-to N [--dry-run]  the mod back (or forward) to step N of --history, step by step
  [--mod MOD] --forget-history       deletes the undo history (history/), which cannot be undone
  [--mod MOD] --additions           the mod's structure changes (new bins, inserted blocks, added views)
  [--mod MOD] --revert-addition N   takes addition N of that list out (one undo step)
  [--mod MOD] --clean-leftovers [--dry-run]
                                    removes the leftovers of removed levels (the cook ignores them)
  [--mod MOD] --compact [--room ROOM] [--drop-unread-views] [--dry-run] [--forget-history]
                                    the mod's rooms without what the game never reads: blocks the load passes
                                    over, old versions, payload files nothing names (one undo step; what a view,
                                    a record or a live object needs stays; --drop-unread-views: the views of
                                    things the room never reads go with their blocks). --forget-history then deletes the
                                    undo history (history/), which cannot be undone
Every action that writes takes --dry-run: what it would do is printed, nothing changes.
Exit codes: 0 done, 1 usage or failure, 3 a check found something (conflicts, overlaps, files that no
longer apply, dependency problems).
```

## behaviour

```
usage: jadestudio-cli behaviour <project> --list
       jadestudio-cli behaviour <project> [--mod MOD] --template ID --set FIELD=VALUE... [--dry-run]
Add a behaviour, as the task does: the game's own pieces wired (a lever opens a door, a zone starts enemies...).
VALUE: an object or area as ROOM:KEY (the room's pack name or #slot, the object's key in hex); a zone as its level
name or WOL key; a number or duration as a number. --list names every template and its fields.
```

## check

```
usage: jadestudio-cli check <project> [--mod MOD]
Every changed file of the mod imported onto the game through its converter, as the cook will: a script
that does not compile is listed with the compiler's message. Also the structure changes and the mods it
needs. When those pass, the cook's own imports run (nothing written): the views of the mod's own blocks,
views imported onto each other and what a swapped model changes on its objects, so check fails exactly
when the cook would. Also every call of the mod's scripts to a function of a table the calling behaviour's
list does not carry (the game never binds it): `level --check --fix` (or the script's Save) adds the table.
Exit codes: 0 all apply, 3 problems listed, 1 failure.
```

## video

```
usage: jadestudio-cli video <project> [--mod MOD] --list
       jadestudio-cli video <project> [--mod MOD] --replace TARGET --with FILE [--dry-run]
       jadestudio-cli video <project> [--mod MOD] --revert ID... [--dry-run]
The mod's video replacements, as the Videos panel makes them. TARGET is relative to the game's Video folder
("Cine/CINE0001.bik"); FILE may be another format openjade plays there (an .mp4; a .png/.jpg for gallery items).
A TARGET the game does not have, named as a video trigger plays a code (WW CINE/CINE1500.bik, T2T CINE/P3C_150.bik,
SoT Cine_150.int), is a new video: the file is added (a new game file) for a trigger with that code.
--list also lists the mod's sound operations (their ids revert with --revert or sound revert).
```

## set

```
usage: jadestudio-cli set ...
  set <project> <relative> <file> [--mod MOD] [--label L] [--scope S] [--dry-run]
                                       the overlay copy of <relative> becomes <file> (in MOD, else the active mod)
```

## revert

```
usage: jadestudio-cli revert ...
  revert <project> <relative> [--dry-run]   drops the overlay copy: the base file again
```

## changes

```
usage: jadestudio-cli changes ...
  changes <project>                    the mod's change log and overlay files
```

## in-place

```
usage: jadestudio-cli in-place ...
  in-place <project>                   base files edited in place (bfcook or by hand)
```

## adopt-in-place

```
usage: jadestudio-cli adopt-in-place ...
  adopt-in-place <project>             moves those edits into the active mod, restores the base
```

## cook

```
usage: jadestudio-cli cook ...
  cook <project> [out.bf] [--paranoid] [--force] [--verify] [--against ref.bf] [--changed-only] [--threads N]
                                       --changed-only: only the mod's changed and new entries, in a small
                                       archive of their own (quick to --verify and to schedule)
```

## jtmod

```
usage: jadestudio-cli jtmod ...
  jtmod <project> [out.jtmod] [--mod M]   the active mod (or M) as a sealed JTMod v9 .jtmod
      [--map-checkpoint [LEVEL=]CHECKPOINT]   start of a new level in openjade's custom map menu (CustomMaps/<mod>.json
                                              + .png in the .jtmod): .gao name, object key or checkpointId; default
      [--maps]                                list the mod's custom maps and their checkpoints, build nothing
```

## check-jtmod

```
usage: jadestudio-cli check-jtmod ...
  check-jtmod <project> <mod.jtmod> <reference.bf> [--applied out.bf] [--keep]
                                       applies the .jtmod onto the base archive with the JTMod
                                       engine and compares the result with <reference.bf>
```

## unpack

```
usage: jadestudio-cli unpack ...
  unpack <archive.bf> <dir> [--flat] [--no-scripts] [--no-views] [--text] [--png-dxt] [--game sot|ww|t2t] [--overwrite]
                                       a game archive into a workspace, as the Unpack dialog: --text also the
                                       archive's string tables (archive text), --png-dxt DXT textures as PNG too
```

## run

```
usage: jadestudio-cli run <steps-file|-> [--set VAR=VALUE]... [--project P] [--mod M] [--keep-going] [--dry-run]
                          [--timing] [--stop-file FILE] [--undo-per-line]

Runs a steps file: one jadestudio-cli command line per line, in order, in one process. Each line does exactly
what it does typed alone (its own Changes rows), but the workspace stays open between lines: the project,
the mod's effective project, the other games' projects and the indexes are read once, not once per line.
The edits of the run (variables, script, object, copy, animation and view lines) are one undo step, and the
mod's change list is written every 50 lines and at the end; every other line runs as it does alone, the
edits before it saved first.
  --undo-per-line  every line its own undo step, saved as it is done (slower)
  -          read the steps from the standard input
  --set      a variable for ${VAR} in the lines (repeatable); else the environment's
  --project  sets ${PROJECT};  --mod  sets ${MOD}  (also ${STEPS_DIR}: the steps file's folder)
  --keep-going  a failed line does not stop the run (the exit code is still the first failure's)
  --stop-file  the run stops before the next line once FILE exists (the Studio's Stop button)
  --dry-run  reads every line, puts the variables in and prints the command lines; runs nothing
  --timing   seconds per line, whether the workspace was kept open, and a table at the end

A line: the words of a command as you would type them (the jadestudio-cli in front is optional).
  # starts a comment (at the start of a word); blank lines are skipped
  'single quotes' keep everything; "double quotes" put ${VAR} in; \" is a quote, \$ a dollar sign;
  any other backslash stays as it is (Windows paths: J:\Mods\yard.glb)
Exit codes: 0 every line succeeded; else the first failed line's exit code.
```

## help

```
usage: jadestudio-cli help guide [PAGE]      the user guide: its index, or a page (id, file name or title)
       jadestudio-cli help tutorial [NAME]   the tutorials: their list, or one (a..g, its file name or title)
Options: --markdown prints the page as written; --width N wraps at N columns.
The pages are docs/guide/*.md next to Jade Studio; the Studio shows them
in Help > User guide.
```

## profile

```
usage: jadestudio-cli profile ...
  profile [sot|ww|t2t]                 the per-game facts the studio uses
```

## index

```
usage: jadestudio-cli index ...
  index <project> [--cache DIR] [--mod MOD] [--search Q] [--key HEX]
                                       the asset index (with the mod's layer, as the Studio has it): counts, a
                                       name search, one key's uses/used-by
```

## sound

```
usage: jadestudio-cli sound <command> ...
  list    <game folder>                          banks, event and sample counts
  events  <game folder> <bank>                   events and the samples they play
  sets    <game folder> [bank]                   bank sets (zones by WOL key)
  export  <game folder> <bank> <event|all|r:id> <out dir>      WAV files
  replace <game folder> <bank> <event|r:id> <in.wav|ogg|flac|mp3> <out.patch> [--bank edited.sb0]
          [--stream NAME] [--no-vorbis] [--volume GAIN] [--trim START,END]
          (streamed samples: whole bank + new stream file)
  add     <game folder> <bank> <in.wav|ogg> <out.patch> [--event 0xID] [--like 0xEVENT]
          [--ima] [--rate HZ] [--loop] [--bank edited.sb0]
  replace <project> [--mod MOD] <bank> <event|r:id> <in.wav|ogg|flac|mp3> [--no-vorbis] [--volume GAIN]
          [--trim START,END]   the sample replaced in the mod (as the Sounds panel; one undo step, a Changes row)
  replace-bank <project> [--mod MOD] <bank> <file.sb0>   the whole bank replaced (as Replace whole bank...)
  add-stream   <project> [--mod MOD] <file.ss0|ls0>      a new stream file (as Add stream file...)
  replace-track <project> [--mod MOD] --bank BANK --event 0xID --track N --with FILE [--volume GAIN] [--trim S,E]
          one track of a multitrack replaced (as Replace this track...; N from 0, as export's _t0, _t1)
  event   <project> [--mod MOD] --bank BANK --event 0xID [--set volume=DB|pitch=R|min=M|max=M|priority=N|loop=on]...
          | --reset | --rename 0xNEW | --delete      a sound event's values; the mod's own events renamed or deleted
  add     <project> [--mod MOD] <bank> <in.wav|ogg|flac|mp3> [--event 0xID] [--like 0xEVENT] [--ima] [--rate HZ] [--loop]
          [--trim START,END]   a new event with a new sample in the mod (--trim: only those seconds of the file)
  revert  <project> [--mod MOD] ID...                the mod's sound/video operations taken out (ids: video --list)
  new-bank <project> [--mod MOD] <name|auto> [--like BANK]   a bank new to the game (BANK_ADD, Sound catalog)
  banks   <project> [--mod MOD]                      the mod's new banks and their sounds
  import  <project> [--mod MOD] --from sot|ww|t2t [--from-folder DIR] <source bank> <event> <target bank>
          [--event 0xID] [--ima|--pcm] [--each]   a sound of another game into a bank of this game (its
          random pick / sequence kept; --each: every sample a sound of its own)
  music   <project> [--mod MOD] --level NAME [--use N,N|music|all] [--pick 0xEVENT | --replace FILE [--bank NAME]
          [--like BANK] [--loop] [--vorbis]]   a level's music and ambience: list, point at another event, replace
  music   <project> [--mod MOD] --level NAME --whole-level [--pick NAME|0xEVENT | --replace FILE [--loop] [--vorbis]
          | --playlist battle|"A;B;C" [--order shuffle|random|in-order] | --remove] [--volume 0..1]
          [--box X,Y,Z --room ROOM [--size W,D,H] [--local] [--no-checkpoints]]   one music, or a playlist, for the whole level (WW)
  music   --list-curated [<project|game folder>]  Warrior Within's music by name (battle, boss, chase)
  ambience <project> [--mod MOD] --room ROOM --centre X,Y,Z [--local] [--preset battle|clashes|cries] [--radius M]
          [--count N] [--volume 0..1] ...      a distant battle: looping sound emitters in a ring (sound ambience)
  fire    <project> --room ROOM (--at X,Y,Z | --near-names TEXT) [--kind crackle|bonfire]   fires heard (sound fire)
  enemy-banks <project> --level NAME [--family ID,...]   the enemies' sound banks into the level's set
  dialog-bank <project> --level NAME [--from 045|020|010]   the fight one-liners (a dialog bank, LOCSTRM)
  (replace keeps a WW .ogg as a Vorbis sample unless --no-vorbis; add keeps it only with --vorbis; add takes a
  bank the mod adds. Input files: WAV, OGG, FLAC or MP3)
  check   <game folder> [--no-decode]            round trips and decode-all report
  zone    <project> --mod MOD --level NAME [--like LEVEL] [--add BANK]... [--remove BANK]... [--none] [--dry-run]
          a level's bank set (the set named after its WOL key) as mod MOD has it; --like copies
          LEVEL's set, --add / --remove change it, --none takes the mod's set out (one zone_audio
          operation of the mod's sound.json); without a change it prints the set
  reverb  <project|game folder> [--mod MOD] --environments [--uses] [--set INDEX FIELD=VALUE]...
          [--add-copy INDEX [--id N]] | --occlusion [--set INDEX FIELD=VALUE]... [--obstruction-ratio X]
          reverb environments, occlusion materials, obstruction ratio (sound reverb --help;
          also as sound <folder> --environments / --occlusion / --obstruction-ratio X)
Every command of a project that writes takes --dry-run: the plan printed, nothing written.
Banks:"prince", "prince.sb0", "sound/english/kl_vo1.sb0". Ids are hex.
replace/add exit 2 when no BANK_PATCH can carry the edit (a streamed sample, or a
bank jtmod cannot patch): the edited bank (and stream file) are written beside
out.patch for a whole-bank replacement (BANK_REPLACE, STREAM_ADD).
Exit codes: 0 done, 1 usage or failure, 2 refused, 3 check found problems. sound <command> --help: its usage.
```

### jadestudio-cli sound music --help

```
usage: jadestudio-cli sound music <project> [--mod MOD] --level NAME [--dry-run]
         [--use N,N|music|all] --pick 0xEVENT         point the objects at another event (its bank joins the set)
         [--use N,N|music|all] --replace FILE [--bank NAME] [--like BANK] [--loop] [--no-vorbis]
         [--volume GAIN] [--trim START,END]          FILE as a new sound of the mod's bank NAME (made when new),
                                                     in the level's bank set, played by the level's music
                                                     zones / sound triggers you pick (--whole-level: every
                                                     checkpoint instead)
  Without --pick / --replace it lists the level's music and ambience objects (numbered).
  --use default: music (every music object).
```

### jadestudio-cli sound music --whole-level --help

```
usage: jadestudio-cli sound music --list-curated [<project|game folder>]
       jadestudio-cli sound music <project> [--mod MOD] --level NAME --whole-level [--dry-run]
         [--pick NAME|0xEVENT | --playlist battle|"A;B;C" [--order shuffle|random|in-order]
          | --replace FILE [--bank NAME] [--like BANK] [--loop] [--no-vorbis] | --remove] [--volume 0..1]
         [--box X,Y,Z --room ROOM [--size W,D,H] [--local] [--no-checkpoints]]
  One music for the whole level (WW): every checkpoint of its rooms plays it on the music class (5) when the
  level starts there and after each death; a theme that loops plays for as long as the Prince is there.
  --pick: a curated name (--list-curated) or a hex event; its bank joins the level's set.
  --playlist: several themes, each played through once, then another, for the whole level: "battle" (the nine
  fight themes, seven pieces of music; also boss, chase) or curated names / hex ids split by ';'. --order shuffle (default: each theme
  once a round, never the same twice in a row), random (any theme, never the same twice in a row) or in-order.
  The level starts on a random theme; musamb ships whole with the playlist (--volume: each theme's level).
  --volume 0..1: the music's own level (default 0.5, -6 dB, so the battle is heard under it; 1: as the game
  has it): a copy of the theme with that gain in its bank (the bank ships whole), or a file's samples scaled.
  --replace: FILE (WAV, OGG, FLAC, MP3) as a new sound of the mod's bank (made when new); on WW an .ogg stays
  Vorbis, as it is (no --volume), unless --no-vorbis; --loop loops it. --remove takes the level music out.
  (sound music --level NAME without --whole-level replaces what chosen music zones / triggers play instead.)
  --box: also a music zone (Create > Music zone) of --size metres (default 40,40,12) at X,Y,Z of ROOM that
  starts it on entry; --no-checkpoints: the box only. Without --pick/--playlist/--replace/--remove: what it has now.
```

### jadestudio-cli sound ambience --help

```
usage: jadestudio-cli sound ambience <project> [--mod MOD] (--room ROOM --centre X,Y,Z [--local] | --at-crowd NAME)
         [--preset deck-battle|battle-rhythm|battle|clashes|cries] [--count N] [--level 0..1] [--intensity 0..1] [--density 0..1]
         [--clashes 0..1] [--everywhere 0..1] [--voices 0..1]
         [--radius M] [--height M] [--reach M] [--volume 0..1] [--beds N] [--seconds S] [--bank NAME] [--seed N]
         [--name NAME] [--edit] [--dry-run] [--wav DIR]
       jadestudio-cli sound ambience <project> [--mod MOD] --list | --remove NAME | --remove --room ROOM
       jadestudio-cli sound ambience <project|game folder> --render DIR [--beds N] [--seconds S] [--level ..]
         [--intensity ..] [--density ..] [--seed N]   battle-rhythm beds as WAVs with their timelines, nothing else
  A battle heard in the distance (each game's own fight sounds). battle-rhythm: beds that swell and fall over 20..60 s, clashes in clusters
  then quiet, shouts, roars and war cries at the swells, a death cry now and then, a low rumble, every sound far
  and darker, drawn from shuffle bags of the game's samples (none twice in a row); --level (default 0.5) sets
  their loudness, --intensity (0.6) the swells, --density (0.5) the sounds a minute, --clashes (0.35) the
  share of sword clashes (0: none, 1: heavy clusters); 60 s beds by default. --everywhere (0.3; 0: none):
  one more bed at that level heard the same everywhere (not placed), so the battle is always there.
  --voices (0.5): the shouts, grunts, cries, roars and death screams, more and louder toward 1. deck-battle:
  battle-rhythm with the opening ship's fighters' grunts and cries up front (defaults --voices 0.85,
  --everywhere 0.8, --clashes 0.4, --density 0.6).
  battle / clashes / cries: the older even beds. The beds are new sounds of the mod's bank (in the level's set).
  --at-crowd: --count emitters (default 6) at the clusters of a crowd's groups (crowd --list), heard at full
  volume within 12 m and fading with distance; else a ring of --radius metres (default 60) round --centre.
  Each starts when the Prince comes within --reach (default 200 at a crowd) and loops. The battle ambience is
  recorded by --name (default "Battle ambience"): --edit makes it again, --remove NAME takes it out.
  --center is the same as --centre.
```

### jadestudio-cli sound fire --help

```
usage: jadestudio-cli sound fire <project> [--mod MOD] --room ROOM (--at X,Y,Z[;X,Y,Z...] | --near-names TEXT
         [--of X,Y,Z] [--within M] [--beyond M] [--up M]) [--local] [--kind crackle|bonfire] [--full M] [--silent M]
         [--name NAME] [--edit] [--dry-run]
  Fires that are heard: a looping sound emitter at each point playing the game's own fire loop (crackle: a
  torch's, WW Torch01 00130000, SoT 00060001, T2T 0045000F; bonfire: a big fire's roar, WW 010_scec 0013000C,
  SoT 00060015, T2T 00450013), full volume within --full metres (crackle 3, bonfire 8), silent past --silent
  (25, 70); a SoT or T2T fire keeps its own reach, as the game's fires do. --near-names: at the room's objects whose name holds TEXT (e.g.
  BF_Fire_), --up metres above them (default 1), only those within / beyond so many metres of --of (default the
  zone's origin with --local, else 0,0,0). The bank joins the level's set; one undo step, recorded as NAME
  (default "<kind> fires"): --edit makes them again, `sound ambience --remove NAME` takes them out.
```

### jadestudio-cli sound reverb --help

```
usage: jadestudio-cli sound reverb <project|game folder> [--mod MOD] --environments [--uses]
                    [--set INDEX FIELD=VALUE]... [--add-copy INDEX [--id N]]
       jadestudio-cli sound reverb <project|game folder> [--mod MOD] --occlusion [--set INDEX FIELD=VALUE]...
                    [--obstruction-ratio X]
       ... [--dry-run]   the edits planned and printed, nothing written
       jadestudio-cli sound reverb --fields
The sound project's reverb environments (all three games), occlusion materials and obstruction ratio (Warrior
Within and The Two Thrones). With a project folder the values are the mod's; each --set, --add-copy and
--obstruction-ratio is one edit of the mod (one undo step, a Changes row), as the Sounds panel's Reverb and
occlusion section makes it. A game folder is read only. --uses lists the sound events that select each
environment and the levels whose bank sets load them. Flags take on/off. Setting a value back to the game's
takes the edit out. The edits work in play-tests; a .jtmod cannot carry them yet.
Also: jadestudio-cli sound <folder> --environments | --occlusion | --obstruction-ratio X ...
```

### jadestudio-cli sound replace --help

```
usage: jadestudio-cli sound replace <project> [--mod MOD] <bank> <event|r:id> <in.wav|ogg|flac|mp3> [--no-vorbis] [--dry-run]
         [--volume GAIN] [--trim START,END]
  As the Sounds panel's Replace... and the Replace a sound task: encoded like the sample; on Warrior Within an
  .ogg stays Vorbis (the file as it is) unless --no-vorbis, or a --volume / --trim needs it decoded.
```

### jadestudio-cli sound add --help

```
usage: jadestudio-cli sound add <project> [--mod MOD] <bank> <in.wav|ogg|flac|mp3> [--dry-run] [--event 0xID] [--like 0xEVENT] [--ima] [--rate HZ] [--loop] [--vorbis] [--trim START,END]
  (bank: a game bank or one the mod adds, sound new-bank; --trim: only those seconds of the file, faded in and out)
```

### jadestudio-cli sound new-bank --help

```
usage: jadestudio-cli sound new-bank <project> [--mod MOD] <name|auto> [--like BANK] [--dry-run]
  a bank new to the game (sound/<name>.sb0, BANK_ADD, registered in the Sound catalog); its sounds take their
  settings from BANK (default: the first bank with a play event). Names: a-z 0-9 _ -, SoT <= 11, WW <= 32, T2T 3.
```

### jadestudio-cli sound import --help

```
usage: jadestudio-cli sound import <project> [--mod MOD] --from sot|ww|t2t [--from-folder DIR] <source bank> <event> <target bank>
                                  [--event 0xID] [--ima|--pcm] [--dry-run]
  the samples a sound of another game plays become new sounds of the target bank (a game bank or one the mod adds),
  in this game's format. A sound that picks at random or plays a sequence keeps that choice (a new sound of that
  kind plays it; the bank then ships whole); --each makes every sample a sound of its own instead.
```

### jadestudio-cli sound enemy-banks --help

```
usage: jadestudio-cli sound enemy-banks <project> [--mod MOD] --level NAME [--family ID,...] [--dry-run]
  The sound banks the enemies a level spawns play from (WW: their worlds' animation keys and scripts), added to
  its bank set when it lacks them (one undo step). --family: those families only (pirate, disciple, initiate,
  thief-ground, shadow-ground, assassin-ground, horde, brute, thrall, silhouette). Without a change to make it
  lists what the level spawns and lacks.
```

### jadestudio-cli sound dialog-bank --help

```
usage: jadestudio-cli sound dialog-bank <project> [--mod MOD] --level NAME [--from 045|020|010] [--at X,Y,Z]
                            [--again] [--dry-run]
  The fight one-liners (Warrior Within; on the other games it says why there are none): a dialog bank copied from a game level into the level's main room (at its middle,
  or --at, world), and LOCSTRM (the voice lines) into its bank set, as one undo step. --from: 045 (default) or
  020: the Prince, pirates, disciples, initiates, silhouettes, brutes, thieves; 010: the ship's (Kaileena
  too). --again: another bank even when the level has one. Without a change to make it says what it has.
```

### jadestudio-cli sound replace-bank --help

```
usage: jadestudio-cli sound replace-bank <project> [--mod MOD] <bank> <file.sb0> [--dry-run]
  The whole bank replaced by a .sb0 of this game's version (BANK_REPLACE); it supersedes the mod's other edits
  of that bank. As the Sounds panel's Replace whole bank...
```

### jadestudio-cli sound add-stream --help

```
usage: jadestudio-cli sound add-stream <project> [--mod MOD] <file.ss0|file.ls0> [--dry-run]
  A new stream file beside the banks (STREAM_ADD): .ss0 in Sound, .ls0 in the voice language's folder.
  As the Sounds panel's Add stream file...
```

### jadestudio-cli sound event --help

```
usage: jadestudio-cli sound event <project> [--mod MOD] --bank BANK --event 0xEVENT [--dry-run]
         [--set volume=DB] [--set pitch=RATIO] [--set min=M|default] [--set max=M|default|none]
         [--set priority=N] [--set loop=on|off]   (each --set one value; all of them one undo step)
       ... --reset          the event back to the game's values
       ... --rename 0xNEW   the mod's own event under a new id
       ... --delete         the mod's own event taken out
  A sound event of a game bank or a bank the mod adds. Without a change it prints its values. volume: dB of the
  sound it plays (0 as recorded, -96 silent); pitch: 1 as recorded (play events only); min: full volume up to
  this many metres; max: silent beyond; default: the game's roll-off. The game's own events cannot be renamed
  or deleted (scripts and objects play them by id). As the Sounds panel's event values.
```

### jadestudio-cli sound replace-track --help

```
usage: jadestudio-cli sound replace-track <project> [--mod MOD] --bank BANK --event 0xID --track N --with FILE
         [--volume GAIN] [--trim START,END] [--dry-run]
  One track of a multitrack (layered music) replaced, as the Sounds panel's Replace this track...: --event names
  a sound event that plays the multitrack (or the multitrack's own id), --track its track from 0 (as Export WAV
  names the files, _t0, _t1...). FILE (WAV, OGG, FLAC or MP3) is resampled to the track's rate and channels,
  padded with silence or cut to the track's length, encoded with the track's codec and spliced into the woven
  stream; the other tracks keep their bytes. A streamed multitrack moves to a new stream file (the bank then
  ships whole). A track in a codec the Studio does not write is refused.
```

## play

```
usage: jadestudio-cli play <project> [--level NAME] [--checkpoint NAME.gao|KEY] [--spawn X Y Z [YAW]]
                           [--exec "CONSOLE COMMAND"]... [--openjade PATH] [--install DIR] [--staging DIR]
                           [--full] [--dry-run] [--no-wait] [--live-link]
       jadestudio-cli play log <openjade.log | play-test folder>
       jadestudio-cli play build <project> <out.bf> [--from MOD_OVERLAY_DIR] [--full]

play     builds the active mod (an overlay archive over the base archive; --full: a whole cooked
         archive), stages %LOCALAPPDATA%/Jade Studio/playtest/<game>/, starts openjade there at the
         start point, waits for it to exit and lists the problems in its log. --dry-run prints the
         staging layout and the command line and starts nothing (and builds nothing).
         openjade.exe: --openjade, else %JADESTUDIO_OPENJADE%, else <install>/openjade.exe.
         The install folder defaults to the workspace's game folder (media settings, else the base
         archive's folder), and Video/ then comes from its video folder (the Videos panel's).
         --spawn: engine coordinates (+Z up); YAW in degrees, from +X toward +Y.
         --live-link: the game listens for the live link on a free port, written to live-link.txt
         in the play-test folder, where jadestudio-cli live finds it.
         A new level of the mod (jadestudio-cli zone, the New Zone wizard) starts at its checkpoint
         unless --checkpoint names another; SoT runs --map 0101_Entree --checkpoint <the zone's>
         (works with every openjade; one that lists a mod's levels in Special Load also lists it there).
log      lists the script faults, script output, load errors and warnings of a log.
build    writes the overlay archive (or with --full the cooked archive) of a project and an
         optional mod overlay folder, and prints how long it took.
Exit codes: 0 ok, 1 usage or failure, 3 the game logged errors.
```

## zone

```
usage: jadestudio-cli zone <project> --mod MOD --template empty|copy|blockout --name NAME [--from LEVEL]
                           [--game sot|ww|t2t] [--floor ROOM:KEY] [--spawn ROOM:KEY]
                           [--no-level-defaults] [--dry-run]
                           blockout: --file FILE.glb|.gltf [--split nodes|materials]
                           [--lighting quick|vertex] [--ambient R,G,B] [--box]
                           [--material NODE_OR_MATERIAL=GAMEMATERIAL]... [--auto-uv METRES] [--subdivide METRES]
                           [--surface NODE_OR_MATERIAL=KIND]... (auto floor ledge nograb wall wallrun column pole beam)

Writes a new level <NAME>_wol_<key>.bin and its room(s) into mod MOD (created when missing):
  empty   one room: a retail floor and a checkpoint sector copied in (or --floor / --spawn,
          ROOM a pack name or key, KEY an object key, hex); the level lists the technical
          worlds (Prince, camera, HUD, move kits...) of --from (default: the game's choice).
  copy    every room of level --from that is not a technical world, under new keys.
  blockout  the empty room without the retail floor: the --file's geometry imported into it
          (jadestudio-cli import-geometry --help), the checkpoint on its highest walkable top
          face near the origin, or at a node named "spawn".
LEVEL: a level name ("055_ExitTo045"), its WOL key or its pack key (hex).
T2T: the level also gets a row in Global's level-defaults lookup (--no-level-defaults: not).
--game: refuse when the project is another game. --dry-run: plan and print only (the mod's
key counter does not move). Prints the openjade / jadestudio-cli play lines to start it.

       jadestudio-cli zone <project> --mod MOD --list
       jadestudio-cli zone <project> --mod MOD --remove NAME
--list: the mod's new levels, their bins and how each is started. --remove: takes a new level
out of the mod (its bins, its T2T level-defaults row; the mod's other zones are kept).
(Also: --rename ZONE --name NEW, --add-room NAME --level LEVEL [--at X,Y,Z], --rooms LEVEL: zone --rename --help)
(Also: rooms, portals and occluders: --visibility LEVEL, --room ROOM --object KEY --make-room | --make-portal A,B |
 --set-portal A,B | --make-occluder | --remove-visibility | --members KEY,...: zone --visibility --help)

       jadestudio-cli zone <project> --mod MOD --connect ZONE --from-level LEVEL [--room ROOM]
                           [--at X,Y,Z] [--heading DEG] [--checkpoint CP] [--zone-at X,Y,Z]
                           [--mechanism auto|changemap|portal] [--no-return] [--dry-run]
Connects the mod's zone ZONE to game level LEVEL: an exit copied from a retail one into ROOM (default:
the room under the point; a portal goes into the level's primary room) at X,Y,Z (default: 4 m ahead
of the level's checkpoint), and the way back in the zone. changemap (WW, SoT: a fade and a restart at
the zone's checkpoint; back at checkpoint CP of LEVEL) or portal (T2T: walked through; the zone's room
moves to the doorway, HEADING the way in, 0 = +Y). A new zone is connected as it is made with
--name ... --from-level LEVEL (and the same options). Prints what to try in the game.

       jadestudio-cli zone <project> --mod MOD --move NAME --by DX,DY,DZ | --to X,Y,Z|default [--dry-run]
Moves the mod's zone NAME in the world: every object of its rooms (objects the mod edits through a view
too; parked templates stay), its navigation grids and its cutscenes' camera keys and triggers, one undo step.
--to: where its origin goes (default: the game's zone origin, 1500,-1500,0, clear of the objects the
technical worlds keep near the world origin); --by: an offset. The origin is recorded in the mod's zones.json.
Blockout: --origin X,Y,Z|default|world places a new zone (default: the game's zone origin; world: 0,0,0).
Coordinates given to other commands (kit, enemy, cutscene...) are world coordinates; `kit --local` takes
them relative to the zone's origin.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused (the reason is printed).
```

### jadestudio-cli zone --rename --help

```
usage: jadestudio-cli zone <project> --mod MOD --rename ZONE --name NEW [--dry-run]
       jadestudio-cli zone <project> --mod MOD --add-room NAME --level LEVEL [--at X,Y,Z] [--dry-run]
       jadestudio-cli zone <project> [--mod MOD] --rooms LEVEL

--rename: a zone of the mod gets another name: its level pack (the Special Load entry and what --map takes) and
          the room packs named after it. Keys, contents and its bank set stay. One undo step.
--add-room: a new room in LEVEL (a game level or a zone of the mod): a retail floor and a checkpoint sector,
          as the New zone wizard's Empty room, standing at X,Y,Z (default 0,0,0); the level lists it before its
          main room. Its checkpoint restarts in LEVEL and is not the level's default start. One undo step.
--rooms:  the rooms LEVEL loads, their objects and their rooms/portals/occluders (controller type 36).
```

### jadestudio-cli zone --visibility --help

```
usage: jadestudio-cli zone <project> [--mod MOD] --visibility LEVEL
       jadestudio-cli zone <project> [--mod MOD] --room ROOM --object KEY --make-room [--members KEY,...]
       jadestudio-cli zone <project> [--mod MOD] --room ROOM --object KEY --make-portal A,B [--box X0,Y0,Z0,X1,Y1,Z1]
       jadestudio-cli zone <project> [--mod MOD] --room ROOM --object KEY --set-portal A,B
       jadestudio-cli zone <project> [--mod MOD] --room ROOM --object KEY --make-occluder [--box ...]
       jadestudio-cli zone <project> [--mod MOD] --room ROOM --object KEY --remove-visibility
       jadestudio-cli zone <project> [--mod MOD] --room ROOM --object KEY --members KEY,...

Rooms, portals and occluders of the visibility system (controller 36), as Level setup > Rooms edits them:
  --visibility    every room, portal and occluder of the level, with the ids portals name (A,B)
  --make-room     the object becomes a room (Warrior Within: with a new collection of the pack's objects, or
                  --members; Sands of Time: naming the room's world). Not The Two Thrones (it has none).
  --make-portal   the object becomes a portal joining rooms A and B (ids from --visibility); its quad is the middle
                  of its box across the thinnest axis (--box sets the local box)
  --make-occluder The Two Thrones: the object's box hides what is behind it
  --members       a Warrior Within room's collection: the objects that belong to it
One undo step of the mod each; --dry-run plans only.
Exit codes: 0 written (or listed / planned), 1 usage or failure, 2 refused.
```

## export-room

```
usage: jadestudio-cli export-room <project> [--mod MOD] --room ROOM|--level NAME --out FILE.glb [--no-textures] [--no-collision]
A room (or every room of a level) as a .glb to build beside in Blender: what its objects draw, where they stand, with
their textures, and its collision as one mesh room_collision_ROOM. Every node is marked as a reference: Import geometry
leaves it out of a file that still holds it. Skinned characters are left out. Nothing of the project changes.
```

## import-geometry

```
usage: jadestudio-cli import-geometry <project> --mod MOD --room ROOM --file FILE.glb|.gltf
                           [--split nodes|materials] [--lighting quick|vertex] [--at X,Y,Z] [--yaw D] [--scale S] [--foot-pivots]
                           [--ambient R,G,B] [--box] [--prefix NAME] [--template ROOM:KEY] [--dry-run]
                           [--material NODE_OR_MATERIAL=GAMEMATERIAL]... [--auto-uv METRES] [--subdivide METRES]
                           [--surface NODE_OR_MATERIAL=KIND]... (auto floor ledge nograb wall wallrun column pole beam)
                           [--blend MATERIAL=opaque|over|cutout]... [--allow-over-65k]
                           [--empties]
       jadestudio-cli import-geometry <project> [--mod MOD] --linked | --again ID|all
       jadestudio-cli import-geometry --preview-edges FILE.glb [--out EDGES.json] [--surface NAME=KIND]...
                           the grab edges and lines an import of FILE will have, from the file alone

--empties: the file's named empties are placed too (kit:ID, enemy:FAMILY, light:omni|spot|directional|ambient,
checkpoint, trigger, sound:EVENT, particle:ROOM:KEY, create:CREATOR; extras set the values by their ids).
--linked: the files imported into the mod, changed or not; --again: one of them (or all) imported again in
place: the same room, place, materials, surfaces and lighting; what named its objects names the new ones.
Imports the file's meshes into ROOM (a room of the game or of the mod's new zones: its pack name,
its name before _wow_, or its key in hex) of mod MOD (created when missing), one undo step:
  --split      nodes: one object per glTF node (default); materials: one per glTF material.
  --lighting   quick: a flat ambient in the vertex colours (--ambient, 0..1, default 0.5,0.5,0.5);
               vertex: the file's COLOR_0, and a lightmap a node's or material's extras.lightmap
               names (an image index or a file), drawn through TEXCOORD_1.
  --at         added to every position (metres, engine axes: +Z up).
  --yaw D, --scale S   the file turned about its origin (degrees, seen from above) and scaled, before --at.
  --foot-pivots   every object turns about the middle of its foot (else about its node's origin).
  --box        boxes from the bounds instead of collision meshes.
Collision: each object's own mesh, or node <name>_col / <name>_collision for node <name>,
or extras.collision on a node: "box", "none" or another node's name.
A node named "spawn" marks where a Blockout zone starts.
Game materials: --material NAME=GAME (repeatable) makes the glTF material or node NAME draw the game's
material GAME (a key in hex or a curated name, --list-materials; texture:KEY for a game texture); a glTF
material's or node's extras.gameMaterial / extras.gameTexture does the same in the file. The material and its
textures are copied into the room under their own keys unless the room holds them.
  --auto-uv    box-projected UVs at METRES per texture tile (world space: neighbouring boxes tile on).
  --subdivide  cuts visual triangles to edges of at most METRES (for Light the room; collision keeps the file's).
Blended materials: a glTF material with alphaMode BLEND (or extras.blend "over") is drawn over what is under it,
by its vertex colours' alpha (COLOR_0, kept by both lightings and by Light the room) times its texture's alpha:
a soft transition between two ground textures is a copy of the border's triangles with the other material and
an alpha ramp. It writes no depth and is pushed slightly towards the camera, as the game's own ground overlays;
parts drawn over get no collision of their own. MASK (or "cutout") cuts at alphaCutoff. --blend NAME=KIND
(repeatable) sets it by material name.
Size: an object holds at most 65,535 vertices, and a bigger one is refused, unless the mod allows models over
65k (jadestudio-cli mod <project> --properties --wide-models on) or --allow-over-65k is given for this run:
it is then written with 32-bit indices, which only openjade draws. Distinct positions and UVs stay
within 65,535 per object either way.
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.

       jadestudio-cli import-geometry <project> --templates [--count N]
Lists the game's static objects a Blockout can be made from (mesh, multi-material, collision
mesh), smallest first, with counts of how retail static geometry is lit and collides.

       jadestudio-cli import-geometry <project> --mod MOD --room ROOM --apply OBJECT=GAMEMATERIAL [--slot N]
                           [--auto-uv METRES] [--subdivide METRES] [--dry-run]
Apply game material: static object OBJECT (hex) of ROOM imported again from its own mesh and collision with
GAMEMATERIAL on material slot N (default: every slot); it takes the old object's place in the room's list.

       jadestudio-cli import-geometry <project> --list-materials | --survey-materials [--count N]
The curated game materials (id, key, texture, metres per tile), or every plain material of the
game's baked static rooms by the area it covers.

       jadestudio-cli import-geometry --sample OUT.glb [--spawn]
Writes a small blockout to try: a 10 x 10 m floor (top at 0), a ramp with a simpler Ramp_col,
a textured wall, a vertex-coloured pillar (with --spawn: a node named spawn at 1,1,0).
```

## light

```
usage: jadestudio-cli light <project> [--mod MOD] --room ROOM [--ambient R,G,B] [--shadows] [--occlusion]
                           [--prefabs] [--game] [--objects KEY,KEY...] [--fog-from ROOM [--replace-fog]] [--match] [--dry-run]
Two forms. Without --set: Light the room (also: jadestudio-cli light-room). With --set KEY: one light object.

Light the room: bakes the vertex colours of the room's static geometry the mod added (Import geometry;
with --prefabs also placed static prefabs, with --game the room's own geometry too) from the room's light objects (omni, spot, directional; the
engine's model: ambient + colour x N.L x linear falloff between the light's ranges). Dynamic objects (the
Prince, enemies, traps, anything animated or scripted) are never written: they take the lights at run time.
  --ambient    0..1 per channel (default: the colour of the room's ambient object, else 0.3).
  --shadows    a ray from each vertex to each light against the room's collision.
  --mesh-shadows  the room's visible static meshes block light too (a tree's crown, a banner), not only
               its collision
  --light-maps [--light-map-texel M] [--light-map-region X,Y,R]  shadow light maps on the floors of a
               room (most of their area facing up; with --game the game's too): a texture of their shadows, M metres a
               texel (0.1), drawn over their colours; floors reaching the region only (world X,Y, R metres)
  --receiver on|off|auto  (with --set KEY, any object) it receives character shadows, or not, whatever the
               bake's region; auto: the bake decides again (the Inspector's Receives character shadows)
  --live-only on|off  (with --set KEY) the light lights characters only: Light the room leaves it out (a
               brighter key or a fill for the Prince and enemies; the statics keep the room's bake)
  --receive-region X,Y,R  with --receive-shadows on: only floors with a triangle within R m of X,Y receive
               (each receiver is drawn again for every shadow map, every frame)
  --receive-shadows on|off  shadow projectors' character shadows land on the lit objects (WW / T2T: their
               visuals' flag 0x10000 and their materials' bit 0x80, the room's copies); the mood's
               character-shadows=on sets it
  --occlusion  darker ambient in corners (short rays against the room's collision).
  --match      match the room's other objects: every baked visual the mod added (also placed prefabs and kit
               items with behaviours, which keep their source room's colours otherwise) is baked, every
               visual lit at run time (flames, weapons) is linked to the room's ambient and fog, and the
               ambient object takes the bake's ambient colour: statics and dynamics share one ambient.
  --fog-from   the ambient light and fog pair most objects of game room ROOM use is copied into the room
               (when it has none: a Blockout zone) and the lit objects name it (the Prince takes his ambient
               colour from what he stands on; fog follows the visual's fog link). Same undo step. A room with a pair
               keeps it; --replace-fog copies ROOM's pair in instead and relinks every lit object to it.
Vertex colours show the texture x colour x 2 (0.5 = the texture as painted). Run it again after moving a
light. --color is the same as --colour. --dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage
or failure, 2 refused.

One light object:
       jadestudio-cli light <project> [--mod MOD] --room ROOM --set KEY [--range START,END] [--colour R,G,B]
                           [--kind omni|spot|directional] [--enable | --disable] [--main-bank on|off]
                           [--channel N] [--keep-in-ambient on|off] [--shadow-projector on|off]
                           [--shadow-light X] [--per-pixel on|off] [--dry-run]
Edits one light object of the room (a game room or a zone's) as the Inspector's Light component does: its
class resource's gro-json view (added when missing), checked as the cook imports it, one undo step.
  --range      START,END in metres (the light falls off linearly between them)
  --colour     0..1 per channel (stored doubled for old light versions, which the game halves)
  --main-bank  on: the light lights the Prince and enemies at run time (0x200); off: only the bake uses it
  --channel    0..31: the light's channel. An object whose Visual ticks "Ignore lights of channel N" skips
               it (view --set /visual/excludedLightChannels/channelN=true); only channels 0..7 can be
               ignored, a light on 8..31 lights every object it reaches
  --keep-in-ambient  on: a directional light (or an omni acting as one) still lights objects drawn in
               ambient-only mode instead of only adding to their ambient colour (0x8000)
  --shadow-projector  on: an omni or spot light casts the Prince's and characters' shadows away from where
               it stands and lights nothing itself (0x80000, WW / T2T); its range is where they fade out
  --cone       a spot's full width in degrees (its outer angle; the inner 0.9 of it); a spot shadow
               projector casts over this cone along its -Y axis
  --per-pixel  on: the light also lights normal-mapped materials (the per-pixel bank: the Brute's body takes
               only these lights and the ambient; WW / T2T)
  --shadow-light  0..1: the light left inside those shadows (0.45 dark, 0.8 faint; the colour's alpha)
Then bake the room again: jadestudio-cli light <project> --room ROOM.

       jadestudio-cli light <project> [--mod MOD] --room ROOM --report
What the engine draws each object with (stored colours of baked visuals; ambient + selected main-bank lights
of dynamic ones) next to the baked floor under it; the room's lights (bank, bounds) and controllers.

       jadestudio-cli light <project> --survey
How the game's rooms are lit: light objects by kind and flags, torch lights, which visuals are baked.
```

## vertex-colors

```
usage: jadestudio-cli vertex-colors <project> [--mod MOD] --room ROOM --object KEY [--info]
       jadestudio-cli vertex-colors <project> [--mod MOD] --room ROOM --object KEY --export FILE.glb
       jadestudio-cli vertex-colors <project> [--mod MOD] --room ROOM --object KEY --import FILE.glb [--dry-run]
       jadestudio-cli vertex-colors <project> [--mod MOD] --room ROOM --object KEY --bake [--shadows] [--occlusion]
                                        [--ambient R,G,B] [--dry-run]
       jadestudio-cli vertex-colors <project> [--mod MOD] --room ROOM --object KEY --fill R,G,B [--dry-run]

Vertex lighting (also: jadestudio-cli vertex-lighting): a placed object's own lighting, as the Inspector's Vertex
lighting component edits it: the colours the
object stores for its mesh (drawn instead of the room's lights when its visual has the baked vertex colors draw
flag) and its lightmap UVs. Written through the object's vertex colours file (added to the mod when it has none),
checked as the cook imports it; one undo step of the mod.
  --info     whether the object draws its stored colours, how many it has, whether the mod changed them
  --export   the object's mesh with its colours (COLOR_0) and lightmap UVs (TEXCOORD_1) as a .glb: paint it in
             Blender (Vertex Paint) and export glTF with the vertex colours (Data > Mesh > Vertex Color: Active)
  --import   the colours (and lightmap UVs) of a painted .glb of this object; its points must stay where they
             are (the mesh itself is changed through its own .glb)
  --bake     Light the room for this object only: its colours from the room's enabled lights and the ambient
             colour of the ambient object it links to (--ambient R,G,B, 0..1, gives one); --shadows, --occlusion
             as light --room
  --fill     every colour becomes R,G,B (0..255; alpha kept). 128,128,128 shows the texture as painted
Works on the Sands of Time, Warrior Within and The Two Thrones. Not for an object that stores no
colours of its own or shows a LOD set instead of one mesh.
Exit codes: 0 written (or listed / planned), 1 usage or failure, 2 refused.
```

## relight

```
usage: jadestudio-cli relight <project> [--mod MOD] --room ROOM[,ROOM...] | --bin TEXT [--match light|mood]
                              [--strength S] [--bounces N] [--glows N] [--cell M] [--keep-ambient] [--cpu] [--per-object] [--dry-run]

Relight a game room: a completely new bake of the room's stored vertex colours (its static geometry drawn with
stored colours) that keeps the room's atmosphere. The bake takes the room's own light objects (the set that
matches the game's colours best), adds glows where the game's colours hold light no light object explains,
then bakes soft shadows, sky light with darker corners and light bouncing between the room's surfaces (their
textures' colours) on the GPU. The result keeps the original's light where it falls (warm pools, cool dim
corners, its colours) and adds the new bake's shadows, darker corners and bounce on top, the brightness of
each region kept: a dark room stays dark. Moving objects, effects (light
shafts, glows) and skinned meshes keep their colours. The colours are written into each object's vertex
colours file (the second stream; the raw colours follow), for every bin holding the object; one undo step.
Run it again after the meshes change (a subdivision): it bakes for the vertices the mod has.
  --room       a room by its bin name or its stem (615_Forge); several with commas
  --bin TEXT   every room whose bin name holds TEXT (the remaster's filter)
  --match      light: the original's colours with the new shadows, darker corners and bounce (default);
               mood: only the original's broad brightness and colour, region by region, with the new bake's
               detail (evens out the original's local light pools)
  --strength   0..1: how much new detail against the original look (0.85)
  --bounces    0..2: light bounced between surfaces (1)
  --glows      0..12: glows fitted to the game's colours where no light object explains them (6; 0 none)
  --cell       metres: the size of the regions whose brightness stays as it was (2.5; 1.25 with --match mood)
  --keep-ambient  the room's ambient object (what lights the Prince, enemies, flames) is never changed;
               without it, it follows when the statics' mean brightness moves by more than 5 %
  --cpu        bake on the CPU (hard shadows, darker corners, no bounce)
  --per-object one line per relit object
  --dry-run    plan and print the numbers (before / after mean, percentiles, regions); nothing written
Works on the Sands of Time, Warrior Within and The Two Thrones.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## normal-maps

```
usage: jadestudio-cli normal-maps <project> [--mod MOD] (--level L | --bin B | --room R[,R...] | --all) [--strength S]
                                  [--diffuse] [--replace-existing] [--material KEY[,KEY...]] [--format 32bit|dxt1]
                                  [--per-pixel-lights N] [--export DIR] [--per-material] [--dry-run]

Make normal maps from textures: every world material of the rooms whose first layer is an opaque texture lit by
the stored vertex colours gets a normal map made from that texture (its relief from the colours, broad light
and shadow painted into the texture taken out, tileable, see-through texels of cut-outs kept flat, the size of
the texture as the mod has it, every mip level). The material gets a normal-map layer that keeps its baked
colours and adds per-pixel specular light (and per-pixel diffuse light with --diffuse), with a specular colour
and sharpness for its surface (stone and plaster low and broad, wood lower, metal brighter and tight; lower for
dark textures). The meshes drawing it get the per-pixel output and, where their stream has none, normals and
tangents. Every copy in every bin of the rooms is written; one undo step. The game lights normal maps only
with lights of its per-pixel bank (light --set KEY --per-pixel on).
Skipped with the reason: materials of objects lit at run time, skinned meshes, the sky, glass, glows, decals
and shadows (blended layers), reflection pairs, materials that have the game's own normal map (unless
--replace-existing).
  --level L          a level by its rooms' name (615_Forge: both bins), or a bin name
  --bin B            every room whose bin name holds B
  --room R           rooms by bin name or stem, several with commas
  --all              every room of the game
  --strength S       0.1..4: the depth of the relief (1)
  --diffuse          per-pixel diffuse light too (the game's own world materials use specular only)
  --replace-existing the game's own normal maps are replaced by made ones
  --material KEY     only these materials
  --per-pixel-lights N  0..32: per room, up to N lights in the per-pixel bank, the only lights the game's normal-map
                     passes take: the room's strongest lights join it with their colours and ranges (12; 0: none)
  --format F         32bit (exact, 4 bytes a texel: the default) or dxt1 (8 times smaller, blockier light)
  --export DIR       writes each texture, its normal map and a lit preview as PNG files into DIR
  --per-material     one line per material, map and skip
  --dry-run          plan, measure and print; nothing written
Works on Warrior Within and The Two Thrones; the Sands of Time draws no normal maps (refused).
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## subdivide

```
usage: jadestudio-cli subdivide <project> [--mod MOD] (--model KEY[,KEY...] | --bin NAME[,NAME...] | --level NAME | --all)
           [--max-level N] [--crease-angle DEG] [--profile auto|character|prop|architecture] [--no-baked-light]
           [--crease-material-borders] [--with-technical] [--export DIR] [--preview-only] [--quiet] [--dry-run]

Subdivide models: the game's own models made rounder where they curve, as the Inspector's Subdivide and the Room
tool "Subdivide every model in this level" do it. Every original vertex stays where it is (pieces still meet,
collision still fits); new vertices sit on the smooth surface the model's shape implies. Hard edges stay
straight (faces meeting at more than the crease angle, open borders), flat faces stay flat, curved parts
(columns, arches, characters, weapons) get as many vertices as their curve needs. Textures, vertex colours,
the stored light, normals and skin weights follow. Written into every bin holding the same model, one undo step.
  --model        these models (keys)
  --bin          every model of these bins (a name, its stem before _wow_, or its key)
  --level        every model of the level's rooms (--with-technical: also its shared worlds, the Prince's...)
  --all          every model of the game
  --max-level    most segments one original edge is cut into (default 16)
  --crease-angle faces meeting at more than this many degrees keep a hard edge (default by kind: architecture
                 38, props 45, characters 60)
  --profile      how fine: character (skinned), prop (small or lit at run time), architecture; default auto
  --no-baked-light  no extra vertices on flat walls for the light bake (by default flat faces of models drawn
                 with baked light get edges of at most 50 cm)
  --crease-material-borders  a border between two materials keeps a hard edge too
  --export       write each subdivided model (KEY.glb) and the game's (KEY.before.glb) into DIR
  --preview-only measure and report, write nothing into the mod
  --quiet        totals, capped and skipped models only (no line per model)
A model stays within 65,535 drawn vertices unless the mod allows models over 65k (Mod properties); one that
would go over is subdivided less (flat walls first, the most curved parts last) and listed as capped. Lower
levels of detail, collision, particle meshes, billboards, sky domes and meshes nothing draws are left as they are.
Works on the Sands of Time, Warrior Within and The Two Thrones.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## mood

```
usage: jadestudio-cli mood <project> [--mod MOD] --room ROOM (--preset NAME | --from-room [GAME:]ROOM | --set NAME=VALUE ...)
                          [--box X0,Y0,Z0,X1,Y1,Z1 [--local]] [--source OTHER] [--no-bake] [--with-sky] [--dry-run]
Room mood: one look for a room (or a box region of it), one undo step:
  ambient colour and fog (the room's ambient / fog pair, made when it has none; a box gets a pair of its own
  that only the objects inside it name), a key light (directional: sun, moon or fire glow; lights the Prince
  and enemies), a post-effect volume over the room or the box (tint, brightness, smart blur; Warrior Within and
  The Two Thrones: Sands of Time has none, its moods do the rest), then Light the room (match the room's
  objects, with the mood's shadows and corner occlusion). A mood applied to the room again replaces the
  previous mood's key light and volume.
  --preset     a named mood measured on a retail room (mood <project> --list)
  --from-room  copy the mood of a room: ROOM of this game, or sot:ROOM / ww:ROOM / t2t:ROOM of another game's
               project (JADESTUDIO_<GAME>_PROJECT or --source OTHER; the Studio: Settings > Other games)
  --set        a value on top (repeatable): ambient=R,G,B fog=R,G,B fog-range=START,END fog-density=F
               key=R,G,B|none key-dir=YAW,PITCH tint=R,G,B|none brightness=F|none (0.5: as painted) blur=N
               shadows=on|off occlusion=on|off
               character-shadows=on|off (WW / T2T, whole room: a shadow projector kept by the Prince,
               toward the key light, so he and the characters by him cast shadows anywhere)
               shadow-light=F (light left in those shadows, 0..1; 0.45) shadow-distance=M (5..40; 20)
  --box        a box region (world metres; --local: from the zone's origin)
  --no-bake    leave Light the room out (run `light --room ROOM --match` later)
  --with-sky   the preset's sky too, in the same undo step (sky --list shows which mood each sky goes with)
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.

       jadestudio-cli mood <project> --list
The presets: their values and the retail room each was measured on.

       jadestudio-cli mood <project> [--mod MOD] --measure ROOM
       jadestudio-cli mood <project> --survey [--search TEXT]
A room's mood as MeasureMood reads it (its ambient pair, fog, brightest directional light, largest post-effect
volume), or every room's. Read only.
```

## dress

```
usage: jadestudio-cli dress <project> [--mod MOD] --room ROOM (--palette NAME | --props SOURCE,SOURCE...)
                           [--rule floor|wall|corner|around|ledge|line] [--count N] [--seed N] [--spacing M]
                           [--region X0,Y0,Z0,X1,Y1,Z1] [--keep-clear X0,Y0,Z0,X1,Y1,Z1]...
                           [--keep-clear-path X,Y,Z;X,Y,Z...[@WIDTH]]...
                           [--centre X,Y,Z --radius R] [--along X,Y,Z;X,Y,Z... [--side left|right|both] [--offset M]]
                           [--yaw MIN,MAX] [--scale MIN,MAX] [--jitter M] [--margin M] [--local] [--no-face]
                           [--no-traversal] [--no-kit] [--no-doorways] [--no-lights] [--no-bake]
                           [--sot-project P] [--ww-project P] [--t2t-project P] [--dry-run]
Dress the room: props placed by a rule, the Prince's route kept clear, one undo step.
  SOURCE       ROOM:KEY (a static object of this game, a prefab library id), kit:ID (a Level kit item),
               GAME:ROOM:KEY (a static prop of another game: sot, ww, t2t; its project from Settings > Other
               games, JADESTUDIO_<GAME>_PROJECT or --sot-project / --ww-project / --t2t-project), or a palette
               prop's name with --palette
  --rule       floor: scattered on the floor; wall: backs to the walls; corner: where walls meet; around: a ring
               round --centre; ledge: on ledge tops, set back from the edge; line: along --along at --spacing
  --keep-clear a box nothing stands in (repeatable); --keep-clear-path the Prince's route (3 m wide unless @WIDTH)
               Traversal events (grab edges, columns, poles, beams, ladders), Level kit items and doorways are
               kept clear too (--no-traversal, --no-kit, --no-doorways leave them out; --margin metres round events)
  --seed       the same seed gives the same room; another seed rolls again
  --local      points and boxes from the zone's origin
  --center     the same as --centre
Fire props (braziers, lamps) get a light at their flame; then Light the room (match) bakes the props.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.

       jadestudio-cli dress --palettes
The palettes and their props.
```

## sky

```
usage: jadestudio-cli sky <project> [--mod MOD] --room ROOM --use [GAME:]SKY [--reach M] [--fog] [--source OTHER] [--dry-run]
       jadestudio-cli sky <project> [--mod MOD] --room ROOM --remove [--dry-run]
       jadestudio-cli sky <project> [--mod MOD] --level LEVEL [--use [GAME:]SKY [--reach M] | --remove] [--dry-run]
       jadestudio-cli sky <project> --list [--game sot|ww|t2t] [--look LOOK]
A sky over a room: a retail dome with its clouds, sun or moon, of this game or another one, centred on the room
and sized to it, drawn with its own colours. One undo step; using a sky again replaces the room's sky.
  --use       a sky of the list (sky --list): its id, sot:ID / ww:ID / t2t:ID, or its name; or ROOM:KEY+KEY... of
              static objects of this game (GAME:ROOM:KEY+KEY... of another game)
              Another game's sky needs its project: JADESTUDIO_<GAME>_PROJECT or --source (the Studio: Settings > Other games)
  --reach     how far the dome stands from the room's middle (metres); without it: its retail size, made smaller
              when other rooms of the level are near (each room shows its own sky), never smaller than the room
  --fog       draw the room's fog on the sky (normally off: the sky shows its own colours)
  --remove    take the room's sky out
  --level     the level's rooms and their skies; with --use: ONE sky round all its rooms (at least 1000 m off; the rooms'
              own skies go): rooms close together need it, a room's own sky is refused there; with --remove: every
              room's sky out
--radius is the same as --reach.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## repair-views

```
usage: jadestudio-cli repair-views <project> [--mod MOD] [--dry-run]
A view of an object the mod adds (the level view's moves write one) whose raw data was rewritten since
(Light the room, ...) makes the cook refuse: "both <view> and the raw data of <key> were edited".
Keeps both: each such view is exported again from the new data with its own edits (a move, a link)
put back on top, checked as the cook imports it; one undo step of the mod. --dry-run: list them only.
Exit codes: 0 repaired (or nothing to repair), 1 failure.
```

## prefab

```
usage: jadestudio-cli prefab <project> --list [--mine] [--category C] [--search Q] [--limit N]
       jadestudio-cli prefab <project> [--mod MOD] --place ID --at ROOM@X,Y,Z [--yaw DEGREES] [--links bring|clear|keep]
                             [--also KEY,KEY...] [--source-lights] [--template-alone] [--local] [--dry-run]
       jadestudio-cli prefab <project> --save NAME --room ROOM --objects KEY[,KEY...] [--dry-run]
       jadestudio-cli prefab <project> --remove ID|NAME [--dry-run]

The prefab library (the Prefabs panel): objects of the game sorted into categories (Parkour, Interaction,
Hazards, Characters, Environment, and Mine: the prefabs you saved), made from the game's own data and cached in
<project>/jadestudio/cache/prefabs (made here when missing: about a minute on WW).
  --list       id, category, name, where it comes from; --category and --search narrow it (case ignored);
               --mine: only your own prefabs (the library is not made for it)
  --place      a prefab by id ("slot:key" or "mine:N" as --list prints it) or by its exact name
  --at         the room (pack name, stem or key; a zone's room too) and where the group's foot stands
  --yaw        turns it about the vertical (degrees), as the panel's Turn field does
  --local      --at is relative to the zone's origin (zone --move records it), as the panel's "From the
               zone's origin"; else world coordinates
  --links      what happens to the objects its values name (default bring: they come too)
  --also       objects of its room naming it, taken along (a trigger that starts it)
  --source-lights  the copies keep the source room's ambient / fog lights (default: the room's own pair)
  An enemy the game only spawns is placed as the panel places it: a spawner in the room spawns the game's own
  enemy at the point when the room loads (not turned); --template-alone copies the hidden template itself instead.
  --save       Save selection as prefab: objects of one room (--room, --objects in hex, the first is the main
               one) described and saved as one of your prefabs (category Mine, id mine:N)
  --remove     takes one of your prefabs out (its id mine:N, or its exact name)
Placing is one undo step of the mod (the copy with new keys, the worlds its values name added to the level's list).
Your prefabs are a file of the workspace (<project>/jadestudio/prefabs/mine.json), not a mod edit.
--dry-run: plan and print only, nothing written. Exit codes: 0 written (or listed / planned), 1 usage or failure,
2 refused.
```

## animation

```
usage: jadestudio-cli animation <project> [--mod MOD] <action> ...

  bank ROOM CHARACTER            a character's bank, entry by entry (CHARACTER: its object key, hex)
  bank ROOM CHARACTER --set INDEX=ANIM [--dry-run]
                                 entry INDEX of the bank points at animation ANIM (hex) of the room, which
                                 must fit the character's skeleton; INDEX = the entry count: a new entry at
                                 the end (the bank editor's Write it); one undo step
  bank ROOM CHARACTER --copy-from SRCROOM:BANK --entries LIST [--at N] [--overwrite]
       [--rig RIGROOM:RIGCHARACTER] [--retarget [--scale S]] [--root-motion keep|suppress] [--dry-run]
                                 whole entries of another bank (BANK: a bank key of room SRCROOM, or a
                                 character of it) copied into the character's bank, also from a bank no
                                 character of its room plays: every record, transition and event key, the
                                 clips and selector maps under new keys, the resources their event keys
                                 name. LIST: entry numbers and ranges (745-771,773,807), any order; they
                                 keep their numbers, or the lowest goes to --at N and the others keep
                                 their spacing from it (transitions follow them); --overwrite replaces
                                 entries that are not empty. The clips must be made for the character's
                                 skeleton (--rig names the character they were made for, checked bone by
                                 bone by name), or --retarget: each clip retargeted by bone name as
                                 new-clip does (rest pose corrected, root motion kept and scaled by hip
                                 height, or by --scale S), its event keys (hit windows, sounds) kept key
                                 for key, selector map entries on the bone of the same name. The bank
                                 editor's Copy entries from another bank; one undo step.
                                 --root-motion suppress: motion control 6 on every copied record (the
                                 clips play in place; a script moves the character)
  record ROOM CHARACTER --entries LIST [--record N|all]
                                 the entries' records: clip, rate, repetitions, motion control (in words),
                                 AI flags and parameters, transitions (CHARACTER: a character of the room,
                                 or the bank's key), and every room holding the bank
  record ROOM CHARACTER --entries LIST [--record N|all] [--motion-control N] [--rate R]
       [--repetitions N] [--ai-flags N] [--ai-parameters N] [--room-only] [--dry-run]
                                 those fields set on every record of the entries (or record N), in every
                                 room holding the bank (the game plays the copy of the room it loads
                                 first; --room-only: this room's copies only); empty entries are passed
                                 over. Motion control: 0 drive dynamics, 1 direct, 2 match dynamics rate,
                                 6 suppress translation (plays in place); the bank editor's Records; one
                                 undo step
  root-curve ROOM CHARACTER --entries LIST [--record N|all] [--step-ticks N] --out FILE
                                 each record's clip: its actor channel's translation and yaw every N ticks
                                 (default 1) in the character's animation space, written as JSON (FILE.csv:
                                 CSV); the animation editor's Root motion tab exports one clip
  show ROOM CLIP                 a clip's channels (CLIP: a channel set or an animation key)
  pose ROOM CHARACTER CLIP --tick T [--no-root] [--mesh]
                                 the skeleton posed by the clip at tick T (joint positions, metres);
                                 --mesh: also its skinned meshes posed (bounds and vertex counts)
  rig ROOM CHARACTER [--bone B]  the character's rig: its bones in their tree with the vertices each moves;
                                 --bone (index or name): that bone's parent, children, weights, and where it
                                 sits at rest and at bind (the rig view of the animation editor and bank task)
  rig ROOM CHARACTER --bone B --swing AX,AY,AZ[:GAIN[:SPEED[:WIND]]] | --no-swing [--dry-run]
                                 the bone hangs from its parent and swings (pulled by AX,AY,AZ m/s2, feeling GAIN
                                 of its parent's motion), or no more; one undo step (the rig view's Swing)
  programs ROOM                  the programs a new event key can run (every program the room's clips run)
  matrices ROOM CLIP             the clip's matrix keys (camera and object-driving channels)
  event-add ROOM CLIP CHANNEL --tick T --program N [--sound EVENT] [--dry-run]
                                 (CHANNEL "new": a new event channel of the clip, the actor's; any clip takes one)
                                 a new key in event channel CHANNEL at tick T running program N of
                                 'programs' (its sound event changed with --sound); one undo step
  matrix ROOM CLIP CHANNEL KEY --values "16 numbers" [--dry-run]
                                 a matrix key's values (rows: X, Y, Z axes, position); one undo step
  driving ROOM CLIP [--channel N] the keys of the clip's object-driving channels (an object key in the
                                 channel's header; rotation or position keys)
  driving ROOM CLIP --channel N --key T (--set "x y z [w]" | --move T2 | --remove) [--dry-run]
                                 the key at tick T: its value set (a rotation as a quaternion x y z w, a
                                 position x y z; no key at T: a new key there), moved to tick T2, or
                                 removed; one undo step, through the clip's events view
  events ROOM CLIP               the clip's event keys (footsteps, sounds, camera keys) in words, each
                                 with its arguments numbered (the values its program hands the game)
  event ROOM CLIP CHANNEL KEY (--move TICK | --remove | --copy TICK | --sound EVENT | --arg I=VALUE)
        [--dry-run]              one event key moved, removed, copied to another tick, its sound event
                                 changed, or its argument I set (a whole number, a number, true/false, or
                                 a key in hex, as 'events' shows its type); one undo step, through the
                                 clip's events view
  new-clip ROOM CHARACTER (--glb FILE [--anim N] [--fps F] | --from SRCROOM:KEY [--from-game sot|ww|t2t |
           --from-project PATH]) [--entry N] [--rate R] [--scale S] [--no-events] [--no-rest-correction]
           [--record-from ENTRY[:RECORD]] [--play-once | --loop] [--room-only] [--name NAME] [--dry-run]
                                 a new clip written into the character's bank: from the glTF file's
                                 animation N (its times read at F frames per second: --fps, else the
                                 file's own ticksPerSecond, else 60 for a Studio animation view, else the
                                 frame rate in the file's extras (Blender's scene fps as a custom
                                 property); a file that says none is refused without --fps; the review
                                 says which), or a clip
                                 of another character (an animation or channel set KEY of room SRCROOM,
                                 of this game or another game's project: retargeted by bone name). --entry
                                 replaces that entry (default: a new entry at the end); --rate ticks per
                                 second (60 = 1x); --scale the root motion scale (default: hip heights;
                                 the source's root motion is always kept);
                                 --no-events: the template clip's event keys are not kept.
                                 The record (rate, transitions, motion control, AI flags) is copied from
                                 the entry replaced, else the bank's first animation, record 0;
                                 --record-from: from entry ENTRY's record RECORD (default 0), with that
                                 clip's event keys. --play-once: the animation ends after the clip (a
                                 script waiting for its end goes on); --loop: it plays again from its start;
                                 default: as the record copied. Every room holding the bank gets the entry
                                 (the same number; each bank copy its own animation and clip keys): the
                                 game plays the copy of the room it loads first; --room-only: this room's
                                 copy only.
ROOM: a pack name, its stem (before _wow_) or key. --mod: the mod worked in (default: the active one).
Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## character

```
usage: jadestudio-cli character <project> [--mod MOD] --base KEY --name NAME [--source ROOM]
                                [--texture FILE | --texture KEY=FILE]... [--model FILE.glb | --model MESH=FILE.glb]...
                                [--stat NAME=VALUE]...
                                [--clone-behaviour] [--animation INDEX=ANIM]... [--place ROOM[@X,Y,Z]]
                                [--spawn [--trigger X,Y,Z [--trigger-size W,D,H] | --on-load] [--no-grid] | --bare]
                                [--no-worlds] [--dry-run]

A variant of base character KEY (an object key, hex) of room ROOM (a pack name, its stem or key; default:
the room holding KEY, an ACT_ world first), named NAME, copied into the --place room (a game room or a zone's,
by pack name or stem; default: the base's room) with new keys for everything it changes, so the original
never changes:
  --texture    a texture of the base (KEY; without one, its largest) gets the image (PNG, JPEG, BMP, GIF, TIFF,
               TGA or DDS)
  --model      a skinned mesh of the base (MESH, hex; without one, its largest) becomes the model of a .glb or
               .gltf rigged to its skeleton (export the part with `swap model --export` to get the rig)
  --stat       a variable of its own values (and, cloned, of its behaviour's defaults) gets VALUE
  --clone-behaviour  a behaviour of its own, its script functions renumbered (else the original's, shared)
  --animation  entry INDEX of its bank plays animation ANIM (hex; an animation of the base's room with the
               same skeleton; INDEX = the entry count adds an entry)
  @X,Y,Z       where its foot stands (default: the base's place)
An enemy template (inactive, hidden or parked out of the world: what retail spawners spawn, an ACT_ actor) is
placed through a spawner (--spawn, the default for a template): the variant is copied into the room as a
template, and a retail spawner group (spawner, spawn marker, weapons, trigger zone) is copied with it, the
spawner pointed at the variant, its marker at @X,Y,Z (needed), facing the trigger:
  --trigger    the trigger zone's centre (default: the room's checkpoint nearest the point); --trigger-size
               its box (default 4,4,4 m)
  --on-load    no trigger zone: the spawner starts when the room loads (its autoStart)
  --no-grid    no navigation grid added at the marker when none covers it at its height
  --bare       copy the template alone (it never appears: for a spawner of your own)
The worlds it needs (its ACT_ world...) are added to the target level's world list unless --no-worlds.
--mod: the mod worked in (default: the project's active mod, left as it is; naming another makes it the active
one; a mod that does not exist is made, but not by a dry run).
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.

       jadestudio-cli character <project> [--mod MOD] --new FILE.glb|FILE.gltf --into ROOM[@X,Y,Z] [--name N]
                                [--play CLIP] [--yaw D] [--behaviour ENEMY] [--dry-run]
       jadestudio-cli character --new-sample FILE.glb

A new character from a rigged model of your own (an armature with any bone names, up to 63 bones, its skinned
mesh, materials and animations: Blender, Mixamo...): its bones, skinned mesh, materials, textures and a bank of
its animations are written as new blocks into ROOM (a game room or a zone's, by pack name or stem), its origin at
X,Y,Z (default: where the game's template scene character stands), one undo step. It runs no behaviour: it plays
one of its clips in a loop from the moment the room loads.
  --play       the clip it plays (its name in the file or its number, from 1; default: the file's first)
  --yaw        turned D degrees about the vertical
  --behaviour  refused: an enemy's behaviour needs the enemy's own skeleton and bank
  --new-sample writes a small rigged model (three bones, two clips) to try it with.
```

## enemy

```
usage: jadestudio-cli enemy <project> [--mod MOD] --enemy KEY [--source ROOM] --at ROOM@X,Y,Z [--at ROOM@X,Y,Z]...
                            [--trigger X,Y,Z [--trigger-size W,D,H] | --on-load] [--no-grid] [--no-worlds]
                            [--name NAME] [--family ID] [--dry-run]
       jadestudio-cli enemy <project> --enemy-families

--mod: the mod worked in (default: the project's active mod, left as it is; naming another makes it the active
one; a mod that does not exist is made, but not by a dry run).
Enemies of the game placed as the game places them: enemy template KEY (an object key, hex: an ACT_ actor, or a
variant made with `character`) of room ROOM (default: the room holding KEY, an ACT_ world first) appears at each
--at point (ROOM: a game room or a zone's, by pack name, stem or key). No copy of the enemy is made: a retail
spawner group (spawner, a spawn marker per point, its weapons, a trigger zone) is copied into the room, the
spawner names the template, the level lists the template's world (in key order, unless --no-worlds), and a
navigation grid is added under each marker no grid covers at its height (unless --no-grid).
  --enemy      each --at takes the --enemy (and --source) before it: several kinds can share a spawner
  --at         where an enemy appears (its feet). The points of one room share one spawner, up to what it holds
               (5 enemies); more points, or another room, get another spawner
  --trigger    the trigger zone's centre (default: the room's checkpoint nearest the first point): the Prince
               walking in starts the spawner; --trigger-size its box (default 4,4,4 m)
  --on-load    no trigger zone: the spawner starts when the room loads
  --name       the name stem of the new objects (default: the first enemy's name)
  --family     the enemy family whose retail spawner group (and weapons) is copied (default: the family of the
               enemies when they are all of one); an --at with no --enemy before it spawns the family's own enemy
  --enemy-families  list the game's enemy families: id, name, enemy, the retail group and its weapons
               (--families: the same)
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## waves

```
usage: jadestudio-cli waves <project> [--mod MOD] --room ROOM --centre X,Y,Z [--local]
                            (--radius R --points N | --point X,Y,Z ...) --wave FAMILY:N[,FAMILY:N...] ...
                            [--pause S] [--rounds N|forever] [--escalate N] [--cap N]
                            [--on-load | --trigger X,Y,Z [--trigger-size W,D,H]] [--name NAME] [--edit] [--dry-run]
                            [--mode waves|continuous [--alive N] [--interval S] [--surge-every K --surge N]
                             [--min-distance M] [--start-delay S] [--no-charge]
                             [--boss brute|thrall --boss-every K | --boss-minutes M [--boss-weight N]] [--recall S]
                             [--tier-every K [--tier-hp P] [--tier-damage P] [--tier-max N]]
                             [--self-heal S [--heal-far M] [--heal-idle S] [--heal-relocate] | --no-self-heal]
                             [--squad FAMILY:N[,FAMILY:N...]]... [--squad-every S]
                             [--max FAMILY:N]... [--chase M] [--ground-weapons N] [--log]
                             [--grid-band M] [--grid-margin N] [--grid-block X,Y,R]...
                             [--spawn near-player|points [--near A,B] [--boss-near A,B] [--off-camera DEG]]]
       jadestudio-cli waves <project> [--mod MOD] --list | --show NAME | --remove NAME [--dry-run]

An arena where enemies keep coming in waves (Warrior Within, The Two Thrones; The Two Thrones has no bosses, chase
or --heal-relocate: its enemies take their target only when they spawn). Each wave is one or more enemy families with a count
(`enemy --enemy-families` lists them); a wave holds at most 12. Each family of a wave gets a spawner copied from its retail
group (with its weapons), started by the arena only; a director (a script zone running a generated script) asks the
wave's spawners for their enemies, waits until all are dead, pauses, and goes on to the next wave, round after round.
  --room       the room (pack name, stem or key; a zone's room too)
  --centre     the arena's centre (on its floor); --local: centre, points and trigger relative to the zone's origin
  --radius/--points  spawn points on a circle round the centre (default 18 m, 8 points); --point adds one
               more each (the field's edges); --points 0 with --point: only those
  --wave       a wave, in order: pirate:4 or disciple:3,initiate:2 (The Two Thrones: human-garde:3,hunter:2;
               repeat for each wave)
  --pause      seconds after a wave's last enemy dies before the next (and before the first; default 6)
  --rounds     how many times the list of waves runs (default forever)
  --escalate   each later round adds N enemies to every wave, up to --cap (default 12) a wave
  --on-load    starts when the level loads (default); --trigger: when the Prince enters a box there
               (--trigger-size, default 6,6,4 m); once started it goes on
  --mode       waves (default) or continuous: N enemies kept alive (--alive, default 12, at most 14 with a surge:
               the fight manager holds 15 fighters with the Prince), a replacement at most every --interval S
               (default 1.5; twice as fast while fewer than half are up), the families taken in the waves' order
               (each count a share); every --surge-every K kills --surge N more at once; each comes from a free
               spawn point far from the Prince (never nearer than --min-distance, default 20 m, while another is free)
  --charge     the enemies run for the Prince as they appear, wherever he is (default; --no-charge: they look
               for him only near them)
  --boss       continuous: a boss that comes now and then: brute (thrall: the Brute in another look; one of
               the two; the Sand
               Griffin, Mahasti and Kaileena are placed once with Create > Boss arena); --boss-every K kills
               and/or --boss-minutes M; while one lives --boss-weight N fewer of the others (default 0)
  --spawn      continuous: near-player (default): each enemy appears --near A,B m from the Prince (default
               14,24; bosses --boss-near, default 20,28) on open walkable floor with a path to him, more than
               --off-camera DEG (default 65) off the camera's direction; the spawn points are the fallback.
               points: they come from the spawn points (furthest from the Prince)
  --recall S   continuous: when nobody dies for S seconds (default 0: never; a called-back enemy comes back unarmed), the spawner whose enemies
               appeared furthest from the Prince calls them back and they come again near him
  --tier-every K  continuous: escalation tiers: every K kills the tier rises (up to --tier-max, default 10);
               enemies spawned from then on, bosses too, get --tier-hp % (default 25) more hit points (their
               stun thresholds with them) and --tier-damage % (default 15) more damage a tier
  --self-heal S  continuous: an enemy its spawner holds that is dead but never let go, out of the fight (no
               fight-manager place), more than --heal-far M (default 40) from the Prince, or more than 2 m off the
               arena floor for S seconds in a row (default 20) is closed (the game's deactivation: it dissolves)
               and another comes; the dying do not count as alive. --heal-idle S (default 60, 0: never): when
               nobody dies for S seconds, the enemy furthest from the Prince is closed. --no-self-heal: off
  --heal-relocate  with near-player spawning: a straggler is not closed but moved to a free grid point near the
               Prince out of the camera's view and ordered to him (nothing dissolves)
  --squad      continuous: a squad, families kept out of the rotation (thief-ground:3; repeat for each squad).
               One squad at a time, in turn, --squad-every S seconds (default 60) after the start and again that
               long after the last squad is gone; its enemies take the next free places, the rotation fills the rest
  --max        continuous: FAMILY:N, at most N of that family alive at once, as the boss too (repeat)
  --chase      continuous, with the self-heal and the charge: once a second every enemy further than M metres
               from the Prince is ordered to him again, so they follow when he runs (default 0: off)
  --log        the director writes its spawns, self-heal and a census of the living enemies (every 15 s) to
               the game's log ([game] script_debug_log), for testing; without it the script has no log lines
  --ground-weapons  continuous: at most N dropped weapons on the ground (1-16; default 0: no limit). Each
               dead enemy drops its weapon, and the game removes it only after 30 s with the Prince 10 m or more
               away; beyond N the oldest one goes at once (each weapon on the ground costs physics and script)
  --grid-band  the arena grid leaves out floors more than M m off the arena floor (default 1.5; lower it on a
               plain with sloping edges: enemies move at the grid's one height and walk inside a slope)
  --grid-margin  more samples blocked beside obstacles (default 0; 1-2 keep big enemies out of gaps they
               cannot pass, where they walk in place)
  --grid-block a disc X,Y,R the arena's grid blocks (repeat; --local applies): thin obstacles such as a fight
               pole's trunk block no grid sample of their own, and big enemies walk into them
  --start-delay  continuous: seconds after the level's intro before the first enemies (default 2). Nothing
               spawns while a cut-scene holds the game, in either mode
  --name       the arena's name (default Waves); --edit makes the arena of that name again with these settings
               (its earlier objects leave the room in the same step)
A navigation grid at the arena floor's height, bounded to the arena, is added when none covers the centre or the one
there lies more than 0.5 m off the floor; the level's list gets the families' worlds.
  --list       the mod's wave arenas; --show NAME one of them; --remove NAME takes its objects out
--center is the same as --centre. --dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or
failure, 2 refused.
```

## results

```
usage: jadestudio-cli results <project> [--mod MOD] --arena NAME [--stats kills,bosses,tier,time,streak]
                              [--no-death] [--cutscene NAME] [--title-death TEXT] [--title-end TEXT]
                              [--retry TEXT] [--menu TEXT] [--hint TEXT] [--log] [--replace] [--dry-run]
       jadestudio-cli results <project> [--mod MOD] --list
       jadestudio-cli results <project> [--mod MOD] --remove NAME [--dry-run]

A results screen for the endless-waves arena NAME (Warrior Within): when the Prince dies (instead of the Game
Over page), or after the cutscene NAME of the arena's room that ends at the main menu, the screen goes black and
shows the run's numbers, then two choices: retry (the checkpoint again, the numbers start over) and the main menu.
Up / down (or the stick) chooses, jump confirms. One undo step: a text object drawn on the screen and a script zone
that counts the run.
  --stats      the numbers shown, in this order: kills (enemies killed), bosses (bosses killed, arenas with
               bosses), tier (highest tier, arenas with tiers), time (hours, minutes and seconds from the first
               playable moment after the load; cut-scenes and the pause menu do not count), streak (most kills
               in a row without losing life). Default: all five
  --no-death   the Prince's death keeps the game's Game Over page (then --cutscene is needed)
  --cutscene   a cutscene made with "back to the main menu" afterwards: the results come instead
  --title-death, --title-end   the title after a death / after the cutscene
  --retry, --menu, --hint       the two buttons' words, and a line under them (default: none)
  --log                         the run's start, end and choice written to the game's log (for testing)
  --replace    the arena has a results screen: make it again (after the arena or the cutscene was made again)
  --list       the mod's results screens (and whether one no longer matches its arena or cutscene)
  --remove     the arena's results screen leaves its room (one undo step)
In the Studio: Endless waves > this mod's arenas > Results screen.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## boss-bar

```
usage: jadestudio-cli boss-bar <project> [--mod MOD] --room ROOM --object KEY [--max-hp N] [--hp-variable NAME] [--dry-run]
       jadestudio-cli boss-bar <project> [--mod MOD] --room ROOM --object KEY --remove [--dry-run]
       jadestudio-cli boss-bar <project> [--mod MOD] --room ROOM --object KEY --show
       jadestudio-cli boss-bar <project> [--mod MOD] --list

The game's own boss health bar (the one Mahasti and the Vizier have) over the character KEY of ROOM, while it
lives: its frame, its bar sized by HP / max HP and the flash on every hit. The Two Thrones and Warrior Within;
The Sands of Time has no boss bar and is refused. One undo step:
  - the character's behaviour gets a variable bossBar, set to 1 on this character only;
  - each main() of the behaviour takes HUD slot 1 while bossBar is set and the slot is free (SetPlayerSlot(1));
  - the behaviour's own HudDeactivate() / HudActivate() calls are skipped while bossBar is set (the HUD stays on);
  - the manager (T2T Actors_Manager, WW Combat_Manager) gets branches for the behaviour where it gives no HP
    or max HP, in every room that holds a copy of its script, all copies alike.
  --max-hp N         the character's max HP (needed when the manager gives none; shared by every character of the
                     behaviour). With --hp-variable the character's HP variable is set to N, so it starts full
  --hp-variable NAME the behaviour's HP variable (the one its scripts lower when it is hit): read by the manager
                     when it gives no HP for the behaviour
  --remove           the bar taken off the character; when no other character of the behaviour keeps one, the
                     lines the Studio added leave its scripts and the manager
  --show             whether the character has a bar and what the manager answers for it
  --list             the behaviours the manager passes queries on to (their characters can have a bar), and
                     whether it gives their HP and max HP (no mod needed)
Only characters the manager passes queries on to can have a bar (enemies and bosses the Prince fights); T2T's
Brute never has one (GameInterface leaves it out). The level check lists characters that take the bar without
the manager's HP or max HP.
In the Studio: select the character in the level, Inspector > Behaviour > Boss health bar.
Exit codes: 0 written (or planned, or shown), 1 usage or failure, 2 refused.
```

## crowd

```
usage: jadestudio-cli crowd <project> [--mod MOD] --room ROOM
                            (--ring X,Y,Z --inner R --outer R | --box X0,Y0,X1,Y1 | --line X,Y;X,Y... [--width W])
                            [--local] [--count N] [--groups KIND,...] [--keep-clear BOX]... [--keep-path X,Y;X,Y...]...
                            [--path-width W] [--spacing M] [--falloff 0..1] [--max-slope M] [--no-sounds] [--seed N]
                            [--sounds near|none|all] [--sounds-level 0..1]
                            [--name NAME] [--edit] [--dry-run]
       jadestudio-cli crowd <project> [--mod MOD] --list | --show NAME | --weapons NAME | --remove NAME [--dry-run]
       jadestudio-cli crowd [<project>] --groups

A battle crowd: groups of two fighters, copied into the area. Warrior Within: a soldier of the Prince's crew
fighting a pirate, the ship fights of the game's opening (010_Deck). The Two Thrones: a Babylonian soldier fighting
a guard, the fights of its opening (100_Quai). They only animate: they take no place in the game's fight managers,
the Prince cannot lock on to them and walks through them. Warrior Within's duels each start at their own point of
the loop; every group is turned at random. Warrior Within: their own fight sounds play from them, the banks go in
the level's set (--sounds below). The Two Thrones: the sounds their animations play stay as the game has them.
  --room       the room (pack name, stem or key; a zone's room too)
  --ring       the area: a ring round X,Y,Z from --inner to --outer metres (default 20..45), most crowded at its
               inner edge (--falloff 0: even; 1: most; default 0.5)
  --box        or a box (X0,Y0,X1,Y1); --line: or a band along a path (--width, default 10 m)
  --local      every point and box relative to the room's zone origin
  --count      groups (two fighters each; default 24, at most 64)
  --groups     the kinds used (default all; `crowd --groups` lists them)
  --keep-clear a box kept free: X0,Y0,X1,Y1 (any height) or X0,Y0,Z0,X1,Y1,Z1 (repeat)
  --keep-path  a path kept free (X,Y;X,Y;...; repeat), --path-width wide (default 6 m)
  --spacing    metres between groups at least (default 4.5); --max-slope: the height a group's floor may vary
               across it (default 0.3 m). Groups stand only on flat, walkable floor with room round them.
  --no-sounds  the level's bank set is left as it is (the groups are silent without their banks)
  --sounds     how much the groups are heard of their own: near (default) a nearby clash now and then: one loop in 4
               plays one of 13 of the game's clash samples (never the same twice in a row), -7 dB at 7 m, -14 dB at
               15 m, silent past 30 m; the kinds whose clips are silent (long and short duels) get an emitter each
               playing such clashes as often; none: their sound keys taken out; all: every loop clashes, as retail
               wrote it
  --sounds-level  near: the clashes' own level, 0..1 (default 0.6, about -4.4 dB)
  --name       the crowd's name (default Crowd); --edit makes the crowd of that name again with these settings
               (no area given: its recorded settings, only --sounds / --no-sounds changed)
               (its earlier objects leave the room in the same step)
  --list       the mod's crowds; --show NAME one of them; --weapons NAME each fighter's sword (exit 2: one fights
               empty-handed); --remove NAME takes its objects out
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## boss-fight

```
usage: jadestudio-cli boss-fight <project> [--mod MOD] --list
       jadestudio-cli boss-fight <project> [--mod MOD] --name NAME --room ROOM (--family ID --at X,Y,Z | --spawner KEY)
                           [--start X,Y,Z@METRES] [--health PERCENT] [--on-start ACTION]... [--phase PERCENT ACTION]...
                           [--on-beaten ACTION]... [--no-start] [--dry-run]
       jadestudio-cli boss-fight <project> [--mod MOD] --remove NAME

One strong enemy and what happens as the fight starts, as its health falls and when it is beaten. A name that exists
already: that fight is made again as given (its boss stays when family and place are the same).
  --family    the boss is one enemy of this family (as `spawn --list` names them), standing at --at
  --spawner   the boss is what this spawner of the room spawns (a boss arena's, one with your own character)
  --start     where and how near the Prince starts it (default: 8 m round the boss)
  --no-start  the fight does not start the spawner (the level does)
  --health    of what the enemy has by itself (300: three times as much; default 300 for a family, 100 for a spawner)
  --on-start, --on-beaten, --phase PERCENT   ACTION as `rule --do` takes it; they repeat, in order
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## rule

```
usage: jadestudio-cli rule <project> [--mod MOD] --list
       jadestudio-cli rule <project> [--mod MOD] --name NAME --room ROOM --at X,Y,Z --when WHEN --do ACTION... [--every-time]
                           [--dry-run] [--print]
       jadestudio-cli rule <project> [--mod MOD] --remove NAME

When something happens in a level, something is done; no code is written. A name that exists already: that rule is changed.
  --at     where the rule's script zone stands (world metres); it runs wherever the Prince is
  --when   start:SECONDS              that long after the level starts
           near:X,Y,Z@METRES          the Prince comes that near to a point
           near:KEY@METRES            ... to an object
           beaten:KEY                 a spawner's enemies came and none is left
           health:KEY@PERCENT         the health of a spawner's enemies (or of a placed enemy) falls under that
  --do     event:KEY[:CODE][+SECONDS] an event to an object (110 starts it, 111 stops it; 110 when not given)
           enemies:KEY:N[+SECONDS]    N enemies of a spawner (Warrior Within, The Two Thrones)
           health:KEY:PERCENT[+SECONDS]  that much of their health to a spawner's enemies (200: twice), once they came
           sound:EVENT[+SECONDS]      a sound event
           move:X,Y,Z[+SECONDS]       the Prince moved there
           +SECONDS: after the action before it; --do repeats, in order
  --every-time  it does it again each time (else once while the level is loaded)
  --print  the script it makes
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## level-script

```
usage: jadestudio-cli level-script <project> [--mod MOD] --room ROOM --at X,Y,Z --name NAME --file SCRIPT.txt
                                   [--edit NAME|ZONEKEY] [--dry-run]
       jadestudio-cli level-script <project> [--mod MOD] --list [--show NAME|ZONEKEY]
       jadestudio-cli level-script <project> [--mod MOD] --remove NAME|ZONEKEY [--dry-run]

A script of the mod's own that runs every frame from the level's load, wherever the Prince is: a script zone
named NAME standing at X,Y,Z (world metres) of ROOM, with a behaviour of its own (a clone: nothing else
runs it) and a new script file from SCRIPT.txt (the script language of the Script editor: a void main(),
object_ref(0xKEY) names objects, PlayerHandle(0) the Prince, ErrorLog("text") writes to the game's log).
Its values: stepTrack = the script, requireZone 0, triggered 1. One undo step. The mod records its level
scripts (levelscripts.json) so they can be listed, edited and removed.
  --edit      a level script made before (its name, or any script zone's key): only a new script is written and
              named (an edit); --room is needed for a zone the mod has not recorded
  --list      the mod's level scripts (name, zone, room, point); --show prints one's script text
  --remove    the script zone leaves its room's object list and its record goes (one undo step)
In the Studio: Level setup > Level scripts.
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## culling

```
usage: jadestudio-cli culling <project> [--mod MOD] --room ROOM [--name NAME] [--no-crowds] [--objects PATTERN]...
                              [--near M] [--far M] [--margin F] [--interval S] [--cluster M] [--dry-run]
       jadestudio-cli culling <project> [--mod MOD] --list | --show NAME | --remove NAME [--dry-run]

Activity culling: the level's busy decorations put to sleep while they are far from the camera or off screen,
and woken before they come into view. Asleep, an object runs no script, animation, controller or particle
effect (the game's own sleep flag); it keeps its last pose and is still drawn where seen. A director (a script zone running from the level's load)
looks every --interval seconds at each group: awake within --near metres of the camera, asleep past --far, and
in between awake while the group is on screen. A group wakes and sleeps as one.
  --room       the room (pack name, stem or key; a zone's room too)
  --name       the culling's name (default BF_Culling); making one of a name the mod has replaces it
  --no-crowds  leave the room's battle crowds awake (by default each crowd group is a group)
  --objects    objects by name, * and ? wildcards, case-insensitive (repeat), e.g. "BF_Fire_*"; those within
               --cluster metres of each other (default 4) are one group
  --near       always awake within this many metres of the camera, to the group's edge (default 25)
  --far        always asleep past this (default 80)
  --margin     how far off screen a group still counts as seen, as a share of the screen's size on each side
               (default 0.35; raise it for VR's wider view and quick head turns)
  --interval   seconds between looks (default 0.25)
  --list       the mod's cullings; --show NAME one of them with its groups; --remove NAME takes its director out
               (everything stays awake)
Objects that start hidden or inactive are left alone. The level check reports a culling naming objects that
left the room (Fix makes it again).
```

## perf

```
usage: jadestudio-cli perf <project> [--mod MOD] --level NAME [--fix [--dry-run]]
       jadestudio-cli perf <project> [--mod MOD] --all-levels

Performance: what the level makes the game do every simulation step (60 a second) and every frame, counted
from its data as the mod has it: objects loaded per world (every object of every world is walked by ~15
passes each step, active or not), the rooms' objects by kind, particle effects (live particles at most),
lights switched on, drawn triangles, collision meshes, textures, byte-for-byte duplicate assets, objects that
start hidden and inactive, and at run time the wave arenas' enemies alive at once (each a clone of its
template hierarchy) and battle crowds. Warnings where the level asks more than the game's busiest levels (the
same rows `level --check` and the Problems panel show, kind "performance: ...").
  --level       the level (a name or key)
  --fix         apply the rows' automatic fixes (unused enemy worlds out of the level's list), one undo step each
  --dry-run     with --fix: say what it would do, write nothing
  --all-levels  one line per level of the game (objects, particles, lights, triangles, collision, textures): the
                figures the warnings compare with
Exit codes: 0 done (no warning), 1 usage or failure, 3 warnings.
```

## navigation

```
usage: jadestudio-cli navigation <project> [--mod MOD] --room ROOM [--list]
                                 [--generate [--seed X,Y,Z]... [--new-grid | --replace KEY] [--drop-ring]
                                  [--box X0,Y0,X1,Y1 | --radius R] [--band M]] [--remove KEY]
                                 [--link] [--network [--at X,Y,Z] [--shape loop|chain|both-ways] [--stops N]
                                  [--spacing M] [--radius M] [--grid KEY]] [--dry-run]
                                 [--network --points "X,Y,Z;X,Y,Z;..." [--edges "0>1,1>2,..."] [--name STEM]]
                                 [--enemies] [--name-root SPAWNER [--node KEY] [--slot N]] [--move-node KEY --to X,Y,Z]

--mod: the mod worked in (default: the project's active mod, left as it is; naming another makes it the active
one; a mod that does not exist is made, but not by a listing or a dry run).
The enemy navigation grids of room ROOM (a pack name, its stem or its key; a zone's room too):
  --list       its grids (extent, height, walkable samples) and whether a grid covers each checkpoint,
               spawn marker and enemy at its height
  --generate   a grid made from the room's collision, flooded from the --seed points (default: its
               checkpoints, enemies and spawners):
                 (default)       replaces the room's first grid (a room without one gets one)
                 --replace KEY   replaces grid KEY
                 --new-grid      adds a grid next to the others for each seed no grid covers at its height
                                 (without --seed: for every checkpoint, spawn marker and enemy no grid covers;
                                 several on one floor share one grid). Where grids overlap the engine takes
                                 the one nearest in height: one grid per floor level, as retail rooms have.
                 --drop-ring     The Two Thrones: where the floor ends in a drop, a band of code 4 (enemies cross it only
                                 when their search allows drops), as retail's rooftop rooms (510_RoofPart, 410_FireAlley)
                 --box / --radius  a bounded grid: the flood stops at the box (world X0,Y0 to X1,Y1) or within R m
                                 of the first --seed (its rim blocked); floors more than --band m (default 1.5)
                                 above or below the first seed's floor are not walkable in it, so the grid's
                                 height is the seed's floor (on an open zone the flood would climb every hill
                                 and the grid's single height come out above the plain the enemies walk)
  --link       joins the room's grids at different heights where one's floor ends in a drop over another's within
               3 m: code 2 on the lower grid, code 4 on the upper (the engine's grid connections, searches with flag 4)
  --remove KEY takes grid KEY out (its list record, the grid and its cells)
  --network    a patrol network (route) generated on the room's grid: plain network nodes on walkable
               floor, edges only where the line between two nodes stays on walkable floor (corners become nodes),
               the network added to the room's network list; one undo step. --at: where it starts (its root;
               default the widest open spot); --shape: loop (SoT / T2T default), chain, both-ways (WW default: a
               chain walked both ways); --stops (4), --spacing (6: metres apart along the floor), --radius (10 m
               from the start); --grid: the grid walked (default: the one at the start). An enemy walks it once
               its values name the root (WW / T2T destTable; SoT hash_99E6CCB9 or the network).
               --points: a drawn network instead, its nodes where given (world metres, the first the root;
               no grid needed): --edges FROM>TO (A-B both ways) by point index (0 first), default the points in
               order by --shape (loop: the last back to the first). A node with two edges out is a fork (the
               Dahaka's chase manager follows the branch the Prince is on), two in a join. --name: node names
               STEM_WP01.gao... (default the room's next patrol name). --edge-mask N: every edge's routing
               mask (builtin NavEdgeFlags): 1 for a Dahaka chase net (he runs node to node), 2 leap arcs, 0 default.
  --enemies    the room's networks and spawners, and what each slot of a spawner's destination list names
  --name-root SPAWNER  writes a network's root into the spawner's destination list (WW / T2T destTable, SoT
               hash_99E6CCB9), slot --slot (0): the enemy of that slot appears on the root and patrols the network
               (every copy of its values, one undo step). --node: the network (its key, its root or any node;
               default the room's last network): its root is written.
  --move-node KEY --to X,Y,Z  moves a network node (one undo step, its object-json view); edges that leave walkable
               floor at the new place are named (the level view's Move nodes drags them)
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## level

```
usage: jadestudio-cli level <project> [--mod MOD] --level NAME --worlds [--add NAME|KEY]... [--remove NAME|KEY]...
                           [--add-kits] [--dry-run]
       jadestudio-cli level <project> [--mod MOD] --level NAME --check [--fix [--fix-kind KIND] [--dry-run]] [--all-objects]
       jadestudio-cli level <project> [--mod MOD] --level NAME --variants [--add-variant KEY]... [--remove-variant KEY]... [--dry-run]
       jadestudio-cli level <project> [--mod MOD] --order [edits] | --special-load [--name NAME]   (level --order --help)
       jadestudio-cli level <project> [--mod MOD] --level NAME --loadout [--show | --clear | [--powers all|none|0-9|NAME,...]
                           [--tanks max|N|keep] [--life max|N] [--sword NAME|keep] [--secondary NAME|none] [--dagger yes|no]
                           [--no-fill] [--keep-shape] [--sword-combos 0-4|all|keep] [--sword-tier 0-5|all|keep]] [--dry-run]
  --sword-combos: (Warrior Within) the start sword's combo level in the Prince's sword table (the combo chain
                allows every combo above 3; the Eagle Sword has 3, the Water Sword 4): all = 4
  --sword-tier: (Warrior Within) the start sword's tier (5 = the Water Sword's; unlocks one more move)
                Looks, damage and reach stay the sword's.
  --keep-shape: (Warrior Within) keep the shape a checkpoint load gives him; by default a Sand Wraith start is
                swapped to the Prince (a checkpoint load picks the shape by the level's place in the story)

--worlds: the worlds the level loads (its WOLInfo row, or its directory pack), in load order, the primary
  (its main room) last; technical worlds and move kits marked; the kits its rooms need. --add / --remove
  change the list (a world's pack name such as Prince_ActKitBeam, a kit name such as SwingPole, or a key);
  --add-kits adds the kits it needs. Edits need --mod (made active; created when missing).
--check: the level checks (missing kits, no bank set, shared collision, variables naming objects the level
  never loads, enemy templates placed directly, enemies without navigation, WW traps nothing activates).
  --fix applies every automatic fix (one undo step each) and checks again; with --dry-run it says what each
  fix would do and writes nothing; --fix-kind fixes only the problems of that kind (as the check prints it in
  brackets, e.g. "room load order": a room whose load runs to the end of its file gets its blocks put where
  the game reads them). The performance rows ("performance: ...", Core/PerfCheck.h) are fixed only when
  --fix-kind names one ("performance" names them all). --all-objects looks at every
  object, not only those the mod adds or changes.
--loadout (all three games): what the Prince starts the level with (a JS_PlayerStart object in its main room).
  --show prints it; --clear makes it do nothing. Otherwise it is set: values not given keep the level's current
  ones, or (a level without one) all powers, max tanks, max life and the Water Sword. --powers: the ladder level
  (all = 9) or power names (recall, eye-of-the-storm, wind-of-sand, ravages, cyclone-of-sand, breath-of-fate; the
  ladder brings the lower ones along). --tanks: what the powers give, or max (6). --sword: water_sword, lion_sword,
  ... (0-7) or keep. --secondary: axe_01, sword_45... or none. Edits need --mod.
  The Sands of Time: --dagger yes|no (give the Dagger of Time), --powers 0-10 power tanks (at most --tanks),
  --tanks 4-10 or keep, --life 0-10 (+15 each), --sword prince_sword, mighty_warrior, avenging_warrior,
  enlightened_warrior (0-3) or keep; no secondary. Default: dagger, 10 tanks, 10 power tanks, max life, sword 3.
  The Two Thrones: --powers 0-4 or names (recall, eye-of-the-storm, wind-of-sand, breath-of-fate), --tanks 3-6
  or keep, --life 0-6, --sword prince_sword02, dagger_of_time, kings_sword (0-2) or keep (the primary weapon),
  --secondary kings_sword, axe_rack_15, ... or none. Default: all powers, 6 tanks, max life, the Dagger of Time.
--variants: the level's story-variant worlds (0xEE keys: a room variant loaded only while the story's
  condition has its value) and every variant world of the game; --add-variant / --remove-variant KEY change
  the list (one undo step). The Sands of Time and The Two Thrones have none (said so).
Without --mod the workspace's active mod is used as it is; reading (no --add, --remove, --add-kits, --fix)
writes nothing into the project.
--dry-run: plan and print only, nothing written.
Exit codes: 0 done (check: no error), 1 usage or failure, 2 refused, 3 the check found errors.
```

### jadestudio-cli level --order --help

```
usage: jadestudio-cli level <project> --order [--mod MOD]
       jadestudio-cli level <project> --mod MOD --order --insert NAME --key HEX [--at N] [--dry-run]
       jadestudio-cli level <project> --mod MOD --order --remove ROW | --move ROW --to N | --rename ROW --name NAME
                                                | --current ROW [--dry-run]
       jadestudio-cli level <project> --special-load [--mod MOD] [--name NAME]

--order: the level timeline (TimeLine.bin, 090002CC): the story order of the levels, a row {key, name} each
         (Warrior Within: the keys are the levels' TEC_StoryGate objects; its scripts ask the timeline for a
         level's place). ROW is a row's name, key or number. The current row (*) follows its level. One undo
         step each, in the mod. The Two Thrones stores an empty timeline; Sands of Time has none.
--special-load: openjade's Special Load list in its order (the game's own entries, then every level of the
         archive and the mod by name; The Two Thrones keeps its own entries first). --name: where a level of
         that name stands (a zone's place is its name: rename the zone to move it). Read only. Special Load in the
         other commands: `ui --special-load` renames or hides an entry, `menus --special-load` adds one of the mod.
```

## traversal

```
usage: jadestudio-cli traversal <project> [--mod MOD] --room ROOM [--all] [--verbose] [--list] [--invisible]
       jadestudio-cli traversal <project> [--mod MOD] --room ROOM --jump X,Y,Z@DX,DY [--wallrun | --walljump | --climbdown]
       jadestudio-cli traversal <project> [--mod MOD] --room ROOM --object KEY
                           [--surface auto|floor|ledge|nograb|wall|wallrun|column|pole|beam|fightpole] [--grab on|off]
                           [--run on|off] [--dry-run]
       jadestudio-cli traversal <project> [--mod MOD] --room ROOM --object KEY --fight-pole [--height H] [--radius R]
       jadestudio-cli traversal <project> [--mod MOD] --room ROOM --in X0,Y0,Z0,X1,Y1,Z1   what he can stand on or hang
                           from inside that box
                           [--dry-run]
       jadestudio-cli traversal <project> [--mod MOD] --room ROOM --object KEY --top
The Prince's own move queries (each game's own scripts, ported per game: the running jump, the wall run, the
in-air catch, the beam's end, the wall jump and climbing down) on
the room as the mod has it:
  (no switch) the Traversal check of the objects the mod adds (--all: every object): every border over a
              drop with a floor across is jumped at from 1 m before it; a border without a take-off edge
              (he rolls off it), a gap longer than the 6.5 m jump, a higher far side without a grab edge, a
              column without the catch material, events the scripts never see, walls 3 m apart or less
              where a wall jump stops (a wall that does not hold him). --verbose lists what works too:
              jumps, chimneys (back-and-forth wall jumps), borders he climbs down from.
  --jump      the jump button while running at X,Y,Z (his feet) toward DX,DY: what he does and why;
              with --wallrun the wall-run button instead; --walljump: in a jump at X,Y,Z toward DX,DY he meets
              a wall: does it hold him, and where the kick off it goes; --climbdown: walking over a grab edge
              at X,Y,Z toward DX,DY (TryVault): does he lower himself to hang from it.
  --object    an object's surface (what its collision says); --surface (with --grab / --run) writes its
              collision again for that surface (the game's objects and the mod's alike), one undo step.
  --fight-pole  make the object a fight pole (= --surface fightpole): in a fight, the primary or secondary
              attack with the stick toward it swings the Prince round it, kicking the enemies near. Its
              collision gets the pole's line up the trunk's axis (found 0.9 m above its foot, where the
              attack meets it) and the catch material; --height H: the line's height (default 2 m, as the
              game's fight poles); --radius R: the trunk below H becomes a straight 6-sided prism of radius R
              (the game's: 0.2 m), so the grip and the swing fit any trunk. The check then tells from how
              many sides the attack grips it.
  --top       the object as a structure to climb: the floors of its collision he can stand on (the
              highest is its top), the grab edges on it and near it, and the way up from the ground with
              the moves above (the jump up to a ledge 2.5 to 3.2 m above his feet, the run up a wall to a
              ledge, walking between floors); also the trigger box a cutscene's --trigger-on puts there.
Exit codes: 0 done (the check found nothing or only information), 1 usage or failure, 2 refused,
3 the check found warnings (--top: no way up found).
```

## cameras

```
usage: jadestudio-cli cameras <project> [--mod MOD] (--level NAME | --room ROOM [--room ROOM]...) [--filter TEXT]
       jadestudio-cli cameras <project> [--mod MOD] --room ROOM --copy KEY --into ROOM[@X,Y,Z] [--yaw D] [--dry-run]
The retail alternate cameras (CAMALT): the views a game camera switches to with the camera button (its
alternateCamera; T2T alternateCameras), and the cameras named *CAMALT*:
  (list)   every alternate camera of the level's rooms (its technical worlds left out) or of the rooms named:
           key, room, name, where it stands and looks, its look target and the cameras naming it. --filter keeps
           those whose name holds TEXT.
  --copy   copies the alternate camera KEY of --room (with its look target) into the mod's room --into, under new
           keys, where retail has it or at X,Y,Z turned --yaw degrees; one undo step. Name the copy in a camera's
           alternateCamera (Variables editor) to use it.
Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## copy

```
usage: jadestudio-cli copy <project> [--mod MOD] --from ROOM --objects KEY[,KEY...] --into ROOM[@X,Y,Z]
                           [--unique] [--links bring|clear|keep] [--also KEY[,KEY...]] [--clone-behaviour never|always]
                           [--lighting room|source] [--no-worlds] [--dry-run]

Copies objects KEY (hex) of room --from into room --into (a pack name, its stem or key; a zone's room too),
with everything they need, into the workspace's active mod, as one undo step:
  --mod      another mod (created when missing): it becomes the workspace's active mod. Without it, or with
             the active mod's name, nothing outside the mod is written
  --unique   new keys for the objects, their behaviour instances and children (needed for a second copy in
             one room; the game keeps saved state per object key)
  --links    objects their own variables name (a spike tile's button, the button's tiles, a spawner's
             markers): bring (default: copied too, the values naming the copies), clear (the values become
             0) or keep (the values stay: the game takes an object that is not loaded for a live one)
  --also     objects of --from copied with them (objects that name them: a trigger that starts a spawner)
  --clone-behaviour  always: the copy gets a behaviour of its own; never: shared ids (default: when re-keyed)
  --lighting room: the copies use the target room's own ambient light and fog (default when it has a pair);
             source: they keep the source room's lights (brought when the room lacks them, never moved)
  --no-worlds  the worlds their values name (an enemy's ACT_ world) are only noted, not added to the target
             level's world list (default: added with the copy, in its undo step)
  @X,Y,Z     the foot of the chosen objects stands there (linked objects keep their places around them)
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## import-from

```
usage: jadestudio-cli import-from <target-project> --source <other-project> --object KEY [--room SOURCE_ROOM]
                          --into ROOM@X,Y,Z [--yaw DEGREES] [--scale S] [--keep-colors] [--ambient R,G,B]
                          [--collision source|mesh|box|none] [--name NAME] [--mod MOD] [--dry-run]
       jadestudio-cli import-from <target-project> --source <other-project> --list-props [--search Q] [--count N]
       jadestudio-cli import-from <target-project> --source <other-project> --texture KEY|ID [--as-material NAME]
                          [--apply OBJECT --into ROOM [--slot N] [--auto-uv M] [--subdivide M]] [--png FILE] [--mod MOD]
       jadestudio-cli import-from <target-project> --source <other-project> --list-surfaces | --survey-materials [--count N]

Brings assets of another Prince of Persia game (Sands of Time, Warrior Within, The Two Thrones: any of the
six directions) into the target project's active mod. The source project is only read, never written.
  --object       a static object of the source (a mesh, its materials' textures and its collision; no
                 animation, behaviour or skin): imported into ROOM (target pack name, stem or key; a zone's
                 room too) with its origin at X,Y,Z, turned --yaw degrees about the vertical, scaled by --scale,
                 as one undo step. --keep-colors keeps its baked vertex colours (else the quick ambient;
                 Light the room bakes it for its new room either way). --collision: its own (default), from
                 its mesh, a box, or none. --room picks the source room when the key is in several.
  --list-props   the source's static props, one per mesh, the most placed first, with sizes (cached in the
                 target's jadestudio/cache/other-games/).
  --texture      a surface of the source: a material or texture key, or a curated id (--list-surfaces).
                 --as-material NAME names it in the mod: import-geometry --material NODE=NAME and Apply
                 game material then take NAME (as they take sot:KEY / ww:KEY / t2t:KEY directly).
                 --apply OBJECT puts it on a static object of ROOM (Apply game material, one undo step).
                 --png FILE writes the decoded texture.
  --survey-materials  the source's plain materials by the area of static rooms they cover.
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## blender

```
usage: jadestudio-cli blender <project> --status [--session ID]
       jadestudio-cli blender <project> [--mod MOD] --start --key MESH [--room ROOM] [--launch] [--blender EXE]
       jadestudio-cli blender <project> [--mod MOD] --push [--session ID]
       jadestudio-cli blender <project> [--mod MOD] --pull [--session ID] [--send N] [--dry-run]
       jadestudio-cli blender <project> --stop [--session ID] [--close-blender] [--remove]

Edit in Blender's live session, as the Studio's Blender panel runs it: the session folder under
<project>/jadestudio/blender/ (model.glb, the slots' textures, session.json) that Blender opens with the add-on
in tools/jadestudio/blender (loaded from there, not installed), and the sends Blender writes back into it
(Send to Jade Studio). A session started here shows in the Studio's Blender panel and the other way round.
  --status   every session (or one): its model, the newest send, what is in the mod, whether its Blender runs
  --start    writes a new session for mesh MESH (a key with a mesh-glb view; --room picks the view of one room)
             and, with --launch, starts Blender on it (--blender EXE, else JADESTUDIO_BLENDER, else the newest
             installed Blender); earlier sends of that mesh's session are dropped
  --push     writes the session's model and textures again from the mesh as the mod has it now, keeping its
             sends (the panel's Write again); Blender: open the session again, or Reload textures
  --pull     takes a send into the mod (the newest, or --send N) as one undo step: the .glb imported through
             mesh-glb as the cook will (material slots by their slot_<n> names), recorded in studio.json
  --stop     ends the session: --close-blender closes the Blender started for it (its unsaved work is lost:
             send first), --remove deletes the session folder
  --session  a session's folder name (or its start); default: the newest
Exit codes: 0 done (or listed / planned), 1 usage or failure, 2 refused.
```

## swap

```
usage: jadestudio-cli swap <project> [--mod MOD] texture|model|animation --key KEY (--file FILE | --export FILE)
                          [--room ROOM] [--match-size] [--keep-palette] [--no-full-mips] [--materials slots|new|NAME=slot:N|NAME=new|NAME=mat:KEY,...] [--dry-run]
                          [--no-textures] [--allow-over-65k]
       jadestudio-cli swap <project> whole ...: a whole character or object in one file (swap <project> whole --help)
(also: jadestudio-cli replace ...: the same command)
Replace a texture (PNG, TGA, BMP, JPEG, DDS; any size, DXT sides round up to multiples of 4; --match-size
resizes it to the texture's size), a model or an animation (a .glb, or a .gltf with its files) as the wizards do:
converted into the asset's view as the cook will import it (the plan lists what the import leaves out: an
animation's scale, nodes that are not bones; a model's checks as the Replace a model task shows them: the game's limits,
the rig against the skeleton, the size; an error refuses), checked, written into the mod (one undo
step): every room holding it, converted
once; --room only that room's copy. A paletted texture becomes 32-bit when its palette cannot hold the new
colours; --keep-palette keeps the palette with the nearest colours. A texture gets every mip level down to 1x1
(big textures shimmer without them); --no-full-mips keeps the game texture's count (a .dds its own). --export
writes the asset as the mod has it (a texture as .png or its own format; a model as .glb with the textures it
draws with, --no-textures without them; importing ignores them): Replace a model on a character = model --key of the part's mesh with a .glb (or .gltf) rigged
to its skeleton, or swap its textures; Edit in Blender = --export, edit in
Blender, --file. A model's materials (--materials): slots (named slot_<n> keep n, the others take the model's
slots in order), new (each a new slot: a new material from its base colour texture, alpha mode, normal and
emissive textures), or NAME=slot:N,NAME=new,NAME=mat:KEY per material; new slots go at the end of the
multi-material and its other models keep their look. A model over 65,535 vertices is refused unless the mod allows
models over 65k (mod --properties --wide-models on) or --allow-over-65k is given for this run (written as only
openjade reads it). Exit codes: 0 done (or planned), 1 usage or failure, 2 refused.
```

### jadestudio-cli swap whole --help

```
usage: jadestudio-cli swap <project> [--mod MOD] whole --key KEY [--room ROOM] [--with KEY[@ROOM]]... [--no-worn] --list
       jadestudio-cli swap <project> [--mod MOD] whole --key KEY ... --export FILE.glb [--no-textures] [--clip KEY@ROOM --tick N]
       jadestudio-cli swap <project> [--mod MOD] whole --key KEY ... --file FILE.glb
                          [--part "PART=OBJECT[,OBJECT...]" | --part PART=keep|hide|show]... [--to ROOM]
                          [--hide-bone-shapes]
                          [--clip KEY@ROOM --tick N --posed OUT.glb] [--dry-run]
Replace a whole character or object, as the task of that name: every model of a character (KEY: the character, or any
object, bone or model of it) or of an object with what is attached to it, in one file, on one skeleton in one pose, with
what is worn on it (a face or hair that is a character of its own: found in the same room, or named with --with; --no-worn
leaves them out).
  --list    the parts, their models, bones and material slots.
  --export  the model as one .glb: one object per part, named after the game's object, and one armature. --clip poses it
            with a clip of any character on the same skeleton (KEY the clip or its animation) at tick N (60 a second).
  --file    a .glb (or .gltf with its files) taken back: each part gets the file's objects with its name ("Name", "Name.001",
            "Name cloth"); a part the file does not change is kept. --part gives a part other objects of the file, keeps it,
            hides it (its object stays, without its model) or shows it again. Bones go by name: a rig whose rest pose was
            changed to fit the model is fine. Weights on the bone a worn face is pinned to become the face's. Materials:
            "... slot_<n>" keeps that slot, "new..." a new slot made from it (made once for all the parts), "mat_<KEY>" a game
            material, any other the part's slots in order. Written into every room holding each part, or with --to ROOM that
            room's copies only; one undo step.
  --hide-bone-shapes  the small shapes some bones show inside the body are hidden as well (a much slimmer model shows them).
  --posed   with --clip: the file's objects posed by the clip, written as a .glb to look at (nothing else is written).
ROOM: pack name, stem or key. Exit codes: 0 done (or planned), 1 usage or failure, 2 refused.
```

## texture-pack

```
usage: jadestudio-cli texture-pack <project> [--mod MOD] --export DIR [--room ROOM | --character KEY[@ROOM]] [--format png|dds|own] [--no-variants]
       jadestudio-cli texture-pack <project> [--mod MOD] --import DIR [--room ROOM]... [--level LEVEL]... [--pick KEY@ROOM=FILE|keep]...
                                   [--match-size] [--keep-palette] [--no-full-mips] [--save-picks] [--list-uncovered] [--dry-run]
       jadestudio-cli texture-pack <project> [--mod MOD] --rooms KEY
Texture packs, as the Use a texture pack / Export textures tasks.
  --export writes each texture once as <KEY>.<png|dds> (own: the view's own format), every texture of ROOM or of the
    game; rooms the mod already gives another texture are written as <KEY>@<ROOM> files listed in texturepack.json
    (--no-variants: the main texture only). --character: the textures of a character (or an object with what is attached to
    it) and of what it wears, as Export textures > A character's.
  --import converts each texture ONCE per version of its texture and writes it to every room holding it (ROOM: only
    that room). Names: KEY.png, Name_KEY.png, KEY~2.png (a key's second version), KEY@ROOM.png (that room only); the
    folder's texturepack.json and --pick KEY@ROOM=FILE give rooms another texture, =keep leaves the game's texture
    there (ROOM: the room's name, its stem before _wow_, or its key). PNG, JPEG, BMP, TGA, GIF, TIFF, DDS (a DDS onto a
    DXT texture is used as it is). A paletted texture stays paletted when its palette holds every colour of the
    new texture, else it becomes 32-bit (every colour kept); --keep-palette keeps the palette and changes the colours
    to its nearest. --save-picks writes the --pick choices into the folder's texturepack.json.
    A folder dumped from the archive (KEY_BIN@OFFSET.dds) is taken too: the first 8 hex digits are the key, the file is for
    every room; a manifest.csv with "key" and "file" columns gives each file's key. --level LEVEL: every room of the
    level (its rooms' name before _wow_ / _wol_, as 615_Forge); --room and --level repeat. Make full mipmaps is on: DXT
    textures with fewer mip levels than their size needs get the missing ones down to 1x1 (--no-full-mips: as the file
    has them). The report counts files taken and refused (with reasons) and the chosen rooms' textures the folder has
    no file for (--list-uncovered lists them). --dry-run converts and checks everything and writes nothing.
    One undo step for the lot.
  --rooms KEY lists the rooms holding the texture, the names --pick and texturepack.json take (--bins: the same).
Exit codes: 0 done, 1 usage or failure, 2 nothing taken.
```

## rebind

```
usage: jadestudio-cli rebind <project> [--mod MOD] --room ROOM --object KEY --behaviour MODEL [--dry-run]
Run another behaviour (also: jadestudio-cli run-behaviour): points a placed object at another behaviour of its room,
as the Inspector's Run another behaviour... does: its own values are kept
where the new behaviour has variables of those names. One undo step. Exit codes: 0, 1, 2 refused.
```

## variables

```
usage: jadestudio-cli variables <project> [--mod MOD] --room ROOM --objects KEY[,KEY...] (--list | --set NAME=VALUE...) [--dry-run]
       jadestudio-cli variables <project> [--mod MOD] (--behaviour MODEL | --room ROOM --objects KEY) --add NAME
                                [--type int|float|bool|vec3|object] [--default VALUE] [--saved] [--rewind] [--dry-run]
       jadestudio-cli variables <project> [--mod MOD] --behaviour MODEL --every-copy NAME (--times X | --plus X | --to X)
                                [--behaviour-only | --objects-only] [--dry-run]
The objects' own values, as Tweak a character's stats and the Variables editor's bulk edit set them: NAME as the
behaviour's variables view names it (or its hash in hex), VALUE a number or true / false (int, float and bool
variables), or a key in hex for an object / resource / sound reference (0: none). A variable the mod added
goes by the name it was given. --set A=1 B=2 sets every pair; every object of the list in one undo step.
  --add       the Variables editor's Add variable: a new variable at the end of behaviour MODEL's variables (no
              compiled script moves; --saved: written to the save game, --rewind: rewound with time), or one
              object's own starting value of a variable its behaviour has (--room ROOM --objects KEY)
  --every-copy  Apply to every copy: the variable (a plain number) changed in the behaviour's starting value and
              every placed object's own value at once: times X, plus X, or set to X; one undo step
Exit codes: 0, 1, 2 refused.
```

## nav-paint

```
usage: jadestudio-cli nav-paint <project> [--mod MOD] --room ROOM --box X0,Y0,X1,Y1 --code walkable|blocked
                              [--grid KEY] [--z Z] [--dry-run]
Paints the enemy navigation grid as the level view's paint brush does: every sample whose square lies in the
box (world metres) becomes walkable or blocked. The grid: --grid, else the one under the box's centre nearest
in height to --z (default: the first). One undo step. Exit codes: 0, 1, 2 refused.
```

## import-behaviour

```
usage: jadestudio-cli import-behaviour <project> [--mod MOD] --from sot|ww|t2t --list ROOM
       jadestudio-cli import-behaviour <project> [--mod MOD] --from sot|ww|t2t --source ROOM:OBJECT --to ROOM:OBJECT[,...]
                                       [--dry-run]
Carries the behaviour (AI model, variables, scripts, tables) of OBJECT of another game's ROOM onto placed objects of
this project, as Prefabs > Other games > Behaviours does. Every builtin its scripts call is checked against this
game's builtin catalog (tools/bf/data/builtins-<game>.json): the same handler at the same id, or the same name with
the same stack traffic (translated); anything else, calls to other behaviours' functions and keys of the other
game the scripts name refuse it, listed. The other game's project: Settings or JADESTUDIO_<GAME>_PROJECT.
Exit codes: 0 done (or listed / planned), 1 usage or failure, 2 refused.
```

## import-character

```
usage: jadestudio-cli import-character <target-project> --source <other-project> --list [--search Q]
       jadestudio-cli import-character <target-project> --source <other-project> --character KEY [--room SOURCE_ROOM]
                          (--bases | --into ROOM[@X,Y,Z] [--base FAMILY|ROOM:KEY] [--clips N|all|I,J,..]
                          [--name NAME] [--carry-behaviour] [--mod MOD] [--dry-run])

Brings a whole character of another Prince of Persia game into ROOM of the target (a game room or a zone's
room): a variant of this game's closest enemy (its skeleton objects, AI and behaviour, cloned) wearing the
source's skinned meshes refitted onto that skeleton by bone name, the source's textures over the base's,
and clips of the source's bank retargeted onto it as new entries. One undo step.
  --list       the source's characters (its ACT_ worlds), with why one cannot come over (cached in the
               target's jadestudio/cache/other-games/).
  --bases      this game's enemies ranked as bases for the character (bones matched by name, hip height).
  --base       the base: an enemy family id (default: the closest) or ROOM:KEY of this project.
  --clips      the source bank entries carried: the first N with a clip (default 8), all, or a list.
  @X,Y,Z       where it stands (default: where the base stands).
  --carry-behaviour  the source's own behaviour instead of the base's clone, when it carries (every builtin its
               scripts call has a counterpart here: import-behaviour checks the same); else the base's clone
               stays and the refused calls are listed.
--dry-run: plan and print only. Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## player-look

```
usage: jadestudio-cli player-look <project> --level L --list
       jadestudio-cli player-look <project> --sources GAME
       jadestudio-cli player-look <project> [--mod M] --level L --add-look GAME [--variant ID] [--parts P] [--source PROJECT]
                          [--room ROOM] [--name NAME] [--dry-run]
       jadestudio-cli player-look <project> [--mod M] --level L --zone ROOM@X,Y,Z [--local] [--size SX,SY,SZ]
                          --look NAME [--back NAME] [--name NAME] [--dry-run]
       jadestudio-cli player-look <project> [--mod M] --level L --start NAME [--dry-run]
       jadestudio-cli player-look <project> [--mod M] --level L --remove NAME|KEY|start [--dry-run]

The player's Prince takes another look inside an area of the level: the Prince of another game (or another
form of his own) while he is in a look zone, and his own (or another) look again when he leaves it.
  --list       the level's looks, its look zones and the look at level start.
  --sources    the looks GAME (sot, ww, t2t) offers (--variant ids).
  --add-look   a look made from GAME's Prince: a hidden copy of this game's Prince wearing his meshes and
               textures, in ROOM (default: the level's main room), named JS_Look_NAME (default: the game).
               --source: the other game's project (default: JADESTUDIO_<GAME>_PROJECT; the Studio: Settings > Other games).
               --parts: body, head, hair, veil; "-" leaves one out (-veil,hair), over the Prince's own choice
               (--sources lists it; SoT's first costume wears no hair under its veil).
  --zone       a box standing on X,Y,Z of ROOM (--local: relative to its zone origin), --size metres
               (default 6,6,4): inside it the Prince wears --look; with --back he wears that look when he
               leaves ("own": the game's own Prince).
  --start      the look he wears when the level starts.
  --remove     a look zone, the look at level start (start), or a look no zone wears.
The Sands of Time's Prince cannot change his look in an area (refused); his look can go to the other two.
One undo step each. --dry-run: plan and print only. Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## particles

```
usage: jadestudio-cli particles <project> [ROOM:]KEY [--mod MOD] [--show] [--set FIELD=VALUE]... [--preview SECONDS]
       [--write-view FILE] [--dry-run]

A particle generator (class resource type 11; KEY: the generator's key, or a particle object's: its visual's
generator), as the particle editor shows it: every field by group with what the engine does with it (--show),
the numbers as the game uses them, and an approximate simulation (--preview: particles alive and how far they
reach after SECONDS). --set FIELD=VALUE changes a field (its name from --show: emissionRate=30, colourPrimaryStart=
#FF8040FF, birthShape=sphere) or a named flag (fadeOut=true); the generator is checked through bfcook's
particles-json converter and written into the mod (its view added when the mod has none), one undo step.
--write-view FILE saves the view (for create --what particle-effect --set generator=@FILE).
Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## effects

```
usage: jadestudio-cli effects <project> [--mod MOD] --post-effect [ROOM:]KEY [--set KEY=VALUE]... [--dry-run]
       jadestudio-cli effects <project> [--mod MOD] --post-effect [ROOM:]KEY --add-block KIND | --remove-block KIND...
                                   [--set KEY=VALUE]... [--dry-run]
       jadestudio-cli effects <project> --other sot|ww|t2t [--search TEXT]
       jadestudio-cli effects <project> [--mod MOD] --import GAME:KEY [--slot N] [--streaks [--selector N]] --room ROOM --at X,Y,Z [--yaw D]
                                   [--set FIELD=VALUE]...
                                   [--dry-run]

--post-effect: an object's post-effect controllers (39 volume, 40 boundary, 41 distance; WW and T2T) described, and
changed as the Inspector's form changes them: tint=R,G,B (0..1) or none, scale=R,G,B,S or none, blur=N (0: none),
brightness=F or none, lookup=STRENGTH,BLACK,WHITE,GAMMA,HUE,SATURATION or none (the colour lookup: hue in
degrees, saturation in percent, on while above 0), near=F far=F (distance); a boundary: axis=x|y|z, fadein=F,
fadeout=F, hold=F, threshold=F.
Written through the object's object-json view (added when the mod has none), one undo step.
--add-block / --remove-block KIND (tint, scale, blur, brightness, lookup; repeatable): a block added to or taken
out of the volume or distance post effect (added at a value that changes nothing: white tint, scale x1, blur on,
brightness 0.5, lookup off; --set sets it), through the object's view as a structural edit, one undo step.
--other: the particle objects, lights, fogs, LOD selectors and light streaks of another game's project (JADESTUDIO_SOT/WW/T2T_PROJECT
or the Studio's Settings), one per name. --import: one of them made in a room of this game by this game's own creator
(New particle effect with its generator carried over and its sprite painted over the look's; a light or fog
creator with its colour, range, cone, density; a LOD selector with its switch sizes, over this game's object and
meshes: --set object=KEY --set meshes=KEY,KEY, no --at), one undo step. --set fills any other field of the creator.
Light streaks (kind light-streaks; an object listed as something else too, as SoT's sand creatures' bodies, is
listed again as "<name> streaks"): --streaks imports the object's streak controller (--selector N: that one; else the
one with the most points) on this game's Light streaks creator: skinned points become fixed segments, its colours,
length, width and opacity carried over.
Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## object

```
usage: jadestudio-cli object <project> [--mod MOD] --move KEY|[ROOM:]NAME[,...] --to ROOM@X,Y,Z [--yaw DEGREES] [--dry-run]

Moves objects of room ROOM (a pack name, its stem or key; a zone's room too) as one: the first object's origin to
X,Y,Z, turned DEGREES about the vertical through it, the others keeping their places relative to it. Every object is
written through its object-json view in the active mod, as the level view's gizmo writes a move (the view added when
the mod has none), its stored bounds turned with it; one undo step. A placed Level kit item moves with kit --move.
Also: parts, controllers, --rename, --delete, --reparent, --find (object --structure --help); collision shapes
and faces (object --collision --help); Hide this part / Show this part (object --hide KEY, --show KEY).
Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

### jadestudio-cli object --structure --help

```
usage: jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --structure
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --add PART --from DONOR [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --remove PART [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --add-controller --from DONOR[:N] [--at I]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --add-controller --type T [--flags HEX]
                                       --fields JSON [--at I]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --remove-controller I [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --donors PART|controller
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --rename NAME [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --set-pivot foot|middle|X,Y,Z [--dry-run]
                                       the point it turns and scales about; what is drawn stays where it is
       jadestudio-cli object <project> [--mod MOD] --room ROOM --drop KEY[,KEY...] [--dry-run]
                                       Drop to floor: each object down (or up) onto the room's collision below the
                                       middle of its bounds (the dropped objects are not their own floor); one undo step
       jadestudio-cli object <project> [--mod MOD] --room ROOM --delete KEY[,KEY...] [--clean] [--no-scripts] [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --stub KEY[,KEY...] | --unstub KEY[,KEY...] [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --reparent PARENT|none [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --reparent PARENT --bone [--pair "16 numbers"]
       jadestudio-cli object --parts
       jadestudio-cli object <project> [--mod MOD] --room ROOM --find NAME[,NAME...]   the room's objects of those names
                                       (exact, any case): their keys and names, nothing written

An object's structure, as the Inspector's Structure component edits it: parts (sections) and controllers added or
removed, so an object can gain animation, a behaviour (AI), collision or a controller it did not have. A part's
values are copied from DONOR, an object of the same room that has it (its keys then name resources the room
loads; copy an object into the room first to use its parts). Written through the object's object-json view (added
when the mod has none) with "structure": "edit", checked as the cook imports it; one undo step of the mod.
  --structure  the object's parts and controller chain
  --donors     the room's objects that have PART (controller: their typed controller nodes, DONOR:N)
  --at I       where the new node goes in the chain (default: the end, before a node kept as raw bytes)
  --rename     the object's name (".gao" kept), as the Inspector renames it
  --delete     the objects leave the room's object list (its objlist-json view), as the level view's Delete;
               other objects still naming them are listed. In a zone's room the deletion takes their children
               and parts along, clears what still names them (networks rooted at them, links, AI values) and
               drops the blocks only they used; the room's last checkpoint is refused. Prints every dependent:
               name [key] in room | how it depends | what a clean deletion does with it, and the reads the
               room would fail without them, with the object that asks
  --clean      Delete cleanly: what cannot live without them goes too (children, parts, an object whose
               controller or load needs them), every reference that can change is cleared (ambient / fog /
               wind / lights / script properties set to none, AI values to 0, links and networks out), in game
               rooms too; the room is checked to load as before. Scripts naming them stay (listed)
  --no-scripts skip the script cross-reference (a few seconds)
  --stub       Stub out: the objects stay (key, blocks, everything naming them) but start hidden and inactive:
               not drawn, no collision, no AI or controllers; a light of its own is switched off. The room
               reads exactly the same blocks. --unstub puts them back as they were (the mod's stubs.json)
  --reparent   the object goes under PARENT (an object key of the same room; none: no parent) and keeps its
               place in the world, as the Outliner's drop and the Inspector's Parent do: its parent link, pair
               matrix and header matrix, the matrices worked out from the room's objects. Refused for an object
               stored without a parent section, a loop, a bone of a skeleton, or a parent the room reads after it
  --bone       (with --reparent; --pair "16 numbers") a bone re-linked inside its skeleton, as the rig view's
               Hang under: PARENT is another bone of the same actor (or the actor); the engine places a bone at
               its pair matrix under its parent, so it keeps its local placement, or takes --pair (rows X, Y, Z
               axes and the position, engine axes, as object-json matrices are written); its header matrix
               takes the same values
Exit codes: 0 written (or listed / planned), 1 usage or failure, 2 refused.
```

### jadestudio-cli object --collision --help

```
usage: jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --collision
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --collision --shape I
                                       [--move X,Y,Z] [--scale X,Y,Z] [--turn DEGREES] [--to-mesh] [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --collision --paint --at X,Y,Z
                                       --radius R --material TAG [--shape I] [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --collision --simplify [--max-island M]
                                       [--tolerance F] [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --room ROOM --object KEY --collision --edges
       ... --collision --add-edge KIND:X,Y,Z;X,Y,Z | --remove-edge I | --add-shape box|sphere|cylinder|model
           [--at X,Y,Z] [--size W,D,H] [--turn D] [--surface KIND] | --rebuild [--surface KIND]

An object's collision, as the level view's Collision tools edit it (one undo step each, written through the
resource's collision-json / collision-glb view and checked as the cook imports it). Object-local metres, +Z up.
  --collision  alone: the object's collision shapes (index, kind, size, view) and a mesh's game materials
  --shape I    shape I moved by --move, scaled about its centre by --scale, turned about Z by --turn. A box
               stays aligned with the object (quarter turns only), a sphere scales evenly, a cylinder stands on Z
  --to-mesh    (also --convert) box I becomes a collision mesh of its 12 faces with its game material, so it
               turns any way (with --turn / --move / --scale in the same step)
  --paint      the faces of the object's collision mesh (or mesh I) within --radius of --at get game material TAG
               (a key of the mesh's material table, listed by --collision)
  --simplify   each piece of the object's collision mesh no wider than --max-island metres (default 60) becomes
               a convex hull of up to 32 of its points (its main game material); wider pieces (ground), flat or concave
               ones and those already as simple stay; grab edges and poles stay. For scattered rocks, crag rings
               and rubble joined into one mesh: far fewer spatial groups for the game to test (perf: spread-out
               collision). --tolerance F: how far a hull may stand off a piece's surface, a share of its
               size (default 0.08, at least 0.5 m): pieces further from convex stay; raise it for rocks nobody walks on
  --edges      the grab edges and lines of its collision mesh (index, kind, ends, object-local)
  --add-edge   one more, from one point to another (object-local): ledge, overhang, free (each also -narrow, -low),
               rail, beam, beam-on-wall, pole, column, ladder, fightpole; --remove-edge I takes one out
  --add-shape  a collision mesh of its own (the object may have none yet): a box, sphere or cylinder with its middle at
               --at and --size, or the model's triangles; --surface as Import geometry's (its grab edges)
  --rebuild    its collision mesh's triangles taken from its model again
Exit codes: 0 written (or listed / planned), 1 usage or failure, 2 refused.
```

### jadestudio-cli object --hide --help

```
usage: jadestudio-cli object <project> [--mod MOD] --hide KEY[,KEY...] [--room ROOM] [--dry-run]
       jadestudio-cli object <project> [--mod MOD] --show KEY[,KEY...] [--room ROOM] [--dry-run]
Hide this part / Show this part: the objects' models are not drawn (or drawn again) in every room holding them, or in
ROOM only. The objects stay: their bones, collision and behaviour are as they were. One undo step.
Exit codes: 0 done (or planned), 1 usage or failure, 2 refused.
```

## view

```
usage: jadestudio-cli view <project> [--mod MOD] <view file> [--get [POINTER]] [--set POINTER=JSON]... [--remove POINTER]...
                                     [--dry-run]
       jadestudio-cli view <project> [--mod MOD] KEY --converter C ...   (the first C view of resource KEY)

A view's fields, as the editors' forms show and set them (material, light / fog / LOD resource, collision shapes,
game-material table, any JSON view): --get prints the view (or the field at POINTER, e.g. /levels/0/uv); --set writes
a field (JSON value: 1.5, true, "0x0000FFFF", [1,2,3]; a pointer ending in /- appends to a list), --remove takes a
key or list item out. The result is imported through the view's converter as the cook will (refused with its
words), then written into the mod: one undo step. A view standing for several rooms changes in all of them.
Exit codes: 0 done (or read / planned), 1 usage or failure, 2 refused.
```

## script

```
usage: jadestudio-cli script <project> [--mod MOD] --list
       jadestudio-cli script <project> [--mod MOD] --show KEY
       jadestudio-cli script <project> [--mod MOD] --references NAME
       jadestudio-cli script <project> [--mod MOD] --behaviour MODEL --new-function NAME [--returns TYPE]
                                       [--params TYPE,TYPE...] [--dry-run]
       jadestudio-cli script <project> [--mod MOD] --behaviour MODEL --new-file [--file TEXT.txt] [--dry-run]
       jadestudio-cli script <project> [--mod MOD] --behaviour MODEL --declare --file TEXT.txt [--out TEXT.txt] [--dry-run]
       jadestudio-cli script <project> [--mod MOD] --behaviour MODEL --clone --objects ROOM:KEY[,ROOM:KEY...] [--dry-run]
       jadestudio-cli script <project> [--mod MOD] --set-text KEY --file TEXT.txt [--room ROOM] [--dry-run]
The AI scripts as the game runs them with the mod: the game's, the mod's edited copies and the scripts it adds
(a cloned behaviour's, a new script file), each compiled from its text as the cook will.
  --list             the mod's scripts: added or edited, their text file, whether they compile
  --show KEY         a script's text (the mod's copy when it has one, else the game's)
  --references NAME  every use of a script function (Name, Name$62A0, dyn_0000ABCD), a variable (vars.name)
                     or an object (its key in hex, or its name), in the game's scripts and the mod's, with the
                     line as the script editor shows it (the References tab)
The Script editor's behaviour actions (one undo step each; MODEL: the behaviour's key in hex):
  --new-function NAME  a new script function of the behaviour (its id and table registered); --returns void, int,
                     float, bool, vec3 or object (default void), --params the parameters' types in order
  --new-file         a new script file of the behaviour (its text from --file, else an empty main)
  --clone            Clone behaviour: a copy of the behaviour with its own scripts and variables, given to the
                     placed objects --objects (each ROOM:KEY; the copy goes into each one's room)
  --declare          every variable (vars.NAME) and function the text --file uses that the behaviour does not
                     have yet, made in one step; a type not plain from the text is said in it: // @new float NAME = 2.5
                     --out TEXT: the text with the functions' ids put in (--set-text takes it)
The Script editor's Save (one undo step):
  --set-text KEY     script KEY's whole text from --file (as --show prints it; the header lines are brought up
                     to date as Save does), compiled onto every copy it is written to as the cook will (a copy
                     it does not compile onto refuses the write); every room's copy keeps the one text (the
                     editor's Everywhere), or only --room ROOM's copy (This room). A function of another
                     behaviour the text calls binds only when the calling behaviour lists that behaviour's
                     function table, as the game's do: the table is added to its list in every room (same
                     undo step); a call to a function no table registers refuses
Without --mod the workspace's active mod is used; with no mod only the game's scripts are read.
```

## material

```
usage: jadestudio-cli material <project> [--mod MOD] --key KEY [--room ROOM] ACTION [--dry-run]
  --list                        the material's texture layers (numbered from 1)
  --kinds                       the layer kinds this game's materials take
  --add-layer KIND [--at N] [--texture T]
                                a layer of KIND (base, overlay, additive, detail, chrome, normal-map, shells),
                                before layer N (default: at the end)
  --remove-layer N              takes layer N out
  --move-layer N --to I         layer N becomes layer I
  --set-layer N FIELD=VALUE...  texture=T, kind=KIND, blend="Add", colorSource=..., uvSource="Chrome reflection",
                                render.alphaTest=true, render.scrollU=true, lighting.perPixelSpecular=true,
                                uv.scaleU=4, uv.offsetV=0.5, uv.rotation=90, animation.alphaReference=128, shells.count=8...
T (a texture): a texture key of the project (copied into the rooms that lack it), created:KEY (the mod's created
texture), or an image file (PNG, BMP, JPEG, GIF, TIFF, TGA, DDS; any size, made powers of two).
Every room holding the material changes (--room: that room's copy only). One undo step.
Exit codes: 0 done (or listed / planned), 1 usage or failure, 2 refused.
```

## multimaterial

```
usage: jadestudio-cli multimaterial <project> [--mod MOD] --key KEY [--room ROOM] ACTION [--dry-run]
  --list                        the slots (numbered from 0, as meshes number them) and their materials
  --add-slot MATERIAL|new [--like N] [--texture T]
                                a slot at the end: an existing material's key, or a new material (a copy of slot
                                N's, default 0, its first layer drawing T when given)
  --remove-slot N [--replace-with I]
                                takes slot N out; submeshes drawn with it take slot I (numbered as now); without
                                --replace-with it is refused while a mesh still draws with it
  --move-slot N --to I          slot N becomes slot I
  --set-slot N MATERIAL|new     slot N draws another material
  --object OBJ --room ROOM --add-slot MATERIAL|new [--texture T]
                                an object drawn with one material (no multi-material) gets a multi-material of its
                                own: its material in every slot its model's submeshes number (it keeps its look),
                                then the added slot ("new": a copy of its material)
  --objects MATERIAL [--room ROOM]
                                the objects drawn with that material alone (what --object takes)
The meshes drawn with the multi-material keep their look: their submeshes' slot numbers follow the change.
Exit codes: 0 done (or listed / planned), 1 usage or failure, 2 refused.
```

## raw

```
usage: jadestudio-cli raw <project> [--mod MOD] --pack PACK --list
       jadestudio-cli raw <project> [--mod MOD] --pack PACK --block KEY[:N]|#I --extract FILE
       jadestudio-cli raw <project> [--mod MOD] --pack PACK --block KEY[:N]|#I --override FILE [--dry-run]
       jadestudio-cli raw <project> [--mod MOD] --pack PACK --block KEY[:N]|#I --revert [--dry-run]

The Raw editor's Export, Override and Revert: a block of a pack (a room's .wow pack name or stem, any pack's name
or key) as the mod has it, written to FILE; replaced by FILE's bytes in the active mod (the pack's pack.json and the
raw file go into the mod's overlay, as bfcook's Extract / Override does in a project); or put back. KEY:N is the
Nth block with that key, #I the pack's block I. The cook takes overridden bytes as they are. Refused: a block whose
view the mod edits (revert the view first), a pack the mod adds. One undo step each.
Exit codes: 0 done (or planned), 1 usage or failure, 2 refused.
```

## create

```
usage: jadestudio-cli create <project> --list [--category CATEGORY] [--all]
       jadestudio-cli create [<project>] --describe ID
       jadestudio-cli create <project> [--mod MOD] --made | --rename KEY --name NAME | --delete KEY [--dry-run]
       jadestudio-cli create <project> [--mod MOD] --what ID [--into ROOM@X,Y,Z [--local]] [--yaw DEGREES]
                             [--name NAME] [--set KEY=VALUE]... [--dry-run]

Makes a new, clean object or resource from a creator: its own values reset to its behaviour's defaults, nothing
linked to other objects, new keys (Create... in the Studio).
  --list       the creators of the project's game (--all: also those it refuses, with why); --category narrows it
  --describe   a creator's settings (--set keys, their kinds and defaults)
  --what       the creator id (from --list)
  --into       placed creators: the room (pack name, stem or key; a zone's room too) and the point (world metres;
               --local: relative to the zone's origin)
  --yaw        degrees about the vertical
  --name       the new object's or resource's name
  --set        a setting (repeat): numbers, X,Y,Z, R,G,B (0..1), true/false, keys (hex, or a made resource's
               spec as printed: texture:created:KEY, created:KEY), choices, text
  --made       the textures, materials and multi-materials made in this mod (Create...), and what uses each
  --rename     a made resource's new name (--name); --delete takes one out of the mod (refused while used)
Made resources are edited like the game's: swap texture --key KEY --file / --export, material / multimaterial
--key KEY; an edit reaches every placed copy.
--mod: the mod worked in (default: the active one; a mod that does not exist is made, but not by a dry run).
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## kit

```
usage: jadestudio-cli kit <project> --list
       jadestudio-cli kit <project> [--mod MOD] --list-placed | --move ID --to ROOM@X,Y,Z [--yaw D] [--dry-run]
       jadestudio-cli kit <project> [--mod MOD] --place NAME --at ROOM@X,Y,Z [--yaw DEGREES] [--start zone|load]
                          [--range START,END] [--colour R,G,B]
                          [--facing +x|-x|+y|-y] [--wall +x|-x|+y|-y] [--approach M] [--retail-zones]
                          [--no-worlds] [--local] [--dry-run]

The Level kit: every parkour object, trap, mechanism (cranks, plates, lifts, bridges, switches), pickup (fountains,
save points, life upgrades, sand), light and camera of the game (kit --list; SoT, WW and T2T), placed so that it
works (its retail group copied with
new keys, values naming objects it leaves behind cleared, the trigger zones that start a trap brought with it,
the move kits the level needs added to its world list), into the workspace's active mod, as one undo step.
  --list     every item: id, name, category, what it shows
  --list-placed  the items this mod placed (groups the level view moves together): id, item, room, objects
  --move ID|NAME|KEY --to ROOM@X,Y,Z [--yaw D]  moves a placed item as one (every object of it, through its
             object-json view as the level view's gizmo writes it), its main object's origin offset kept; --yaw
             turns it to D degrees; one undo step
  --place    an item by id or name ("ww-swing-bar", "Swing bar"); --item ID works too
  --at       the room (pack name, stem or key; a zone's room too) and where the item's foot stands
  --yaw      turns the item about the vertical (degrees); traps turn to the corridor by themselves (below)
  --start    traps: zone (default: a trigger zone over the corridor around it starts it) or load (it runs
             from the level's load, no zone)
  --facing   traps: the way the Prince runs past it: +x, -x, +y or -y (default: the corridor's axis at the
             point, from the room's walls); blades, pillars and rollers turn across it, a spike line along it,
             a plate goes on the path before its spike tiles
  --wall     wall traps (wall saw, wall blades): the wall it goes against: +x, -x, +y, -y (default: the
             nearest); it stands as far from the wall as retail has it
  --approach traps: metres of the path before and after it its trigger zone covers (default 5); the zone spans
             the corridor from wall to wall. --retail-zones keeps retail's zones at their retail places
  traps stand as high above the floor at the point as retail has them (the point's z: the floor)
  --range    Lighting items: the light's range in metres (default per item, e.g. 1.5,9 for a wall torch)
  --colour   Lighting items: the light's colour, 0..1 per channel (default a warm orange); the light is an
             enabled omni of the main bank (it lights the Prince and enemies); bake the room's static
             geometry afterwards: jadestudio-cli light <project> --room ROOM
  --local    --at / --to are relative to the zone's origin (zone --move records it), as the Level kit's
             "From the zone's origin"; else world coordinates
  --no-worlds  the kits it needs are only noted, not added to the level's list
  --mod      another mod (created when missing): it becomes the workspace's active mod
Interactive objects (levers, doors, fountains...) take their own options: jadestudio-cli kit --help-interactive.
--color is the same as --colour; --list-interactive lists the interactive items (kit --help-interactive).
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

### jadestudio-cli kit --help-interactive

```
usage: jadestudio-cli kit <project> [--mod MOD] --item ID --at ROOM@X,Y,Z [--with X,Y,Z] [--yaw DEGREES]
                          [--hold SECONDS] [--delay SECONDS] [--name NAME] [--local] [--no-worlds] [--dry-run]
       jadestudio-cli kit <project> --list-interactive

Places an interactive object of the game's Level kit in room ROOM (a game room or a zone's, by pack
name, stem or key) so that it works: its retail group copied with new keys, the worlds and kits the level
needs added to its list (unless --no-worlds), the opener wired to its door by the behaviour templates.
  --item   Warrior Within: lever-gate, plate-timed-gate, push-block, save-fountain, health-fountain,
           sand-vase, breakable-barrel, weapon-rack, artwork-chest, breakable-wall;
           The Sands of Time: crank-gate, plate-gate, plate-lift, push-block, health-fountain;
           The Two Thrones: plate-door, dagger-switch-door, chain-switch-door, push-block, save-fountain,
           health-fountain, weapon-rack, breakable-vase (--list-interactive says more)
  --at     where the main part stands (the lever, the plate, the fountain...)
  --with   where the partner stands (the gate of lever-gate / plate-timed-gate; default: beside the main
           part, where retail has it)
  --yaw    turns every part about the vertical (degrees)
  --hold   seconds the gate stays open once let go (plate-timed-gate: 2); --delay seconds before it opens
  --name   the name stem of the new objects (default KIT_<item>)
  --local  --at / --with are relative to the zone's origin (zone --move records it); else world coordinates
--dry-run: plan and print only. Exit codes: 0 written (or planned), 1 usage or failure, 2 refused.
```

## ui

```
usage: jadestudio-cli ui <project> [--mod MOD] <what> ...
  --fonts                                the game's fonts (FONTDESC), their atlases, and the fonts that are not data
  --font KEY [--glyph CODE [--rect U0,V0,U1,V1] [--spacing X,A]] [--from-ttf FILE [--size PX]] [--atlas OUT.png]
                                         a font's glyphs (listed), one glyph's rectangle / spacing, or the whole font
                                         redrawn from a TrueType file at a line height (default: the font's own);
                                         --atlas writes the atlas texture as the mod has it; the atlas grows when
                                         the characters do not fit it (--keep-atlas-size: it keeps its size)
  --textures                             the menu pages' and the HUD's textures (texture keys, views)
  --texture KEY --with FILE [--keep-size] [--keep-palette]
                                         a menu / HUD texture replaced in every room holding it (PNG, JPEG, BMP,
                                         GIF, TIFF, TGA or DDS at its own size; --keep-size: resized to the
                                         texture's size; --keep-palette: a paletted texture keeps its palette)
  --captions [--language L] [--languages DIR] [--set N=TEXT | --revert N]
                                         save captions (SaveNames.Checkpoint.<n>, WW Chapter.<n>: N is 12 or Chapter.3)
  --special-load [--name LABEL=NEW | --hide LABEL | --restore LABEL]
                                         Special Load entries renamed / hidden through the menu text (needs an openjade
                                         that looks up SpecialLoad.<label> menu texts). Its order: level --special-load;
                                         a new entry of the mod: menus --special-load
  --not-data                             menus, loading screens, unlocks, story flags: why they are not mod data
Writes are one undo step each. Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## menus

```
usage: jadestudio-cli menus <project> [--mod MOD] <what>
  --list                                    the mod's data for openjade's menus
  --font ROLE FILE.ttf [--size S]           a font for menu | tutorial | subtitles (size 0.25-4)
  --font-remove ROLE                        back to the player's / the game's font
  --loading FILE.png [--world KEY]          a loading-screen texture: of one level's world list, else shown in turn
  --loading-remove (FILE.png | --world KEY) takes one out
  --special-load LABEL --world KEY          a Special Load entry of the mod starting that world list
  --special-load-remove LABEL               (the list's order: level --special-load; renamed / hidden: ui --special-load)
  --menu-entry main|extras map|page|url TARGET --label TEXT   a button (map: a Special Load label; page:
                                            special_load | extras | options; url: http(s)://...)
  --menu-entry-remove main|extras map|page|url TARGET --label TEXT
Needs an openjade that reads a mod's menu data (Mods/<game>/*.json). Writes are one undo step each; --dry-run
plans and prints a write, nothing written.
Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## live

```
usage: jadestudio-cli live [--port N | --staging DIR | --game sot|ww|t2t] <command> [arguments]
The game: --port, else the live-link.txt that Play (the Play bar, or jadestudio-cli play --live-link) wrote into
the play-test folder (--staging, else %LOCALAPPDATA%/Jade Studio/playtest/<--game, default ww>).
  hello | state                    the game, paused / stopped, the Prince's place
  pause | resume                   the debug pause (the free camera while paused)
  teleport X Y Z [YAW]             the Prince (engine units, +Z up; yaw degrees from +X toward +Y)
  camera                           the drawn camera: position and forward
  camera-set X Y Z FX FY FZ        pause on the free camera there, looking along F
  selected | select KEY | object KEY   the in-game object inspector's pick; pick an object; an object's place
  get OBJECT VAR | set OBJECT VAR VALUE   a script variable (VAR: a name or 0x hash; vec3 as x,y,z)
  console "COMMAND"                a console command
  break FUNCTION [NODE] | unbreak FUNCTION [NODE] | breaks | break-clear   script breakpoints (name or id)
  lines <project> SCRIPT           the script's text (as the game runs it with the mod) with line numbers; '*' marks
                                   the lines a breakpoint can stop at (statements inside functions)
  break-line <project> SCRIPT LINE | unbreak-line <project> SCRIPT LINE   a breakpoint on a source line of 'lines'
  locals [LEVEL] [--project P]     at a breakpoint: the call's arguments and locals with their values (LEVEL: 0 the
                                   outermost call; default the innermost); --project names them from the script
  wait-stop [SECONDS] [--project P]   wait until the scripts stop, then print where (with --project: the
                                   script and its source line) and the stack
  continue | step | stack          at a breakpoint
  unlocks | unlock BIT | credits N the profile's unlock bits and sand credits
  events [SECONDS]                 print what the game says by itself (picks, stops) for a while
  reload <project> [play options]  hot reload: close the game, build the mod again and start it at the same
                                   level with the Prince where he stood (jadestudio-cli play ... --spawn X Y Z --live-link);
                                   openjade reads the mod's files once, at start, so a changed room is not swapped in
                                   while it runs
  fake [--port N] [--game G] [--seconds S]   a fake game answering the live link (tests; never the game)
Exit codes: 0 done, 1 usage or no game, 2 the game refused (its reason is printed).
```

## level-wide

```
usage: jadestudio-cli level-wide <project> [--mod MOD] --level LEVEL ...
  --mood PRESET|custom [--light R,G,B] [--fog R,G,B] [--fog-amount 0..1] [--no-bake]
                         Room mood (as `mood --room`) in every room of the level's own: a Room mood preset
                         or an older name (warm, cold, night, dusk, sand, dark, bright: the nearest preset);
                         --light the key light's colour, --fog the fog colour (--fog-amount: how far a
                         preset's fog moves toward it)
  --moods                the presets
  --roster FROM:TO       every spawner's enemies of family FROM become family TO (--enemy-families lists them)
  --enemy-families       the game's families, and those the level spawns
  --difficulty --health X --damage Y [--families a,b]
                         enemy templates' health and damage scaled (the level's families, --families, or all
                         without --level); game-wide for those enemies. The Two Thrones: --damage in whole
                         steps (1..4); its guards, sand guards, thralls, archers and the Brute keep theirs
  [--dry-run]            the plan only
Each is one undo step. Exit codes: 0 done, 1 usage or failure, 2 refused.
```

## simple

```
usage: jadestudio-cli simple <project> [--mod MOD] <task> ...   (the Simple-mode one-page tasks)
  sound BANK EVENT|r:ID FILE [--no-vorbis]  Replace a sound (sounds BANK [--find Q] lists a bank's events;
                                            WW keeps an .ogg as Vorbis unless --no-vorbis)
  video TARGET FILE                         Replace a video (CINE0010.bik, ARTWORKS/CHAR/PRINCE/CP01.BIK ...)
  text KEY TEXT [--tutorial] [--language L] Change a text (menu text; --tutorial: a tutorial hint)
  text-revert KEY [--tutorial]              the game's text again
  texts QUERY [--languages DIR]             menu texts and hints whose key or text holds QUERY
Each change is one undo step with a Changes row; --dry-run plans and prints it, nothing written.
```

## text

```
usage: jadestudio-cli text <project> [--mod MOD] [--languages DIR] --list [--kind menu|tutorials|subtitles] [--language L]
                           [--search Q] [--changed] [--limit N]
       jadestudio-cli text <project> [--mod MOD] (--menu KEY | --tutorial KEY) [--language L] (--set TEXT | --revert) [--dry-run]
       jadestudio-cli text <project> [--mod MOD] (--subtitle KEY | --line N) [--language L] [--show]
                           [--time-in-cues] [--add-cue] [--remove-cue N] [--speaker NAME]
                           [--cue N [--start S] [--end S | --no-end] [--duration S]] [--set TEXT] | --revert [--dry-run]
       jadestudio-cli text <project> [--mod MOD] --add-language NAME [--copy-of LANGUAGE] [--dry-run]
       jadestudio-cli text <project> [--mod MOD] --archive --list [--table T]
       jadestudio-cli text <project> [--mod MOD] --archive --set TABLE:ID=TEXT [--language L] [--dry-run]
       jadestudio-cli text <project> [--mod MOD] --archive --add-entry TABLE | --remove-last TABLE [--dry-run]
       jadestudio-cli text <project> [--mod MOD] --archive --add-views [--keys KEY,...] [--dry-run]

The Text panel: openjade's menu text, tutorial hints and subtitles (Languages/<language>/... beside the game; the mod
keeps only the entries it changes), and the archive's own text (its string tables).
  --languages  the folder holding openjade's Languages folder (default: the game folder, then the install folder)
  --list       the keys (subtitles: the lines, numbered for --line) with the text of --language (default English)
  --menu, --tutorial  one key of the menu text / tutorial hints; --set its text, --revert back to the original
  --subtitle   one subtitle line by its key ("sound:001100B0", "movie:cine_010", "table:2F008F11"), or --line N as
               --list numbers it. The cue editor's edits, in this order: --time-in-cues (its text becomes the first
               cue), --add-cue (after the last), --remove-cue N, --speaker (the line's, or the cue's with --cue),
               --cue N with --start / --end (seconds; --no-end: it lasts until the next cue) or --duration (a script
               line's cues), --set TEXT (the line's text, or cue N's). Cues count from 1. A line openjade would not
               read is refused. --show prints the line as the mod has it.
  --add-language  Add language...: a copy of --copy-of (default English) the mod ships as Languages/<NAME>/
  --archive    the archive's string tables (bfcook's text-json views): --list them, --set entry ID (from 0; the
               entry count adds one at the end) of one language, --add-entry / --remove-last on every language,
               --add-views adds the views to the mod when the project was unpacked without them
Each edit is one undo step of the mod with a Changes row. --dry-run: plan and print, nothing written.
Exit codes: 0 done (or listed / planned), 1 usage or failure, 2 refused (a line openjade would not read...).
```

## cutscene

```
usage: jadestudio-cli cutscene <project> [--mod MOD] --room ROOM (--shot SHOT | --path KEYS [--ease E])...
                               (--line TEXT|SAMPLE|EVENT | --event HEX | --no-line) [--line-start SECONDS]
                               [--on-start | --trigger X,Y,Z [--trigger-size W,D,H] | --trigger-on KEY |
                                --by-script X,Y,Z [--relative]] [--free-player]
                               [--then LINE@S ...] [--actor CLIP@X,Y,Z[:YAW] [--actor-start S] [--actor-for S]]...
                               [--music NAME|0xEVENT [--music-at S]] [--then-menu [--menu-fade S]]
                               [--look-at-player DX,DY,DZ] [--prince-offset DX,DY,DZ]
                               [--fast-forward seen|always|never] [--fov DEGREES] [--name NAME]
                               [--no-bank] [--no-worlds] [--subtitles FILE] [--print-path] [--dry-run]
       jadestudio-cli cutscene <project> [--mod MOD] --room ROOM --edit NAME|KEY [any option above] [--dry-run]
       jadestudio-cli cutscene <project> [--mod MOD] --room ROOM --show NAME|KEY [--print-path]
       jadestudio-cli cutscene <project> --lines [--search WORDS] [--subtitles FILE]
       jadestudio-cli cutscene <project> [--mod MOD] --list --room ROOM
       jadestudio-cli cutscene <project> [--mod MOD] --remove NAME|KEY --room ROOM [--dry-run]
       jadestudio-cli cutscene <project> --clips [--room ROOM]   the actors' clips (retail cinematics; with --room the
                               mod's new clips of that room's characters too)
       jadestudio-cli cutscene <project> --videos                the videos a video trigger can play
       jadestudio-cli cutscene <project> [--mod MOD] --room ROOM --video CODE [--vision] --trigger X,Y,Z
                               [--trigger-size W,D,H] [--name NAME] [--with FILE] [--dry-run]
       jadestudio-cli cutscene <project> [--mod MOD] --room ROOM --remove-video NAME|KEY [--dry-run]

An in-engine cutscene in which the Prince says a line: a copy of the game's own camera cut (camera, manager,
trigger box: WW 615_Forge_Pres_CAMCUT, SoT 1401_Cour_CAMCUT_Pres, T2T SE410_130_CAM). Its camera plays the
parts in the order given, with a cut between them (up to 8):
  --shot X,Y,Z@LX,LY,LZ[:S]   a still shot: the camera at X,Y,Z looking at LX,LY,LZ for S seconds (default 3)
  --path "X,Y,Z@LX,LY,LZ:T; X,Y,Z@prince:T; ..."  a camera glide through 2 to 64 keys on a smooth spline: each
               key's T is the time to the next key (the last key's: how long it holds at the end; default 2);
               a key looks at a point or at the Prince (@prince, or no @ at all)
  --ease       inout (default), in, out or linear: the timing of the --path just before it (given before any
               --path: every path's)
  --look-at-player DX,DY,DZ  every key of every path looks at the Prince, DX,DY,DZ above his feet
  --prince-offset DX,DY,DZ   where @prince keys look: this far above his feet (default 0,0,1.5). He stands
               at the level's start checkpoint (--on-start) or on the trigger box's floor, locked while it plays
The line's voice plays LINE-START seconds in (default 0.5; its subtitle shows while it plays) and the Prince is
locked (unless --free-player). The last part is lengthened so the line is said before the cut ends.
  --room       a game room or a zone's, by pack name, stem or key
  --line       a Prince line of the subtitles by its sample or event id (hex) or its exact text (see --lines)
  --event      any play event of the game's sound banks (hex)
  --on-start   (default) a trigger box at the level's start checkpoint: the Prince spawns in it, the cut plays
               when the level starts
  --trigger    the trigger box's centre instead (its floor 0.5 m below); --trigger-size its box (default 4,4,4 m)
  --by-script X,Y,Z  (The Two Thrones) no trigger box: an AI script starts the cut when it chooses. Its manager
               stands at X,Y,Z. The script calls MANAGER.AskToStart$571B(CurrentHandle()) (1: started, 0: busy),
               MANAGER.AskToStop$571C(CurrentHandle(), 1) to stop it at once, IsIdle$5727() / GetState$5729() to
               follow it; it can be started 100 times (it plays again after a retry). The plan prints the recipe
  --relative   (with --by-script) every key is metres in the frame of an object the script attaches the camera
               to: +X its left, -Y its front, +Z up, each within 100 m; no key looks at the Prince. The script
               puts the camera at the first key (SetPosition / SetOrientation), calls CAMERA.SetPairParent(object),
               then starts the cut; CAMERA.DetachPair() afterwards. The camera object is placed at X,Y,Z plus the
               first key; --print-path and the level view's curve show the keys around X,Y,Z, without the
               object's turn
  --no-line    (Sands of Time, The Two Thrones) no line of its own (a script speaks): the cut is not lengthened
               for a line, no sound bank or subtitle is needed; no --then lines
  --fast-forward  seen (default, the game's rule: jump fast-forwards a cut seen before), always, never
  --fov        the camera's field of view (default the game's, 84 degrees)
  --name       the objects' name stem (default Intro)
  --no-bank    do not add the line's sound bank to the level's bank set (the line is silent without it)
  --print-path the camera every 0.1 s as the game will play it (time, position, the point it looks at)
  --edit       change a cutscene the mod added (its saved keys, line and options; any option given replaces
               that part; --shot/--path replace all the parts), one undo step, the same keys
  --show       a cutscene's parts and options as the options that make it again
  --lines      the Prince's lines with their events, banks and lengths (--search: words of the text)
  --list       the cutscenes of a room; --remove takes one the mod added out again (one undo step)
Dialogue and actors:
  --subtitle TEXT, --speaker NAME  the first line's subtitle written into the mod's English subtitles
  --then LINE@SECONDS   a later line by any speaker (sample or event id in hex, or its exact text; --lines
               --speaker all lists them), said SECONDS into the cut (its own voice key); repeat for more (up to 8);
               --then-subtitle TEXT / --then-speaker NAME give the last --then its subtitle
  --actor CLIP@X,Y,Z[:YAW]  an actor playing a cinematic's clip (CLIP: ROOM:KIT, or ROOM:KIT#ENTRY for a new clip the
               mod made on a character, see --clips), starting at X,Y,Z facing YAW degrees; --actor-no-head: the
               Prince's head (T2T: his face) keeps still. Up to 6. T2T: through a copy of 100_Quai's scripted event
  --actor-start SECONDS  (after an --actor) it starts that late: its clip held on its first pose until then
  --actor-end X,Y,Z[:YAW]  (after an --actor) where it stands when the cut ends (an end marker)
  --actor-for SECONDS  (after an --actor) the cut waits for this much of its clip only (default all of it; the
               clip plays on until the cut ends)
  --no-actors  (with --edit) the cutscene's actors taken out; --actor with --edit replaces them (one undo step)
Start on a structure, music, the end of the level (Warrior Within):
  --trigger-on KEY  the trigger box on the top of object KEY of the room: its highest floor the Prince stands on
               (traversal --object KEY --top shows it and whether he can climb there)
  --music NAME|0xEVENT  the level's music changes when the cut starts (a music start, as a music zone's; sound
               music --list-curated names the music, e.g. "Dahaka chase"); --music-at SECONDS later; --no-music
  --start-when standing|entering  (a trigger box's cut) standing (default): the cut starts only once the Prince
               stands in the box (on the ground, not hanging, climbing or in the air) for 0.2 s; entering: as he enters
  --then-menu  afterwards the level ends: the screen fades to black over the cut's last --menu-fade SECONDS
               (default 1) and the game returns to the main menu (the pause menu's Quit); --no-menu (with --edit)
Video triggers: the game's video player (WW 115_LowerGarden_TEC_VideoPlayer, SoT 1501_ReceptionHall_
VideoPlayer_Vision151, T2T 100_Quai_Video_P3C_010) and a trigger box: walking in plays video CODE (WW CINE/
CINE%04d.bik, T2T CINE/P3C_%03d.bik, SoT Cine_%03d.int; --vision: SoT Vis_%03d.int). --with FILE replaces that
video in the mod (the Videos panel's replacement) in the same undo step. --list shows a room's video triggers.
--mod: the mod worked in (default: the active mod). Exit codes: 0 written (or planned), 1 usage or failure,
2 refused.
```
