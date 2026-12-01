# Bosses and story sets

## Boss arena (Create > Boss arena)

A retail boss's whole working set (its spawner, intro and after-fight cutscenes, markers, trigger zones, props)
is copied into your room with new keys, the boss's marker at the point you choose. The level lists the boss's world.
Objects of other rooms the set needs are copied too, and every value names the copies.

| Game | Bosses |
|---|---|
| WW | Shahdee (deck, Sacrifice Room), Kaileena (Throne Room, Central Hall 2nd / 3rd; her summoned guards come with her), Griffin, Dahaka final |
| SoT | Vizier, Sand King wave |
| T2T | Twins, Klompa, Mahasti, Vizier (with their speed kills and cameras) |

Settings: **Boss** (auto = the game's first), **Intro** (retail, animation, none), intro animation, skip intro,
spawn mode, **After the fight** (retail or none; a change of level is always left out).

**CLI:**

```cli
create <project> --what boss-arena --into ROOM@X,Y,Z [--local] --set boss=ID
    [--set intro=...] [--set after=none]
create --describe boss-arena   # lists the ids
```

The fight needs a navigation grid where the boss stands: generate the room's navigation afterwards. Left out on
purpose: WW's GP710 story manager, SoT's sand vision and monster-room portal, the T2T Vizier's teleport. No boss has
throw-target data in the trilogy.

## Boss fight (Mod > Create new > Boss fight)

A boss of your own design: one enemy of a family with more health, or what a spawner of the room spawns (a boss arena's,
one with a character of yours). Choose it, drag where it stands and the ring in which the fight starts, then say what
happens **as it starts**, **at so much of its health** (phases) and **when it is beaten**: the same actions as
[Event rules](scripts-behaviours.md#event-rules-when--do--without-code). One undo step; the fights are listed, changed
and removed. It works
in all three games, in levels of the game and in your zones.

**CLI:**

```cli
boss-fight <project> --name NAME --room ROOM (--family ID --at X,Y,Z | --spawner KEY)
    [--start X,Y,Z@M] [--health PERCENT] [--on-start ACTION]... [--phase PERCENT ACTION]...
    [--on-beaten ACTION]...
boss-fight ... --list
boss-fight ... --remove
```

## Boss health bar (Inspector > Behaviour > Boss health bar)

The game's own boss bar (the one Mahasti and the Vizier have: a frame, a bar sized by HP against a max HP, a flash on
every hit) over any character of your mod while it lives. Select the character in the level, open Boss health bar in
the Inspector's Behaviour section, give its max HP (and, when the game gives none, the variable its scripts lower when
it is hit), Plan, then Create. One undo step:

- the character's behaviour gets a variable bossBar, set to 1 on this character only;
- each main() of the behaviour takes the bar's slot while bossBar is set and the slot is free;
- the behaviour's own calls that switch the HUD off or on are skipped while bossBar is set, so the HUD stays on (the
  T2T Sand Prince switches it off in the throne room);
- the manager that answers the bar's questions (T2T Actors_Manager, WW Combat_Manager) gets the character's HP and
  max HP where it has none, in every room that holds a copy of its script, all copies alike;
- with an HP variable named, the character starts with it at the max HP.

Only characters the manager passes queries on to can have a bar: the enemies and bosses the Prince fights ("Characters
that can have a bar" in the dialog lists them). The max HP is one number per behaviour. One character holds the bar at
a time; the next takes it once the slot is free. T2T's Brute never shows one (the game leaves it out). Remove the bar
takes it off the character, and the lines the Studio added leave the scripts once no other character of the behaviour
has one. The Sands of Time has no boss bar.

The level check reports a character whose scripts take the bar while the manager does not list its behaviour, gives no
HP or max HP for it (the bar would be drawn far too wide), or answers differently in its copies.

**CLI:**

```cli
boss-bar <project> --room ROOM --object KEY --max-hp N [--hp-variable NAME]
boss-bar ... --remove
boss-bar ... --show
boss-bar <project> --list   # lists the behaviours that can have a bar
```

## Story sets (Create > Story set)

| Set | Game | What it is |
|---|---|---|
| ww-life-upgrade, -045 ... -425 | WW | the nine life-upgrade walls; **Life upgrade** setting (`reward=` retail, auto or a bit 1..256) picks the bit (auto: the first bit no wall of the mod grants) |
| ww-ending, ww-ending-dahaka | WW | Kaileena's Central Hall fight and its ending; the Dahaka ending |
| t2t-ending | T2T | the final Sand Prince fight and its scene |
| t2t-chariot-race, t2t-chariot-enemy | T2T | a chariot race's start, an enemy chariot zone |
| t2t-life-upgrade-statue | T2T | the life-upgrade statue of 810_LU_STATUE with its sound trigger and its glow and tunnel sound actors (copied from the level's sound world, so the statue's sounds are wired to the copy) |
| t2t-life-upgrade-statue-310, -420, -520, -630, -720 | T2T | the other five life-upgrade statues (310_LU_Statue, 410_LINK_420_LU_STATUE, 520_LU_Statue, 630_LU_Statue, 720_LU_Statue), each with its level's sound trigger and its fountain, glow and tunnel sound actors. 720's statue names no sound trigger in the game: its trigger and actors are copied as they stand beside it |

The Sands of Time has no story set.

```cli
create <project> --what story-set --into ROOM@X,Y,Z --set set=ID [--set reward=auto]
create --describe story-set   # says which bit grants what
```

## Time portal (Create > Time portal, WW)

A copy of TimeGate_Tools' time warp whose table points at your destination room: `create --what time-portal --into
ROOM@X,Y,Z --set to=ROOM2 --set land=KEY [--set era=past|present] [--set fountain=N]`. Both rooms stay loaded: to
hide the other era, make each era a visibility room with no portal between them (Level setup > Rooms, in a game
room or a zone's own room). Warrior Within only.

## Story items of the Level kit

- WW: become the Sand Wraith, back to the Prince, Sand Wraith worlds load / unload.
- T2T: to the Dark Prince, back to the Prince, water turns him back.
- SoT: Farah snipe point, hole, teleport point, goal zone; the SoT ending (end video, credits).
- WW: Dahaka chase (with leaps), tentacles, water curtain (Chase row). Placing a chase also writes the chase net's patrol
  network into the room and lists it there (same undo step), so the level check no longer reports "patrol network not
  loaded" for it.

## Player start (Level setup > Player start)

What the Prince starts the level with. WW: powers, sand tanks, life, sword, secondary weapon. SoT: the Dagger of Time,
sword 0-3, sand tanks 4-10, power tanks, life. T2T: powers 0-4, tanks 3-6, life 0-6, primary (sword, Dagger of Time,
King's sword) and secondary.

```cli
level <project> --mod MOD --level L --loadout [--powers ...] [--tanks ...] [--life ...]
    [--sword ...] [--dagger yes|no]
```
