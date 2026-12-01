# Enemies and navigation

## Enemies

Enemies appear the way the game makes them appear: a **spawner** names an enemy **template** (an `ACT_` actor of a
technical world, or a variant you made); the spawner makes a copy at each spawn point when the Prince walks into its
trigger zone (or when the room loads). No copy of the enemy itself goes into your room.

- **Create > Spawns & checkpoints > Enemy spawner**: the enemy (or a family), the point, **More spawn points**, the
  trigger zone or "on load". The enemy is chosen from a list (**Choose...**); the point, each further spawn point and the
  trigger zone's box are clicked and dragged in the level view. A spawner holds 5 enemies; more points get another spawner.
- **Families:** each family brings its own retail spawner group and its weapons (WW 13, SoT 3, T2T 10 families with
  a group; the rest use the default group). `enemy <project> --enemy-families` lists them.
- **New enemy variant** (task): an enemy of your own (skin, stats, behaviour, animations). See
  [Textures, models and characters](textures-models-characters.md).
- **Swap a level's enemies** and **Enemy difficulty** (tasks): see [Swaps](swaps.md).
- **Crow flock** (Create, WW): 105_Hall's crows manager with its points and zone.

**CLI:**

```cli
enemy <project> [--mod MOD] (--enemy KEY [--source ROOM] | --family ID) --at ROOM@X,Y,Z
    [--at ...] [--trigger X,Y,Z [--trigger-size W,D,H] | --on-load] [--name NAME]
```

A template that lives in a zone's room needs `--source ROOM`.

## Endless waves

**Choose a kind of fight** sets the numbers in one go (three rounds, endless waves, a steady battle, a big battle); place,
families, name and start stay. The rarer values are under **Advanced**, and the plan follows what you change (**As I
change it**). The battle crowd's **Choose a size** does the same.

An arena where enemies keep coming in waves (Warrior Within and The Two Thrones): **Mod > Create new > Endless waves**
(not in The Sands of Time).

On The Two Thrones the waves, the continuous battle, near-the-Prince spawning, call back, escalation tiers, the
self-heal and the weapons-on-the-ground limit work as below; there are no bosses now and then, and no chase or moving
stragglers near the Prince. The families are the game's own (`enemy --enemy-families`: human-garde, sand-garde,
hunter, ...).

- **Arena:** the room, the centre (type it or **Pick** it in the level view), the spawn ring's radius and how many
  spawn points stand on it. Points that would stand in something or off the arena floor move along the ring.
  **Spawn points of their own** (typed, or **Pick a point** in the level view) are added to the ring's; with the
  ring's count at 0 they are the only ones (`waves --point X,Y,Z ... --points 0`).
- **Waves:** each wave is one or more families with a count (a wave holds at most 12). Add, remove and reorder
  waves; add a family to a wave.
- **Pause** after a wave's last enemy dies (and before the first), **Forever** or a number of rounds, **Escalation**
  (each later round adds enemies to every wave, up to the cap).
- **Start** when the level loads, or when the Prince walks into a box (it goes on when he leaves it).
- **Continuous battle** instead of waves: a number of enemies kept alive (at most 14 with a surge: the game fights 15
  at once and the Prince is one of them; 12 leaves room for other fighters of the level), each death replaced at most
  every few seconds (faster while fewer than half are up), the waves' families in turn (each count a share), a surge of
  more every so many kills. Each enemy comes from a free spawn point far from the Prince (never nearer than a distance
  you set while a further one is free). Four of them at a time close in on the Prince, one strikes at a time; the rest
  wait around him.
- **Enemies run for the Prince** (on by default in a continuous battle): each enemy goes for him as it appears,
  wherever he is, as the game's boarding and throne-room spawns do. Off, an enemy looks for him only a few metres ahead.
- **Appear near the Prince, out of view** (on by default in a continuous battle): each enemy appears at a set distance
  from the Prince (14-24 m; bosses 20-28 m) on open walkable floor with a path to him, outside the camera's view, so
  enemies reach him within seconds and none pops in on screen. Where no such place is found, the spawn points are used.
- **Bosses now and then** (continuous battle): the Brute (or the Thrall, the Brute in another look: one of the two), one
  at a time, every so many kills and/or every so many minutes. The others keep coming while it lives (or set how many
  fewer).
- **Call back after** (continuous battle, off by default): when nobody dies for that long, the enemies that appeared
  furthest from the Prince are called back and come again near him, so none stands stuck behind a wall for ever.
  A called-back enemy is woken again by its spawner and comes back without its weapon, so leave it off for armed enemies.
- **Self-heal** (continuous battle, on by default): an enemy its spawner holds that is dead but never let go, out of
  the fight, further than **Far** from the Prince or more than 2 m off the arena floor for **After** seconds in a row is
  closed (the game's own deactivation: it dissolves) and another comes; **No kill for** closes the enemy furthest from
  the Prince when nobody has died for that long. **Move stragglers near the Prince instead of closing them** (with
  near-the-Prince spawning, not on The Two Thrones) moves such an enemy to a free point near him, out of view, and sends
  it at him. On The Two Thrones the self-heal takes the enemy off its spawner's count only.
- **Squads** (continuous battle): families kept out of the rotation that come as a squad, one squad at a time, **Between
  squads** seconds apart. `--max FAMILY:N` keeps at most N of a family alive at once, the boss too.
- **Chase beyond** (continuous battle, with the self-heal and the charge; not on The Two Thrones): once a second every
  enemy further than that from the Prince is sent at him again, so they follow when he runs.
- **Most weapons on the ground** (continuous battle): every dead enemy drops its weapon, and the game takes it away only
  after 30 s with the Prince 10 m off; past this number the oldest goes at once (each weapon on the ground costs physics
  and script time in a long battle).
- **Escalation tiers** (continuous battle): every so many kills (50 by default when on) the tier rises; enemies
  spawned from then on, bosses too, get more hit points (25 % a tier) and deal more damage (15 % a tier), up to a
  number of tiers. Their stun thresholds rise with their hit points, so they stay killable.
- With the game's script log on, the play log lists every spawn: its family, whether it appeared near the Prince or at
  its spawn point, how far, and how many were alive.
  The Sand Griffin, Mahasti and Kaileena are placed once with Create > Boss arena: their fights are tied to their own
  arenas and cut-scenes.
- Make it again after placing props or importing pieces on the field: the arena makes its navigation grid again from
  what stands there now. The level check says when the grid is older than what was placed since ("grid out of date").
- Nothing spawns while a cut-scene holds the game: with **Start when the level loads**, the first enemies come once the
  level's intro has played (plus the start delay).
- More spawn points: the ring, plus points of your own at the field's edges (behind ruins, where the Prince does not
  see them appear).
- **Plan** shows what is made; **Preview in the view** draws the centre, the spawn points and the box. **Make** writes
  it as one undo step. The mod's arenas are listed at the top: **Edit** loads one into the form (Make writes it again
  and its earlier objects leave the room), **Remove** takes it out.

What it makes: for each family of a wave a spawner copied from the family's retail group (with its weapons), which
only the arena starts; a director (a script zone running a wave script) that asks the wave's spawners for their
enemies, waits until all are dead, pauses and goes on; a navigation grid at the arena floor's height, bounded to the
arena, when none covers it or the one there lies more than 0.5 m off the floor; the families' worlds and the Brute's
fight kit in the level's list.  A dead enemy stays in memory (still,
unseen) until the level is left, as in the game's own endless fights: a very long battle grows slowly.

The level check names an arena whose director or spawners are missing, a spawn point no grid knows, a grid whose
height is off the arena floor, and a family's world the level does not list.

**CLI:**

```cli
waves <project> --room ROOM --centre X,Y,Z [--local] --radius R --points N --wave pirate:4
    --wave disciple:3,initiate:2 ... [--pause S] [--rounds N|forever] [--escalate N]
    [--on-load | --trigger X,Y,Z] [--name NAME] [--edit]
    [--mode continuous --alive N --interval S --surge-every K --surge N --min-distance M]
    [--no-charge] [--boss brute --boss-every K --boss-minutes M]
    [--spawn near-player|points --near A,B --boss-near A,B] [--recall S]
    [--tier-every K --tier-hp P --tier-damage P --tier-max N]
    [--self-heal S [--heal-far M] [--heal-idle S] [--heal-relocate] | --no-self-heal]
    [--squad FAMILY:N,...] [--squad-every S] [--max FAMILY:N] [--chase M]
    [--ground-weapons N]
waves --list
waves ... --show NAME
waves ... --remove NAME
```

### Results screen (Warrior Within)

**Results screen** beside an arena of **This mod's arenas**: when the run ends the screen goes black and shows the
run's numbers, then two choices: **Retry** (the level's checkpoint again; the numbers start over) and **Main menu**.
Up / down or the stick chooses, jump confirms.

- **The run ends** when the Prince dies (the results come instead of the Game Over page; a fall out of the world still
  brings the Game Over page) and/or after a cutscene of the arena's room made with "back to the main menu" afterwards
  (the results come instead of the main menu).
- **Numbers shown:** enemies killed, bosses killed (arenas with bosses), the highest tier (arenas with tiers), the time
  survived in hours, minutes and seconds (from the first playable moment after the level's load to the death or the
  cutscene; cut-scenes and the pause menu do not count), the longest streak of kills without losing life.
- The titles (after a death, after the cutscene), the two buttons' words, and if you want one a line under them (none by default).

The labels stand in one column and the numbers in another. After making the arena or the cutscene again, **Make it
again** here too, so the screen matches.

```cli
results <project> --arena NAME [--stats kills,bosses,tier,time,streak] [--no-death]
    [--cutscene NAME] [--title-death T] [--title-end T] [--retry T] [--menu T] [--hint T]
    [--replace]
results --list
results ... --remove NAME
```

## Battle crowd

Two factions fighting round an area, so the Prince's own fight stands inside a big battle (Warrior Within and The Two
Thrones): **Mod > Create new > Battle crowd...** (a guided task; Create's Battle ambience is its sound).

On The Two Thrones the groups are the fights of its opening (100_Quai): a Babylonian soldier against a guard, three
kinds (*Sword fight* 2.5 s, *Slower fight* 2.9 s, *Quick exchange* 1.8 s; every group of a kind moves in step). The
guard's blade is an object of its own, copied with each group. Their sounds are the ones their animations play, as in
the game, and the banks those come from join the level's bank set. **Heard** *none* takes the groups' sound keys out;
*near* is played as *all* there, with a note (The Two Thrones' sound events have no fade that would keep a sparse pick
near its group); the fighters' voice lines are Warrior Within's only.

The groups are the ship fights of the game's opening (010_Deck): a soldier of the Prince's crew trading blows with a
pirate. They only fight each other: they take no place in the Prince's fight (the game fights 15 at once, the Prince
included, and a crowd takes none of those places), the Prince cannot lock on to them, and he and his blade pass through
them.

- **Area:** the room and a ring round a centre (type it or **Pick** it in the level view) from an inner to an outer
  radius, a box, or a band along a line. On a ring the groups crowd the inner edge and thin out outward (**Crowded at
  the inner edge**: 0 spreads them evenly).
- **Groups:** how many (two fighters each; 24 is a strong crowd, more than 40 costs frame time), which kinds:
  - *Sword duel*: a 3.3 s loop with its own fight sound;
  - *Long duel*: a 3.9 s loop, silent;
  - *Short clash*: a 2.3 s loop, silent; every group of this kind moves in step;
  - *Three exchanges*: three exchanges in turn with sword clashes; every group of this kind moves in step.
  Each group is turned at random; each duel starts at its own point of its loop, so neighbours are not in step.
  **Spacing** keeps groups apart; **Max slope** how much a group's floor may rise or fall across it (`--max-slope`);
  **Seed** places them again.
- **Kept clear:** boxes and a path (the Prince's way from the start to the arena, with its width). The room's starts,
  checkpoints and doorways are kept clear too. A group stands only on flat, walkable floor with room round it.
- **Their fight sounds:** the clashes come from the groups themselves (heard within about 13 m); the banks they play
  from are added to the level's bank set. **Heard**: *near* (the default) plays a clash or a fighter's grunt or shout now and
  then instead of every loop's: one loop in four, a random pick of the game's clash samples and the voices of the
  opening ship's battle, never the same twice in a row, with rests between, at its **Level** (0.6 by default, about -4
  dB), loud only close by (-7 dB at 7 m, -14 dB at 15 m, silent past 30 m). The
  long and short duels, whose clips play nothing, get a sound emitter each playing such clashes as often (the
  battle ambience "<crowd> group clashes", made again and removed with the crowd);
  *none* takes the groups' sound keys out; *all* keeps every loop's clash as the game wrote it, which the game plays
  at the same loudness at any distance (every group of the crowd heard everywhere). The setting is the room's: the
  groups of every crowd in the room share their clips.
  For a battle heard all round, add a battle ambience at the crowd (Sounds > Music and ambience > Battle ambience,
  At crowd).
- **Plan** shows what is made; **Preview in the view** draws the ring, what is kept clear and each group (its two
  fighters, coloured by kind). **Make** writes it as one undo step (a large crowd takes a few minutes). The mod's crowds
  are listed at the top: **Edit** loads one into the form (Make writes it again and its earlier groups leave the room),
  **Weapons** says whether each fighter holds its sword, **Remove** takes it out.
- **Swords:** every soldier and pirate holds a sword in its right hand.

The level check names a crowd whose objects are missing from the
room, a crowd fighter without its weapon (Edit the crowd and Make it again), a world its groups need that the level
does not list, and a bank of their sounds the level's set lacks (with a
fix). With a crowd carrying its own sounds, a battle ambience ring round the same area can go: **Sounds > Music and
ambience > Battle ambience > Remove it from the room** (`sound ambience <project> --room ROOM --remove`).

**CLI:**

```cli
crowd <project> --room ROOM --ring X,Y,Z --inner R --outer R [--local] [--count N]
    [--groups KIND,...] [--keep-clear X0,Y0,X1,Y1]... [--keep-path X,Y;X,Y [--path-width W]]
    [--spacing M] [--seed N] [--name NAME] [--edit] [--sounds near|none|all]
# its recorded settings, only the sounds changed
crowd <project> --name NAME --edit --sounds near
crowd --list
crowd ... --show NAME
crowd ... --weapons NAME   # each fighter's sword
crowd ... --remove NAME
crowd --groups   # the kinds
```

## Navigation grids

Enemies walk on grids only: 1 m samples over the floor, one height per grid. **Without a grid enemies stand still**,
and WW / T2T spawners that need one refuse to start. Empty and Blockout zones get a grid; copied levels keep theirs.

In the level view: **Room > Enemy navigation...**

- **Show navigation**, **Generate** (from the room's collision; **Generate a grid here**, **Grids where enemies
  stand**), **Paint** walkable / blocked (one undo step per stroke).
- **Link grids** (grids at different heights, where an upper floor ends in a drop over a lower one within 3 m).
  Retail pairs exist only in SoT, where only the player-slot-1 object crosses them.
- **Drop ring** (T2T only, off by default): code 4 where the floor ends in a drop, as retail's rooftop rooms do.
- **Around the picked point** with a radius and a height band: Generate and Generate a grid here flood from the
  picked point only, stop at the radius, and leave floors more than the band above or below it out. On a wide open
  zone this keeps the grid's single height at the floor the enemies fight on instead of the hills around it (an
  unbounded flood climbs every hill and its height comes out above the plain: enemies float or sink).

**CLI:**

```cli
navigation <project> --room ROOM --list | --generate [--seed X,Y,Z]
    [--new-grid | --replace KEY] [--drop-ring] [--box X0,Y0,X1,Y1 | --radius R] [--band M]
    | --link | --remove KEY
nav-paint <project> --room R --box X0,Y0,X1,Y1 --code walkable|blocked
```

## Patrol networks

A patrol network is a route of nodes an enemy walks.

- **Generate network** (Enemy navigation...): from the picked point (else where the view looks), shape **loop**
  (SoT / T2T default), **chain** or **both ways** (WW default), the number of stops. Nodes go on walkable floor;
  edges only where the line stays on walkable floor.
- **Draw a network:** click the nodes in the level view and drag them; while drawing, click a node to go on from it (a
  fork), then another to join them; the same pair again takes the edge out. The first node is the root. **For** makes it
  a patrol, a Dahaka chase or a Dahaka leap; **Exact values** holds the same network as text.
- **Name the root:** pick the network, a spawner and a slot: the enemy of that slot appears on the root and
  patrols the network.
- **Move nodes:** drag a node's cross in the level view; edges that leave walkable floor are named.

**CLI:**

```cli
navigation <project> --room R --network [--at X,Y,Z] [--shape loop|chain|both-ways]
    [--stops N]
navigation ... --enemies
navigation ... --name-root SPAWNER [--node KEY] [--slot N]
navigation ... --move-node KEY --to X,Y,Z
```

## Limits

- The Sands of Time's path-cost codes are not generated.
- The Empty template's retail floor has rim-only collision; Blockout zones use your own floor.
