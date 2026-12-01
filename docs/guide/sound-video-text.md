# Sound, video and text

## Sounds (the Sounds panel)

- Browse banks and events, play and export them, **Replace** a sample, **Add sound** (a new event), **Revert**.
  The quick way is Mod > Change the game > Replace a sound or music... (its page opens the Sounds panel). View >
  Sounds panel opens a
  section directly (Zone banks, Music and ambience, Sound of another game, Reverb and occlusion).
- **Every Replace reads a file the same way** (the Sounds panel's Replace..., the task Replace a sound or music, Music and
  ambience's Replace with a file, Whole level music, and the commands `sound replace`, `simple sound`, `sound music
  --replace`): WAV,
  OGG, FLAC or MP3, resampled and encoded like the sound it replaces. The same options everywhere: **Keep Vorbis**
  (WW, on by default: an .ogg stays a Vorbis sound, the file as it is; --no-vorbis turns it off), **Volume** (a
  gain on the file's sound) and **Part** (from, to seconds, faded in and out). A kept .ogg takes no volume or part
  (the Studio cannot encode Vorbis): untick Keep Vorbis to apply them. SoT and T2T decode an .ogg.
- A multitrack (layered music: its tracks are cut into chunks and woven together in one stream) has **Replace this
  track...** on its row: pick the track (from 0, as Export WAV names the files _t0, _t1...) and a file. The file is read
  like every Replace, resampled to the track's rate and channels, padded with silence or cut to the track's length;
  the other tracks stay as they are. Only The Sands of Time has multitracks (five). Replacing the same track again
  replaces the earlier file; Revert
  takes it out.

  ```cli
  sound replace-track <project> --bank B --event 0xID --track N --with FILE [--volume G]
      [--trim S,E]
  ```

- **Event values** (select an event, or **Values** on a sound the mod adds): **Volume** (dB of the sound it plays:
  0 as recorded, -96 silent; other events playing the same sound change with it), **Pitch** (1 as recorded; play
  events only), **Full volume up to** and **Silent beyond** (metres; -2: the game's default roll-off, -1: no limit),
  **Priority** (who keeps a voice when too many sounds play) and **Loop**. **Set the values** is one undo step with a
  Changes row; one edit per event, a later one merged into it; **The game's values** takes it out. A game bank's
  edit ships as a granular patch when the bank allows it. The mod's own sounds can be **Rename**d (a new id free in
  every bank) and **Delete**d; the game's keep their ids and cannot be deleted (scripts and objects play them by id:
  silence one with Volume -96).

  ```cli
  # without a change it prints the values
  sound event <project> --bank B --event 0xID [--set volume=-6] [--set pitch=1.2]
      [--set min=3] [--set max=40|default|none] [--set priority=N] [--set loop=on|off]
      | --reset | --rename 0xNEW | --delete
  ```

- Full mode: **Replace whole bank...** (a .sb0 of this game) and **Add stream file...** (.ss0, or .ls0 for voices).
- **Zone banks:** which banks a level loads (its bank set). Add / remove a bank, "Same as level", remove the set.
  The level check names a sound whose bank the level does not load, with an Add-the-bank fix.
- **This mod's new banks:** a bank new to the game, built when the mod is built and registered in the game's sound
  catalog. Name length: SoT 11, WW 32, T2T 3 characters.
  **Add sound** with a **Part** (from, to seconds; `sound add ... --trim START,END`) takes only those seconds of the
  file, faded in and out: one line out of a cinematic's whole soundtrack (`sound export`). A new bank's sound takes its
  event's id as its sample id, so its subtitle (found by the sample id) never shows on another bank's sound.
- **Sound of another game:** the samples an event of another game plays, decoded and added as new sounds of a
  bank of this game. A sound that picks at random among its samples, or plays them in a sequence, keeps doing so: a
  new sound of that kind plays the new samples (the bank is then shipped whole). Tick **Each sample as a sound of its
  own** (`sound import --each`) to get the samples only. Chained, switched and multitrack events are not imported.
- **Level music and ambience** (Mod > Create new; the task beside the level view): the whole-level music, battle ambience,
  fires heard, enemy sounds and fight one-liners of the open level, the same sections as below. The music zone's box, the
  ambience's ring and the fires' distances are dragged in the view. **Show > Sound ranges** draws how far each emitter is
  heard and **Show > Listen** plays them from the view's camera.
- **Music and ambience:** a level's WW music zones and ambience sectors, or T2T sound triggers, with their events.
  **Pick** another event (its bank joins the set) or **Replace with a file**: what the level's own music zones and
  triggers that you tick play. The Sands of Time has none. Whole level music (below) is the other way: one
  music every checkpoint starts, whatever zones the level has.
  - **Whole level music** (WW; Create > Effects & sound > Level music opens it in the Level music and ambience task):
    one music for the whole level. A music
    zone over the whole level (named ..._SND_LevelMusic) starts it as the Prince stands in it from the start, as the
    game's own music zones do, and every checkpoint keeps it as the area's music; a looping theme plays for as long
    as he is in the level. Setting it again changes that zone's music. Choose it from Warrior Within's music, named by where
    the game plays it (Fortress fight, Brute fight, Sword fight, Boss fight, Dahaka chase...; **Play** to hear it, the
    list shows each one's length and whether it loops), type an event id, or give a file (WAV, OGG, FLAC or MP3; an
    `.ogg` is kept as Vorbis while **Keep Vorbis** is on; **Loop** makes it loop for ever): a new sound of the mod's
    bank, in the level's bank set. **Also a music
    zone** adds a box at a point that starts the same music when the Prince walks in. **Take it out** empties the
    checkpoints' music and the zone's. Each is one undo step with Changes rows. A checkpoint copied from the game
    keeps its other sounds (ambience, reverb); its "music update" slot takes the level music. The music plays at the
    game's music volume (the options' Music slider) times its own **Volume** (0.5 by default, -6 dB, so the battle is
    heard under it; 1: as the game has it): the music's theme is copied in its bank with that gain (the bank ships whole
    with the mod), the game's own stays as it is for its other levels. A file's samples are scaled instead (not a kept
    `.ogg`). The music stops or changes where another
    music zone, a boss or a cutscene plays its own.
  - **A playlist of themes** (Whole level music; `sound music --whole-level --playlist`): tick several themes (**The fight
    themes** ticks Warrior Within's fight music) and choose the **Order**: Shuffle plays every theme once a round in a new
    order, Random any theme each time; neither plays the same one twice in a row. Each theme plays through once, its
    ending too, then the next starts; the level starts on a random one. Two of the game's fight names play the same
    music as another (Brute fight as Mechanical tower fight, Library hall fight as Sword fight): the second of a pair is
    left out, so the fight themes are seven pieces of music, about 14 minutes a round. **Volume** works as for one theme.
    The Sounds panel and `sound music --whole-level` show the playlist the level has.
  - Warrior Within has no fight music that starts by itself when enemies attack: the game places a music zone at each
    arena. For a level that is one long fight, give it a fight theme, or a playlist of them, as its whole level music.
  - **Battle ambience** (all three games, each from its own fight sounds; Create > Effects & sound > Battle ambience opens this
    section): a battle heard in the distance. With
    **battle-rhythm** (the default) each looping sound (60 s) swells and falls over 20 to 60 s: sword clashes come in
    clusters and stop, shouts, roars and war cries thicken at the swells, a death cry now and then, a low rumble under
    it all; every sound is far, soft and darker, drawn from 44 of the game's samples so that none follows itself.
    **Level** sets their loudness (0.5 sits under the Prince's own fight), **Intensity** how far the swells rise,
    **Density** how many sounds a minute (about 30 at 0.5), **Clashes** the share of sword clashes (0: none, 0.35 by
    default: a few short clusters, 1: heavy clusters), **Everywhere** one more bed heard the same everywhere (not
    placed) at that level (0.3 by default; 0: none), so the battle is always there under the music while the placed
    ones give it directions. **Height**, **Reach** (how near the Prince must come), **Beds**, **Seconds** (each bed's
    loop), **Seed** and **From the zone's origin** are the CLI's `--height --reach --beds --seconds --seed --local`;
    **Render the beds to the folder** writes the beds as WAVs with their timelines (`--render DIR`).
    **At crowd** (a list of the mod's crowds): the emitters stand at the clusters of a battle
    crowd's groups, so the sound comes from where the fights are seen (heard at full volume within 12 m, then fading);
    without a crowd, in a ring round a point. The older even mixes (battle, clashes, cries) are still offered.
    **deck-battle** (the default in the panel) uses the sounds of the opening ship's battle: the fighters' grunts,
    war cries and death cries, the pirates' blows and the deck's kill cries over the clashes, with **Voices** (0.85)
    putting the people in front, and its everywhere bed at 0.8, so the battle sits about 5 dB over level music at
    Volume 0.3.
    **Preview** plays one and says how many sounds a minute it holds. A battle ambience has a **Name**: **Make it again**
    replaces it, **Remove this battle ambience** takes its emitters and sounds out.
    On Sands of Time the beds mix the Prince's block and blade clashes, the sand guards' and sand men's shouts, the
    sand hero's roars and the sand creatures' death cry; on The Two Thrones the Prince's block clashes and sword sparks,
    the guards' shouts, the brute's roars and the enemies' death cry. There each bed's sound carries its own reach
    (full volume within 12 m of its emitter, then fading), as those games' sounds do. deck-battle uses the same sounds
    with the voices up.
  - The level check notes a level of the mod that plays no music, and warns when the level music's bank is not in
    the level's bank set (with the fix). On The Two Thrones it looks at the level's sound triggers the same way; on
    Sands of Time, whose music is started by scripts, it says on a new level that the music is not checked.
  - **Fires heard**: looping fire sounds at the fires of a room, found by a part of their names (all of them,
    or those within or beyond a distance of a point). *crackle* is the game's torch fire (full within 3 m, silent
    past 25 m); *bonfire* is the burning ship's fire (full within 8 m, silent past 70 m), for big fires heard from
    afar. Or **At points** (typed, `X,Y,Z;X,Y,Z`). **Of**, **Within**, **Beyond**, **Up** (metres above each object),
    **From the zone's origin**, **Full** and **Silent** are `sound fire`'s `--of --within --beyond --up --local --full
    --silent`; **Add the fires' sounds** places them. The set has a **Name**: making it again replaces it,
    and it can be removed like a battle ambience. The fire's bank is added to the level's bank set. Each game plays its own
    fire loops, the ones its torches and fires play: Sands of Time's wall torch and hanging-fire loops, The Two Thrones'
    torch loop and its longest large-fire loop. A loop that carries its own reach keeps it.
  - **Enemy sounds** (all three games): each enemy kind plays its voices, footsteps and blows from banks of its own.
    **Check the enemies' sound banks**
    lists the kinds the level spawns or shows whose banks the level's bank set lacks; **Add them to the level's set**
    puts them in. The level
    check warns about them too ("enemy sounds", with the fix). Without them, those enemies fight in silence.
  - **Fight one-liners** (Warrior Within): in a fight the Prince calls out now and then, and the enemies taunt him when he is
    in trouble, call to each other when two of them face him, and cry out when stunned or nearly dead. The game
    plays these lines only when the level has a dialog bank, an object that hands the game's voice lines to the
    level's dialog manager. **Add the fight one-liners** copies one from a game level (**From**: 045 or 020 for
    the Prince, pirates, disciples, initiates, silhouettes, brutes and thieves; 010 for the ship's, with Kaileena)
    into the level's main room and puts the voice lines' bank (LOCSTRM) in the level's bank set, as one undo step.
    **Check the voice lines** says what the level has. Making a crowd or an enemy spawner (a wave arena too) adds
    the bank by itself when the level has none, and the level check warns ("voice lines silent", with the fix).
    The Sands of Time and The Two Thrones have no fight one-liners.
- WW: an `.ogg` is kept as a Vorbis sample (Add sound's codec "Vorbis", `--vorbis`). A WAV cannot become Vorbis. SoT
  and T2T take no Vorbis.
- **Reverb and occlusion:** the game's reverb environments (SoT 111, WW 11, T2T 11), one row each with every value
  the game stores; type a value and leave the field to change it (one undo step, a Changes row; edited values are
  green). Setting the game's value back takes the edit out. **Copy** adds an environment under a new id.
  **Find where they are used** lists the sound events that switch to each environment and how many levels load
  them. Hover a column for what it does and its range; values outside the range are refused.
  - How reverb is chosen: a sound event of the reverb kind switches the listener to the environment with its id (0
    turns reverb off). The switch blends over about one second. Reverb is heard only with the game's Reverberation
    option on. A copy is heard once a sound event selects its id.
  - What you hear change: **Room** (overall reverb level, in millibels: 100 mB = 1 dB, -10000 is silent), **Room HF /
    LF** (the reverb's highs / lows), **Decay time** (tail length, 0.1 to 20 s) and its **HF / LF ratios**,
    **Reflections** and **Reflections delay** (the first echoes), **Reverb** and **Reverb delay** (the late tail),
    the **pan** directions of both, **Diffusion** (lower is grainier), **Echo** and **Modulation** time and depth,
    the **HF / LF reference** frequencies, **Room rolloff** (the reverb fading with distance) and the **Limit HF
    decay** flag. **Size** only sets the echo density: every size above about 2.5 m sounds the same. **Air
    absorption HF** is barely heard (the engine keeps at least 0.892 of the level). The "scale ... with size" flags
    are kept but not used (Show the flags the engine ignores).
  - **Occlusion and obstruction** (WW, T2T): the obstruction ratio (the share of obstruction applied to low
    frequencies, 0 to 1) and the occlusion materials table (occlusion in millibels, LF / room / direct ratios; T2T
    adds a gain in dB). These values are kept but not heard.
  - These edits are in play-tests (the play-test's Sound folder carries the edited sound project). A `.jtmod` cannot
    carry them: revert them before you build one.

### Sound commands

Samples, events and banks of the mod:

```cli
sound replace <project> [--mod MOD] BANK EVENT FILE [--no-vorbis] [--volume G] [--trim S,E]
sound replace-bank <project> BANK FILE.sb0
sound add-stream <project> FILE
sound event <project> --bank B --event 0xID ...
sound add <project> BANK FILE
sound revert <project> ID...
sound new-bank
sound banks
sound import --from GAME
simple <project> sound ...
```

Music, ambience and the level's banks:

```cli
sound music --level L
sound music <project> --level L --whole-level --pick NAME|0xEVENT
sound music ... --replace FILE [--loop] [--no-vorbis]
sound music ... --remove
sound music ... --box X,Y,Z --room ROOM [--size W,D,H]
sound music --list-curated [<project>]

sound ambience <project> --room ROOM --centre X,Y,Z [--local] --radius M [--count N]
    [--preset battle|clashes|cries]
sound ambience <project> --room ROOM --at-crowd NAME --preset deck-battle [--voices 0..1]
    [--everywhere 0..1] --name NAME [--edit]
# the room's battle ambience emitters out
sound ambience <project> --room ROOM --remove

sound fire <project> --room ROOM --near-names TEXT [--of X,Y,Z] [--within M | --beyond M]
    [--kind crackle|bonfire] --name NAME
sound enemy-banks <project> --level L [--family NAME] [--dry-run]
sound dialog-bank <project> --level L [--from 045|020|010] [--at X,Y,Z] [--dry-run]
sound zone <project> --mod MOD --level L [--add BANK] [--remove BANK]
```

Reverb and occlusion:

```cli
# sound <project> --environments ... is the same command
sound reverb <project> --environments [--uses] [--set INDEX FIELD=VALUE]...
    [--add-copy INDEX [--id N]]
sound reverb <project> --occlusion [--set INDEX FIELD=VALUE]... [--obstruction-ratio X]
sound reverb --fields   # the value names, units and ranges
```

The game's own banks, read only:

```cli
sound list|events|export <game folder>
```

## Videos (the Videos panel)

Replace a game video (or a gallery still) with your file.

```cli
video <project> --list | --replace TARGET --with FILE | --revert ID
simple <project> video TARGET FILE
```

A video can also be played by a trigger box: see [Cutscenes](cutscenes.md). **New video** adds a file the game does
not have under a cinematic code (WW `CINE/CINE1500.bik`, T2T `CINE/P3C_150.bik`, SoT `Cine_150.int`; an .mp4 is fine):
a trigger with that code plays it. It ships as a new game file (`video --replace CINE/CINE1500.bik --with FILE`).

## Text (the Text panel)

- Menu text, tutorial hints and subtitles (with a cue editor), archive text, a new language.

  ```cli
  text <project> --list [--kind menu|tutorials|subtitles]
  text <project> --menu KEY | --tutorial KEY  --set TEXT | --revert
  # a subtitle line and the cue editor's edits
  text <project> --subtitle KEY | --line N  [--time-in-cues] [--add-cue] [--remove-cue N]
      [--cue N --start S --end S] [--speaker] [--set TEXT]
  text ... --add-language NAME [--copy-of LANGUAGE]
  ```

  `--languages DIR` names the folder holding openjade's Languages folder when it is not in the game folder.

- Archive text: the game's own string tables, one file per table and language. A project unpacked without them shows
  **Add archive text views** (they go into your mod; every world repeats the tables, so a project unpacked with one
  folder per room takes a long time: pick the tables with `text <project> --archive --add-views --keys KEY,...`), or
  unpack again with the Unpack dialog's **Archive text** option (`unpack ... --flat --text`).

  ```cli
  text <project> --archive --list [--table T]
  text ... --set TABLE:ID=TEXT [--language L]
  text ... --add-entry TABLE
  text ... --remove-last TABLE
  ```

- Mod > Change the game > Change a text... for one string.

  ```cli
  simple <project> text KEY TEXT [--tutorial] [--language L]
  simple <project> texts QUERY
  simple <project> text-revert KEY
  ```

- Cutscene subtitles are written into the mod's English subtitles by the Cutscene task.
- Create > Text: Menu text, Tutorial line, Subtitle line.

Text and video edits are shipped in the `.jtmod` and staged for Play (openjade reads `Languages/<Name>/<Kind>/mods/`).
