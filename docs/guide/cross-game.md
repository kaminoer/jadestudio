# Cross-game import

Bring things from another Prince of Persia game's unpacked project into this one. The other project is only read.
In the Studio: **Prefabs > Other games** (Mod > Create new > Import from another game...), then pick the other
game's project. Settings > Other games (File > Settings...) remembers the folders; the Prefabs panel's Other games
field edits the same ones. The command line reads JADESTUDIO_<GAME>_PROJECT or `--source`.

| What | Studio (Other games >) | CLI |
|---|---|---|
| Surfaces (textures) and static props | Surfaces, Props | `import-from <project> --source OTHER --object KEY --into ROOM@X,Y,Z` (`--texture KEY`: a surface) |
| Particles, lights, fog | Effects | `effects <project> --other GAME`, `--import GAME:KEY --room ROOM --at X,Y,Z` |
| Light streaks (the SoT sand creatures' teleport flash) | Effects (filter: Light streaks) | `effects <project> --import GAME:KEY --streaks --room ROOM --at X,Y,Z` |
| Whole characters | Characters | `import-character <project> --source OTHER --character KEY --into ROOM[@X,Y,Z]` (`--list` first) |
| Behaviours | Behaviours | `import-behaviour <project> --from GAME --source ROOM:OBJ --to ROOM:OBJ,...` |
| Animation clips | Mod > Change the game > Animation bank... > New clip > From another character's clip | `animation <project> new-clip --from ROOM:KEY --from-game GAME` |
| Sounds | Sounds panel > Sound of another game | `sound import <project> --from GAME BANK EVENT TARGETBANK` |
| Game materials | Create > Game materials of another game | `create --what game-material-import` |
| Level kit items (traps, parkour pieces, mechanisms, pickups, lights) | Level kit | `kit <project> --from GAME [--source OTHER] --list`, `--place ID --at ROOM@X,Y,Z` |
| Skies (a dome with its clouds, sun or moon) | Level setup > Sky | `sky <project> --room ROOM --use GAME:SKY` |

## Level kit items of another game

**Prefabs > Other games > Level kit** lists the other game's Level kit by category, each item with what drives it here:

- **with this game's behaviour**: this game's own item for the same mechanic is placed (its group, its trigger zone over
  the corridor, its collision with its grab edges, the move kits the level needs) and the other game's mesh and
  textures go over it. It moves, hurts and is grabbed as this game's item, so a much bigger or smaller look does not
  match its collision.
- **carries its own behaviour**: the same, and the other game's behaviour runs on it instead (**Check their
  behaviours** finds which can). Choose "this game's" under Behaviour to keep this game's.
- **not available**: this game has nothing for that mechanic, the look hangs on its own bones (ropes, banners), or it is a camera.

Traps are matched by their trap kind (the three games share one trap behaviour with a trap type): a saw by this game's
saw, a spinning blade by its spinning blade, a crusher by its crusher. A light (torch, fire bowl, brazier, lamp) brings
its pieces as props and its flames through this game's particle creator, with this game's light at its flame; bake the
room afterwards with Light the room.

Place and Preview work as in the Level kit (where the view looks or from the zone's origin, a turn, how a trap starts,
its facing, wall and zone reach). The placed item is one group and one undo step.

Into The Two Thrones:

| From | Item | Here |
|---|---|---|
| SoT | Hacksaw trap | T2T's Hacksaw trap with the SoT look |
| SoT | Rotating blade | T2T's Spin blade trap with the SoT look |
| SoT | Swing bar, column, ladders, balance beam | T2T's own piece with the SoT look |
| SoT | Push block, plate + gate, save fountain | T2T's push block, plate + door, save fountain with the SoT look |
| SoT | Spiked jaws, sand cloud | not available |
| WW | Wall blade, wall blades, floor spikes with plate | not available: T2T has no trap of those kinds |
| WW | Spin blade, double spin blade, blade and axe pillars, swinging blade, floor and wall saw, crusher, spike line | T2T's trap of the same kind with the WW look |
| WW | Swing bar, column, ladders, balance beam, breaking beam | T2T's own piece with the WW look |
| WW | Wall torch, fire bowl, standing brazier, hanging lamp, light | its pieces and flames, T2T's light at the flame |
| WW / SoT | Rope, wall banners | not available: place T2T's own rope |

```
jadestudio-cli kit <project> --from ww --source <WW project> --list --check
jadestudio-cli kit <project> --from ww --place ww-crusher --at ROOM@X,Y,Z --facing +y
jadestudio-cli kit <project> --from sot --place sot-hacksaw --at ROOM@X,Y,Z --behaviour this-game
jadestudio-cli kit <project> --from ww --place ww-light-brazier --at ROOM@X,Y,Z --yaw 90
```

## Whole characters

A character of another game becomes a **variant of this game's closest enemy** (ranked by bones matched by name,
then hip height; bosses last): that enemy's skeleton objects, AI and cloned behaviour carry it; the source's skinned
meshes are refitted onto that skeleton by bone name; every material of the source gets a **slot of its own** on the
base's mesh (the base's slots first, then slots added to the base's material list, as many as the source needs), drawing
a material of its own (a copy of the base's, so it shades like the base) with a texture of its own holding the
source's texture at its own size. The base's
textures are never changed, even one shared with other characters or held by another world. A source material that
draws nothing until a script turns it on (SoT's sand guard's beams) gets a slot that draws nothing too. A bank of its
own holds the source's clips retargeted (the first 8 by default). **Carry its own behaviour** carries the source's
behaviour instead when this game has a counterpart for everything it calls; otherwise the character keeps the base's
behaviour.

The character must be another game's and have bones, an animation bank and a skinned mesh; the base must match at
least half its bones.

The import lists the slots each of the base's meshes draws ("Slots:" lines of the CLI; **Material slots of the last
import** under the Import button): the slot, the source material and its texture, and whether it was added.

See [Tutorial e](tutorials/e-character-from-another-game.md).

## The Prince's look per area

**Level setup > Player look** (CLI: `player-look`) makes the player's Prince wear another game's Prince in part of a
level: the Sands of Time Prince in one room, the Warrior Within Prince in the next, his own look in the third.

- **Add a look**: pick the game and its Prince (SoT: costumes 1 to 5; T2T: the Prince, the dressed Prince, the Dark
  Prince). A hidden copy of this game's Prince goes into a room the level loads, wearing the other Prince's body, head
  and hair refitted onto his bones by name, and the other Prince's textures packed into one texture over his own.
  The game's own Prince is always there as the look `own`.
- **Parts**: body, head and hair can be left out (Level setup's check boxes; `--parts -hair`). The Sands of Time's
  first costume wears its veil and no hair by default (`--parts -veil,hair` for his hair instead).
- **Look zones**: a box in which he wears a look; on leaving, he can wear another one (`--back`). Also
  **Create > Zones & triggers > Player look zone** where the level view points; the level view shows the box.
- **At level start**: the look he wears when the level loads.
- He keeps his own moves and animations: only his look changes. His own face (T2T) or head and hair (WW) are hidden
  while he wears another game's look.
- Works with The Two Thrones and Warrior Within as the host. The Sands of Time's Prince cannot change his look in an
  area (the game has no shape for him to borrow): his look can go to the other two games.

```
jadestudio-cli player-look <project> --level RIFT --add-look sot --source <SoT project>
jadestudio-cli player-look <project> --level RIFT --add-look ww --source <WW project>
jadestudio-cli player-look <project> --level RIFT --zone RIFT@0,30,0 --size 28,60,12 --look SoT
jadestudio-cli player-look <project> --level RIFT --start SoT
jadestudio-cli player-look <project> --level RIFT --list
```

## Limits

- A whole character's materials: each source material draws on its own slot. A base whose material list lives in
  another world keeps its materials. The source's lightmaps, chrome and normal-map levels do not come across (its
  texture does).
- Calls into other behaviours' functions never carry.
- A sound event's random pick or sequence is kept; for chained or switched events, import each sample as its own sound.
