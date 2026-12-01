# Cutscenes

**Mod > Create new > Cutscene...** (the Cutscene task) makes an in-engine camera cut: a copy of the game's own
(WW 615_Forge_Pres_CAMCUT, SoT 1401_Cour_CAMCUT_Pres, T2T SE410_130_CAM) with its own camera animation.

## What it holds

- **Shots and paths:** still shots (a point and where it looks, for some seconds) and glides through 2 to 64 keys
  on a smooth spline; a key can look at the Prince. Up to 8 parts, cut between them. Preview it in the level view.
- **Lines:** the Prince's line (a sample or event of the subtitles, or its text), its subtitle and speaker;
  **More lines**: later lines of any speaker, each at its own time. Subtitles go into the mod's English subtitles.
- **Actors:** a character playing a retail cinematic's clip (the Prince with his head, Farah, Kaileena, the Dahaka,
  cinematic bodies...), placed at a point and facing; **starts after** (its clip held on its first pose until then),
  **end marker** (where it stands when the cut ends), **the cut waits for** (how much of its clip the cut lasts for at
  least: a long clip whose action is at its start, a leap and then standing, can end with a shorter cut). A new clip
  your mod made on a character is offered as `ROOM:KIT#ENTRY`. T2T actors go through a copy of 100_Quai's scripted
  event. Clips with the Dahaka: 120_Main `3100D816` (it walks, crouches and leaps about 27 m across and 21 m up, then
  stands: 3.5 to 5.2 s into its clip) and 020_Cliff `3100F0C4` (it lunges out of its portal, 30 to 31.5 s in).
- **Start:** when the level starts (at its start checkpoint) or a **trigger box**. The box is on from the start. The box,
  a script start's spot and each actor (where it stands and faces, and its end marker) show in the level view and are
  dragged there; **Pick** takes a point with a click.

  **On top of** an object (an arch, a tower, a wall): the box goes on the highest floor of its collision the Prince
  can stand on, and the panel says whether he can climb there (Traversal: **Top and way up**).
- **When a script starts it** (The Two Thrones): no trigger box; an AI script of your mod starts the cut when it
  chooses. **Stands at** is where the cut's manager stands (**Where the view looks** takes it from the level view). The
  plan's review prints the calls: `MANAGER.AskToStart$571B(CurrentHandle())` starts it (1: started, 0: the manager
  is busy), `MANAGER.AskToStop$571C(CurrentHandle(), 1)` stops it at once, `IsIdle$5727()` and `GetState$5729()`
  (0 idle, 1 at the camera, 4 moving in, 6 moving back) follow it. It can be started 100 times, so it plays again
  after a retry. The Prince is not placed. Changing a box's cutscene to a script start keeps its box, switched off.
- **Keys follow an object the script attaches the camera to** (with a script start): every key is metres from that
  object: +X its left, -Y its front, +Z up (each within 100 m; no key looks at the Prince). Before starting the cut
  the script puts the camera at the first key (`SetPosition`, `SetOrientation`), calls
  `CAMERA.SetPairParent(object)`, then `AskToStart$571B`; after it, `CAMERA.DetachPair()`. The camera object is
  placed at the manager's spot plus the first key. The level view's curve, the preview and `--print-path` show the
  keys around the manager's spot, without the object's turn.
- **No line (a script speaks)** (Sands of Time, The Two Thrones): the cut has no voice line of its own: no sound bank
  or subtitle is needed and the last part is not lengthened for a line. Later lines need a first line. A Warrior
  Within camera cut always carries a line.
- **Music from its start** (Warrior Within): the level's music changes when the cut starts (a music start, as a
  music zone's, e.g. "Dahaka chase") and plays on after it.
- **Afterwards the level ends** (Warrior Within): the screen fades to black over the cut's last seconds and the game
  returns to the main menu, as the pause menu's Quit does (a script zone `<name>_Cutscene_MenuReturn` on the trigger
  box; it goes with the cutscene when it is removed).
- **Timeline:** camera parts, lines and actors as tracks.
- **Video trigger:** a trigger box that plays a game video (optionally your replacement file in the same step).

Edit a made cutscene (its parts, lines, actors: one undo step, the same keys) or Remove it (with its kits, parts,
end markers and its menu return zone, and the blocks only they made the room read). Game resources the cutscene brought
that the room's other objects now read stay in the room.

## CLI

```
jadestudio-cli cutscene <project> --mod MOD --room ROOM --shot X,Y,Z@LX,LY,LZ[:S] --path "X,Y,Z@prince:T; ..."
    --line TEXT|ID [--subtitle TEXT] [--then LINE@S --then-subtitle TEXT] [--actor ROOM:KIT@X,Y,Z[:YAW]
    [--actor-start S] [--actor-end X,Y,Z[:YAW]]] [--trigger X,Y,Z | --on-start | --by-script X,Y,Z [--relative]]
    [--no-line] [--name NAME]
jadestudio-cli cutscene <project> --lines [--search WORDS] | --clips [--room ROOM] | --videos
jadestudio-cli cutscene <project> --mod MOD --room ROOM --list | --show NAME | --edit NAME ... | --remove NAME
jadestudio-cli cutscene <project> --mod MOD --room ROOM --video CODE --trigger X,Y,Z [--with FILE]
```

The line's sound bank is added to the level's bank set (unless `--no-bank`: then the line is silent). A line can be a
sound of a bank your mod adds (Sounds > New bank, Add sound; its **Part** takes only some seconds of a file, e.g. one
line out of a cinematic's whole soundtrack exported with `sound export`).

A cut a script starts, its keys following an object, without a line (The Two Thrones), checked first with
`--dry-run`:

```
jadestudio-cli cutscene <project> --mod MOD --room 900_ThroneRoom --by-script -6.93,251.86,679.0 --relative --no-line
    --path "0.9,-3.6,1.55@0,0,1.35:2.2; 0.5,-2.3,1.5@0,0,1.45:0" --name Summon --fast-forward always --dry-run
```

`--list` and `--show` print these options.

Example, an easter egg on top of an arch (the Dahaka leaps in, the Prince says "No! No no no!", the chase music
starts, then the main menu):

```
jadestudio-cli sound export "<game folder>" sound/english/locstrm.sb0 0x00360003 wav
jadestudio-cli sound new-bank <project> --mod MOD egg --like sound/dahsfx16.sb0
jadestudio-cli sound add <project> --mod MOD egg wav/locstrm_00360003_00360009.wav --trim 26.3,28.6
jadestudio-cli cutscene <project> --mod MOD --room ROOM --name Egg --path "..." --event 0xNEWEVENT --line-start 6.6
    --subtitle "No! No, no, no!" --speaker Prince --actor "120_Main:3100D816@X,Y,Z:YAW" --actor-for 6
    --trigger-on ARCHKEY --music "Dahaka chase" --then-menu
```

## The game's cutscenes

A cutscene of the game opens in the same form: its camera keys, place and trigger box change in place; its line, music,
fades and actors stay. Remove takes it out of the room. Up to 250 parts.

## Limits

- In The Two Thrones' scripted events the Studio places actors; props' events, effects and sounds are not offered.
