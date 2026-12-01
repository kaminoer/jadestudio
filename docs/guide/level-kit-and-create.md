# The Level kit and Create

Two ways to add things to a room:

- the **Level kit** copies a retail group that already works (a swing bar, a trap with its trigger zone, a crank
  and the gate it opens) with new keys;
- **Create** makes a new, clean object or resource: every value at the game's default, nothing linked, new keys.

## The Level kit (Prefabs panel > Level kit)

Mod > Create new > Place from the Level kit... opens it. Pick an item, then **Place** (or **Preview**) where the level
view looks, or click in the level view. **From the zone's origin** (top of the Prefabs panel) takes the point
relative to the zone's origin; **Where the view looks** fills it in. While you place, a ghost of the item follows the
cursor (R turns it, G snaps it to a grid, a click puts it down, Esc ends; with **Keep placing** each click puts down
another), and an
item can be dragged from the panel into the level view. A placed item moves as one group.

Rows: Parkour, Traps, Mechanisms, Pickups, Lighting, Cameras, Chase (WW), Tutorial (T2T), Story, Interactive.
`kit <project> --list` lists the items of the project's game.

| Game | Items (examples) |
|---|---|
| WW (64) | swing bar, trapeze, column, beam, ladders 6-15 m, rope, wall banners, moving ledge; spike tiles, spike line, spin blades, blade and axe pillars, wall saw, crusher; crank + pole / rotating wall / lift column, lever + gear, lever + raising bridge, plate + rising platform, collapsing floor, irrigation puzzle; story gate; torches, braziers, lamps; camera + alternate; Dahaka chase, tentacles, water curtain; Sand Wraith items |
| SoT (39) | ladders, column, swing bar, beams, rope; hacksaw, spiked jaws, rotating blade; crank + gate, plate + gate, push block, plate + lift, elevator (zone), drawbridge, trapeze + drawbridge, mirrors, light-ray puzzle; sand cloud, fountain, save fountain, sand vision, dream portal; Farah snipe point, hole, teleport point, goal zone; light, camera |
| T2T (48) | ladders, column, swing bar, beam, rope; disk-blade, arrow trap; plate + door, dagger switch + door, chain switch + door, push block, falling door, breaking beams, rebound plate, shutter, chain swing, chain wall, wall slide; save fountain, vase, life-upgrade statue; light, cameras; speed-kill hints; Dark Prince switches |

**CLI:**

```cli
# traps: --start zone|load, --facing, --wall, --approach; lights: --range A,B --colour R,G,B
kit <project> [--mod MOD] --place ID --at ROOM@X,Y,Z [--yaw D] [--local]
kit --list-placed
kit --move ID --to ROOM@X,Y,Z
```

In the level view a click selects a placed item's whole group; the gizmo moves it and turns it about the vertical as
`kit --move` does (a whole group cannot be tilted or scaled: Alt-click changes one of its objects alone). Interactive
items (levers, doors, fountains...): `kit --item ID --at ... [--with X,Y,Z]` (`kit
--help-interactive`).

**Interactive** (Prefabs > Level kit > Interactive: Place puts the main part where the view looks, then a second click
places the door or gate; the opener comes wired to it). Every game has its own:

| Game | Interactive items |
|---|---|
| WW | lever + gate, floor plate + timed gate, push block, save fountain, health fountain, sand vase, barrel, weapon rack, artwork chest, breakable wall |
| SoT | crank + gate, floor plate + gate, floor plate + lift, push block, fountain (health). Its save points are save objects, not fountains: use the Pickups row's Save fountain |
| T2T | pressure plate + door, dagger switch + door, chain switch + door, push block, save fountain, health fountain, weapon rack (a sword as second weapon), breakable vase |

An item also brings the textures its parts draw with when its retail room borrows them from other rooms of its level
and the target room's level does not load those rooms (common on The Sands of Time, a few items of the other two
games; every Level kit item, interactive or not; Copy into level and Prefabs do the same: a note says how many came
along). Keys the game itself does not hold are noted, as the game draws without them too.

**Lighting** fires: WW has a wall torch, fire bowl, standing brazier and hanging lamp; SoT a wall torch and a hanging
oil lamp (its braziers hold no fire, so there is no SoT brazier or fire bowl); T2T a wall torch (every lit fire of T2T
stands on that torch; its lamp posts and lanterns have no flame). The level view's Room > Dress the room... has a fire
palette per game: WW
fortress (Level kit fire), SoT palace (Level kit fire), T2T Babylon (Level kit fire).

The Two Thrones' kit also has a spin blade, hacksaw, blade pillar, swinging blade (roller), crusher, spike line and double
spin blade trap.

**Another game's kit**: Prefabs > Other games > Level kit (`kit <project> --from sot|ww|t2t --list | --place ID --at
ROOM@X,Y,Z`) places another game's item here, driven by this game's item for the same mechanic with that game's look,
or by its own behaviour when it carries; see [Cross-game import](cross-game.md).

Placing an item adds the move kits the level needs to its world list (`--no-worlds`: only noted). After lights,
**Light the room** bakes the room again.

## Create (Mod > Create new)

**Mod > Create new** lists the creators by category (for example Mod > Create new > Spawns & checkpoints >
Checkpoint); **Every kind (one form)...** opens the Create window with all of them, and the level view's right-click
**Create here** offers the placed ones at the clicked point. In this guide "Create > a category > a creator" means
either way in. Placed creators take a point (**At the view's eye**, the picked point, or **From the zone's
origin**). What a creator places shows in the level view while its form is open: its point, box, range, aim and extra
spawn points are dragged there, and a particle effect or a material is drawn before it is made (**Show it in the level
view**). Sounds, particle effects, enemies, textures and materials are chosen from a list (**Choose...**), objects with
the eyedropper or **Use the selection**. **Create and select** writes it as one undo step. Sky and Player look zone open
their page of Level setup; Level music and Battle ambience open the **Level music and ambience** task beside the view.

| Category | Creators |
|---|---|
| Lights | Omni light, Spot light, Shadow projector (WW, T2T), Directional light, Ambient light, Fog |
| Zones & triggers | Trigger zone, Script zone, Kill zone, Player look zone (WW, T2T), Sword pickup (WW) |
| Spawns & checkpoints | Checkpoint, Level start, Enemy spawner, Spawn point, Crow flock (WW), Boss arena, Time portal (WW), Story set (WW, T2T) |
| Effects & sound | Sound emitter, Particle emitter, Music zone (WW, T2T), Light streaks, New particle effect, Post-effect volume (WW, T2T), Level music (WW), Battle ambience |
| Cameras & paths | Game camera, Waypoint (WW, SoT) |
| Helpers | Locator |
| Textures & materials | Texture, Material, Multi-material, Texture of another kind |
| Meshes & collision | Block, Static mesh, Collision, LOD selector, Game-material table, Game materials of another game |
| Animation | Animation entry, Animation clip |
| Sound | Sound event, Level sound banks |
| Text | Menu text, Tutorial line, Subtitle line |
| Scripts & behaviours | Behaviour, Variable, Script function, Script file |
| Navigation | Navigation grid |
| Levels | Sky, Empty zone, Blockout zone |

A creator a game cannot have is listed with why (`create --list --all`). Endless waves, Battle crowd, Event
rules, Boss fight, Level music and ambience, New zone, Cutscene and the other guided tasks are under Mod > Create new
too, below the creators ("Guided: step by step, with a
review").

**CLI:**

```cli
create <project> --list
create --describe ID   # its settings and defaults
create <project> [--mod MOD] --what ID [--into ROOM@X,Y,Z [--local]] [--yaw D] [--name N]
    [--set KEY=VALUE]...
```

### Textures and materials made in this mod

A texture, a material or a multi-material from **Create** waits in the mod until an object uses it. It is an asset
like the game's: the Assets panel lists it under **Made in this mod** (Collections tab; search finds it by name), and
it opens in the texture editor or the Material editor. Its row there (and the right-click menu) has **Replace from
file...** (a texture), **Export...**, **Rename** and **Delete**. An object that uses it gets it under the same key, so
one edit (a new image, a layer, a rename) reaches the mod's copy and every placed copy at once; the next object that
uses it gets the edited one. A multi-material is a recipe: each object gets its own list, whose slots are the made
materials themselves. **Delete** is refused while an object or another made resource uses it: delete the object
first.

Wherever a setting asks for a texture or a material, it takes the key (`7A000023`) or the spec the creator printed
(`texture:created:7A000023`, `created:7A000024`).

**CLI:**

```cli
create <project> --made   # each one and what uses it
create <project> --rename KEY --name NAME
create <project> --delete KEY
swap <project> texture --key KEY --file IMAGE
swap ... --export FILE
material <project> --key KEY --list   # and its edits
index <project> --search NAME
```

**Block** makes a plain piece without a file: box, ramp, stairs, room, column, beam or pole, sized in the view
(`create --what block`).

Useful settings: Kill zone (fall: a box below the point; instant: on it; active or armed), Enemy spawner (`more`:
more spawn points, `KEY@dx,dy,dz` another enemy; the page's **Add the view's point as a spawn point**), Game camera
(`zone=KEY`, the zone it serves), Story set and Boss arena (see [Bosses and story sets](bosses-story-sets.md)).

### Sword pickup (WW)

A sword standing blade down in the stone at the point (a copy of the sword itself, its look only), with a pale blue
light at the blade. When the Prince steps into the box round it, he takes it as his main sword, the way the story
gives him a new sword: the sword in the stone and its light go, and the game's new-sword screen shows (for the
Spider, Serpent, Lion, Broken and Water Sword). It happens once. His saved checkpoint is written at that moment, so
after a death he restarts with the new sword and the stone stays empty. The level's player start (Level setup >
Player start) is set again in the same step so that it leaves the new sword in his hand at a restart; setting the
player start later keeps that too. Put the point on the floor the sword stands in and make the place hard to reach:
a climb with the Traversal check passing on every move.

Settings: `sword` (eagle_sword ... water_sword), `glow`, `reward` (the new-sword screen), `sound` (a sound event
played as he takes it), `size` (the box), `sink` (how deep the blade stands in the stone). The level check reports
a sword pickup whose sword in the stone was deleted, a level that does not list Prince_Weapons (Fix adds it) and a
player start that would arm its own sword again after a restart.

**CLI:**

```cli
create <project> --mod MOD --what sword-pickup --into ROOM@X,Y,Z [--local] [--yaw D]
    --set sword=water_sword
```

Warrior Within only. In The Sands of Time and The Two Thrones give a sword with the player start; The Two Thrones also
has weapon racks for a second weapon (Level kit > Interactive > Weapon rack).

## Prefabs

The Prefabs panel also has the **prefab library** (made from your install with **Make the prefab library**; WW 528,
SoT 498, T2T 489 prefabs), your own prefabs (**Save selection as prefab**) and **Other games** (see [Cross-game
import](cross-game.md)).

```cli
prefab <project> --list [--category C] [--mine] | --place ID --at ROOM@X,Y,Z [--local]
prefab ... --save NAME --room ROOM --objects KEY,...   # Save selection as prefab
prefab ... --remove ID
```

An enemy the game only spawns is placed as the panel places it: a spawner in the room spawns the game's own enemy at
the point when the room loads (`--template-alone` copies the hidden template instead).
