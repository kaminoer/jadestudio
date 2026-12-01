# What each game supports

Most of the Studio works the same on The Sands of Time (SoT), Warrior Within (WW) and The Two Thrones (T2T). This page
lists where they differ.

## Differences by area

| Area | SoT | WW | T2T |
|---|---|---|---|
| New zone: how it starts | through `--map 0101_Entree --checkpoint <zone's>` (works with every openjade) | its own level and checkpoint | its own level |
| Play a game level not on Special Load's own list | through `--map 0101_Entree --checkpoint <one of its own>`; a level with none starts at a checkpoint in its rooms that loads the next level | its own level | its own level |
| Connect a zone (the exit) | ChangeMap trigger (a fade, a restart at the zone's checkpoint) | ChangeMap trigger | streaming portal: the zone's room moves to the doorway |
| Special Load lists the zone | yes with a current openjade (the checkpoint start works with every version) | yes | yes |
| Player start (loadout) | dagger, sword 0-3, sand tanks 4-10, power tanks, life 0-10 | powers 0-9, tanks, life, sword, secondary | powers 0-4, tanks 3-6, life 0-6, primary, secondary |
| Enemy families with a spawner group | 3 | 13 | 10 |
| Enemy difficulty task | yes (health, and damage as a decimal value) | yes | yes for Reptus, Chameleon, Hunter, Enchantress, Illusion (health); damage in whole steps; the others keep their numbers |
| Patrol network default shape | loop | both ways | loop |
| Navigation special codes | path costs not generated | - | drop ring (code 4) on request, off by default |
| Linked grids (enemies cross them) | no | yes | yes |
| Music zones | no | yes | yes |
| Music and ambience panel | no | yes | yes |
| Vorbis sound | no | an `.ogg` kept as Vorbis | no |
| New bank name length | 11 | 32 | 3 |
| Post effects | no | yes | yes |
| Rooms and portals | rooms and portals (by world key) | rooms and portals | occluders only |
| Story variants (0xEE worlds) | no | 21 variant worlds | no |
| Story sets | no | life-upgrade walls, endings | endings, chariots, the upgrade statues of 310, 420, 520, 630, 720 and 810 with their sounds |
| Time portal | no | yes | no |
| Crow flock | - | yes | - |
| Animated texture (type 9) | yes | no | no |
| Cutscene line | yes | yes (always) | yes |
| Cutscene actors | yes | yes | yes (through a copy of 100_Quai's scripted event) |
| Font glyph spacing | no | yes | yes |
| Fonts outside the archive | POPData.bf: not editable | - | POP3_54.MFT: not editable |
| Farah | snipe point, hole, teleport, goal zone (Level kit); no companion | - | no companion |
| Dark Prince, chariots | - | - | Level kit Story items, story sets |
| Sand Wraith, Dahaka chase | - | Level kit | - |
| Speed-kill hints | - | - | Level kit Tutorial row |
| Save caption numbers | 0-42 | 0-53 (and Chapter.<n>) | 0-47 |
| Traversal check | by its own moves | by its own moves | by its own moves |
| Endless waves | no | yes, with bosses now and then | yes; no bosses now and then, no chase or moving stragglers |
| Exit into a level of the game | a fade, with a way back of its own | a fade, with a way back of its own | no: into a zone only |
| Event rules | yes, without "Enemies of a spawner" | yes | yes |
| Boss fight of your own | yes | yes | yes |
| Boss health bar over a character | no | yes | yes (never on the Brute) |
| Battle crowd | no | the ship fights of 010_Deck | the soldier-and-guard fights of 100_Quai (the guard's blade comes along); Heard *near* is played as *all* |
| Battle ambience and fires heard | yes (its own clash, hit, shout and death sounds; beds take a reach of their own) | yes | yes (its own sounds; beds with a reach of their own, as on SoT) |
| Fight one-liners (enemy voice lines) | no | yes | no |
| Level music check | not checked | music zones and banks | its sound triggers; warns when a music bank is not in the set |
| Sword pickup | no (player start) | yes | no (Level kit > Interactive > Weapon rack) |
| Interactive kit | crank + gate, floor plate + gate, floor plate + lift, push block, fountain | 10 items | 8 items (plates and switches with doors, push block, fountains, weapon rack, vase) |
| Fire lights (Level kit) | wall torch, hanging oil lamp | wall torch, fire bowl, brazier, hanging lamp | wall torch |
| Player look zone (the Prince wears another look) | no; its five costumes can be worn in WW and T2T | yes | yes (also its dressed Prince and the Dark Prince's look) |
| Another game's Level kit placed here (items available / not) | from WW 17 / 37, from T2T 10 / 30 | from SoT 11 / 23, from T2T 11 / 29 | from SoT 11, from WW 21 |
| Object-driving animation keys | no clip has them | no clip has them | one clip of the game (740_Well_TopWell) |
| Replace one track of a multitrack sound | yes (its five multitracks) | no | no |
| Glow and blur of post-effect areas in the level view | no | yes | yes |
| Shine and reflection layers in the level view | no | shine | yes |
| Light streaks, water surfaces and sway in the level view | yes | yes | yes |
| Post-effect blocks added / removed | no | yes | yes |
| Collision box to mesh | yes | no | yes |

## Kit items per game

See the table in [The Level kit and Create](level-kit-and-create.md). Each item comes from a retail room of its own
game; `kit <project> --list` shows the project's.

## Bosses per game

See [Bosses and story sets](bosses-story-sets.md): WW Shahdee, Kaileena, Griffin, Dahaka; SoT Vizier, Sand King;
T2T Twins, Klompa, Mahasti, Vizier.
