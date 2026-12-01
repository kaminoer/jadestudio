# Levels, rooms and zones

## The level view

Open a level from the Assets panel's Levels, the Play bar's level picker or Ctrl+T. The level view draws the rooms
as the engine loads them. Click to select; the gizmo moves, turns and scales (with snapping, several objects at
once); Ctrl+D duplicates; Delete deletes (see **Deleting objects** below: the dialog lists exactly what depends on the
objects and offers Delete cleanly, Delete only these and Stub out; `object --room ROOM --delete KEY,... [--clean]`,
`--stub`). Overlays: navigation,
ledges and wall runs, the Traversal check, portals, trigger boxes. The **Outliner** lists rooms and objects; the
technical worlds are greyed out.

The **Room tools** are one list, the same in the level view's **Room** menu, under **Mod > Change the game**, on the
start page and in the command palette: Light the room, Relight this room, Game material for the selection, Enemy
navigation, Traversal check, Alternate cameras, Room mood, Dress the room, Activity culling, Subdivide every model in
this level, Make normal maps from textures, Build in Blender. A tool opens in a window that stays beside the view while
you click in it; the guided tasks that work with the view (Endless waves, Battle crowd, Event rules, Boss fight, Level
music and ambience, ...) share the **Level task** window there. Chosen with no level open, a dialog says "Open a
level first" and lists the levels: pick one and the tool opens on it.

The **Level setup** window (**Mod > Level setup > a tab**, or the level view's toolbar) has tabs: Worlds this level
loads, Sound banks, Check level, Player start, Order and Special Load, Rooms, Sky, Player look, Story variants,
Position in the world, Level scripts. A zone, or a level of the game, is moved in **Position in the world**: the offset,
typed or dragged by the point in the level view, is outlined there before **Move by** moves anything (the Manage
mods task's Move zone page opens it there; `zone <project> --mod MOD --move LEVEL --by X,Y,Z`): its objects, navigation
grids and cutscene cameras. A game level's rooms are those of its number and those no other level lists; scripts naming
fixed places, and the levels that lead into it, keep them. **Level scripts** are in [Scripts and
behaviours](scripts-behaviours.md#level-scripts).
Create's **Sky** and **Player look zone** open the Sky and Player look tabs (the same options).

**CLI:**

```cli
object <project> --move KEY[,KEY] --to ROOM@X,Y,Z [--yaw D]
copy <project> --from ROOM --objects KEY,... --into ROOM[@X,Y,Z]
level <project> --level L --worlds | --check [--fix] | --loadout | --variants | --order
```

### What the view shows

The view draws what the game draws for the switches and values the Inspector edits, and redraws an object as soon
as an edit is made (a light's edit lights the objects again):

- **Draw order:** the game's groups (opaque, mixed, decals, "Draw after decals", "Draw before transparency"), then
  blended (transparent) meshes by **Draw priority** first and far to near second. "Force transparent sorting" and
  "Never sort as transparent" (drawn in place, in object order) change it as in the game; decals overlapping each
  other draw by their priority.
- **Depth:** "Depth test" off, and "Draw before transparency" without "Draw after decals", draw over everything in
  front; "Use materials" off draws the plain default material; two-sided, reversed faces, "Draw mesh" and "Hide
  triangles" as before.
- **Lighting:** objects without stored colours are lit as the game lights them: the ambient colour of their ambient
  link (with "Ambient light"), up to four nearby lights (with "Dynamic lights"; three in Sands of Time), a light on a
  channel the object ignores leaves it out, "Ambient-only directional mode" drops directional lights that do not
  keep lighting objects in ambient-only mode, unlit and fog lights never light; "Use baked vertex colors" draws the
  stored colours instead. One colour per object: no
  per-vertex shading, no shadows.
- **Fog** (toolbar **Show > Fog**): objects that take fog fade into their fog link's fog, else into the fog area the
  camera is in, as the camera moves through the areas. The status line names the fog area.
- **Animate** (**Show > Animate**): scrolling, turning and flip-book textures run. Off: everything at its start.
- **Post effects** (**Show > Post effects**): the tint, colour scale, colour lookup and brightness of the
  post-effect area the camera is in, blended across boundaries, with distance post effects mixed in. The status
  line names the area.
- **LOD:** objects with levels of detail switch as the camera moves away, at the game's sizes.
- **Camera-projection transform:** the visual follows the view's camera as it follows the game's.
- The selected object's label lists what it does that a still view does not show: sways in the wind, freezes while not
  drawn, AI suspended at start, AI runs in cutscenes, recorded by cutscenes, blocks cloth and ropes.

- **Live lights** (the shading list): the room lit by its lights as they stand, with the sun's shadows, as Light the
  room would bake it. While Room mood or Light the room is open, its values show at once.
- **Particles**, **Characters stand**, **Enemies at spawners, the Prince at checkpoints**, **Sound ranges** and
  **Listen** (**Show** menu): emitters run, a spawner's enemy and the Prince stand where the game puts them, and sound
  emitters are heard from the view's camera.
- **Links of the selected object:** lines to what it starts, names and is named by. Drag a line's end onto another
  object to point it there.

- **Sway:** cloth, plants and chains that the game bends with the wind bend here too (while **Animate** is on).
- **Water** (**Show** menu): water surfaces ripple with the game's drops, bend what is behind them and take their tint
  and glint. What walks through the water disturbs it in the game only.
- **Glow and blur:** the glow of the post-effect area the camera is in, and the smart blur (Warrior Within, The Two
  Thrones; The Sands of Time has no post-effect areas). Room mood's **Smart blur** shows at once.
- **Shine and reflections:** a normal map shines by the lights of the level flagged for per-pixel lighting, the four
  brightest at each object, with the material's colour and power; a reflection layer follows the turning view.



### Working in the view

Every form with a place takes it from the level view:

- **Pick** takes a point with a click, the eyedropper an object; Esc ends either. Points, boxes, rings, aims and paths
  show as handles and are dragged there; the numbers follow. Shift moves a handle up and down, Ctrl snaps it to the
  gizmo's step.
- **Draw** (routes, lines, kept-clear paths): click nodes, drag them, join, split and fork; Del removes one.
- **Place** (kit items, prefabs, enemies, objects of other games): a ghost follows the cursor, R turns it (Shift+R
  back), G snaps it to a grid; a click puts it down (with **Keep placing** every click, until Esc).
- Shift-drag draws a selection box. **Array...** repeats the selection in rows, or along a line; **Save as prefab...**
  keeps it, whether the game or the mod made it. **Measure...** shows distances, climbs and what the Prince can jump
  or reach.

All of it works the same in a level of the game and in a zone of your own.

## New zone: a level of your own

**Mod > Create new > New zone...** (or the Tasks panel's Create new group). Give it a name and a template:

| Template | What you get | CLI |
|---|---|---|
| Empty room | one room with a retail floor and a checkpoint | `zone <project> --mod MOD --template empty --name NAME` |
| Copy of a level | every room of a game level under new keys | `--template copy --from LEVEL` |
| Blockout | your glTF geometry, a checkpoint on its highest walkable top near the origin, or at a node named `spawn` | `--template blockout --file F.glb` |

**Plan the zone** shows what it will make; **Play it** starts it. Tick **Connect it to a game level** to make the
exit at the same time (see below). A zone gets a navigation grid, the game's technical worlds and every parkour
move kit; T2T zones also get a level-defaults row.

A new zone stands at the **zone origin** 1500, -1500, 0 (clear of what the technical worlds keep near the world's
origin). Other commands take **world** coordinates; "From the zone's origin" (GUI) and `--local` (CLI) take points
relative to the zone's origin. `zone --move NAME --by DX,DY,DZ | --to X,Y,Z` moves a whole zone.

`jadestudio-cli import-geometry --sample OUT.glb --spawn` writes a small Blockout file to try.

## Import geometry

**Import geometry** (task, level view button; `import-geometry <project> --mod MOD --room ROOM --file F.glb`): one
object per glTF node (or per material), with triangle-mesh collision from its own mesh, a `<name>_col` node or
`extras.collision`. Grab edges, ledges and wall runs are detected; override them with `extras.surface` / `--surface
NODE=KIND` (auto floor ledge nograb wall wallrun column pole beam fightpole). **Create > Block** makes plain pieces without a
file: box, ramp, stairs, room, column, beam, pole, sized in the view (`create --what block`).

**Seen before it is imported.** From the Options step on, the file stands in the level view where it will land: its
triangles in the colour of their surface (grey ones do not collide), green for the ledges he will grab, orange for rails,
yellow for the lines of columns, bars and beams. Drag its point and its arrow to move and turn it; **Turn**, **Scale** and
**Objects turn about their own foot** are fields too (`--yaw D`, `--scale S`, `--foot-pivots`).

**Building it in Blender.** **Room > Build in Blender...** opens the room (or every room of the level) in Blender as a
reference to build beside: what it draws, with textures, and its collision as one hidden wire mesh. Nothing of it is ever
imported again. **Export the .glb...** writes the same file (`export-room <project> --room ROOM|--level NAME --out F.glb
[--no-textures] [--no-collision]`). In Blender's sidebar, tab Jade Studio, **Level geometry**:

- for the selected objects their **Surface**, **Grab edges** and **Collision** (its own shape, a box, none), and for a
  material its surface and the game material it draws; **Give the other selected the same**;
- **Make collision helper**: a simplified copy, a box or a convex hull as `<name>_col`, edited like any mesh;
- **Show grab edges**: the edges the Prince will grab, drawn over the model. They are the Studio's own (it runs
  `import-geometry --preview-edges F.glb`);
- **Export for Import geometry**: objects, helpers, named empties and their settings, without the reference. Import it
  with Import geometry; a linked file is taken again each time it is exported.

The import keeps the link to its file: **Imported files > Import again** (or when the file is saved) brings changes in
place, with the room, place, materials, surfaces and lighting as you set them (`import-geometry --linked`, `--again`).
Empties named `kit:torch`, `enemy:brute`, `light:omni`, `checkpoint`, `trigger`, `sound:...`, `particle:...` or
`create:...` place those things where they stand (`--empties`); an empty's custom properties are the thing's settings.
**Apply game material** puts a game texture on
imported geometry (`--material NAME=GAME`, `--list-materials`). Lighting: quick (a flat ambient) or your own vertex
colours and lightmap.

**Soft transitions between ground textures.** A material drawn *over* blends onto the ground under it, as the game's
own ground overlays do (the sand and moss patches of the Warrior Within beach): its texture times the alpha of its
vertex colours (COLOR_0) is laid over what is already there, with no depth writes and a small depth bias. To blend
two grounds, copy the triangles along their border into a node of their own, give it the other ground's material
set to over, and fade the vertex alpha from 1 to 0 across the transition (a noisy fade looks natural). A glTF
material with `alphaMode` BLEND (or `extras.blend: "over"`) draws over; MASK (or `"cutout"`) cuts out at
`alphaCutoff`. The import's **Blending** table (or `--blend MATERIAL=opaque|over|cutout`) changes it per material.
Parts drawn over get no collision of their own. Quick lighting keeps the file's vertex alpha, and Light the room
and Room mood keep it when they bake the colours, so the blend survives a re-bake. The level view draws it.

**Collision by hand** (Room > Collision tools, and Inspector > Traversal, for any object of a game room or a zone):

- **Grab edges and lines, one by one**: the object's edges listed and drawn; click one to select it, drag its ends,
  change its kind (ledge, overhang, free edge, rail, beam, pole, column, ladder...), add one, delete one, then Write.

  ```cli
  object <project> --room R --object K --collision --edges
  object ... --add-edge KIND:X,Y,Z;X,Y,Z
  object ... --remove-edge I
  ```

- **Another shape, or its model's shape**: a box, sphere or cylinder placed in the view, or the model's own triangles, with
  the surface's grab edges; an object without collision gets one. **Rebuild from its model** makes its mesh again.
  CLI: `--collision --add-shape box|sphere|cylinder|model [--at --size --turn --surface]`, `--rebuild`.

**Set pivot** (Inspector > Transform; `object <project> --room R --object K --set-pivot foot|middle|X,Y,Z`): the point an
object turns and scales about, dragged in the view. What is drawn and collided with stays where it is: the object gets its
own copy of the model and the collision, edges included; other objects showing that model keep theirs. Animated
objects, objects under a parent and models with levels of detail keep their pivot.

**Light the room** (Room menu; `light <project> --room ROOM [--match] [--shadows]`, or `light-room`; **The game's
geometry too**, `--game`, in a room of the game, shadow light maps included) bakes the static geometry's
vertex colours from the room's lights. It skips an object showing a LOD set or selector, with a note. **Only these
objects** (`--objects`), the light maps' **Only floors near** (`--light-map-region X,Y,R`) and the character shadows'
**Only floors near** (`--receive-region X,Y,R`) are in its window too; the Inspector's Vertex lighting bake takes **An
ambient colour of my own** (`vertex-colors --bake --ambient R,G,B`).

## Connect a zone: the way in and back

**Connect a zone** (task; `zone <project> --mod MOD --connect ZONE --from-level LEVEL [--at X,Y,Z]`): an exit
copied from a retail one into a game level, and the way back in the zone. WW and SoT use the ChangeMap trigger (a
fade and a restart at the zone's checkpoint); T2T has no ChangeMap and uses the streaming portal (the zone's room
moves to the doorway). A connected zone cannot be removed until its exits are.

The level it leads from may be a level of the game or a zone of yours. A fade (WW, SoT) may lead to a level of the game
too: it arrives at that level's checkpoint, and the way back is an exit of its own, made from there. In T2T a game
level's rooms stay where they are, so a doorway leads into a zone only: make a copy of the level as a zone for that.

Connect and a patrol network (`navigation --network`) work in either order. 

## Rooms, portals, order

- **Level setup > Rooms:** add an Empty room to a game level or a zone (`zone --add-room NAME --level LEVEL`),
  rename a zone (`zone --rename`), list rooms, portals and occluders (`zone --rooms`).
- **Rooms, portals and occluders** editor (`zone --visibility LEVEL`, `zone --room R --object K --make-room |
  --make-portal A,B | --make-occluder | --remove-visibility`): WW and SoT rooms and portals; T2T occluders only.
  A zone's own room can be one too: on WW its list of objects is placed where the zone's room loads it.
- **Order and Special Load** (`level --order`, `level --special-load`): the level order and openjade's Special
  Load list.
- **Story variants** (WW; `level --variants`): the 0xEE worlds a level loads by story condition.
- **Player start** (`level --level L --loadout ...`): what the Prince starts the level with. See
  [Bosses and story sets](bosses-story-sets.md).

## Checks

- **Level setup > Check level** (`level --level L --check [--fix]`): missing move kits, no bank set, shared
  collision, values naming objects the level never loads, enemies without navigation, pits with no kill zone, fog
  away from the room, objects lit by another room's colours, WW traps nothing starts.
- **Room load order** (an error of Check level; such a room does not load in the game): its fix, **Put the room's blocks
  where the game reads them**, repairs the room in one undo step
  (`level --level L --check --fix --fix-kind "room load order"`, `--dry-run` to see the steps first).
- **Deleting objects** (the level view's Delete, Del; the Outliner's Delete...; `object <project> --room ROOM --delete
  KEY[,KEY...] [--clean] [--dry-run]`), in a game room or a zone's room. The dialog lists in a table everything that
  depends on the objects and what **Delete cleanly** does with it. Click a row to select and frame that object.
  - *deleted too*: its children and parts (bones, animation children), the owner of a part, an object whose controller
    works on it, the rest of a wave arena or battle crowd;
  - *reference cleared*: ambient light, fog, wind, lights, script properties, AI values and navigation that named it;
  - *stays*: a script that names it (when it runs it finds no object there), an object of another level.

  The buttons:
  - **Delete cleanly** (the default when something depends on them): the objects and everything listed as deleted too
    go, and every reference is updated. One undo step. Read the table first: deleting an object a visibility room loads
    takes that room (and the doors naming it) along; Stub out keeps them.
  - **Delete only these**: only the chosen objects go (in a zone's room their children and parts too); what names them
    is not changed.
  - **Stub out**: see below.

  A room's last checkpoint cannot be deleted: place another first, or move it.
- **Stub out** (the Delete dialog, the level toolbar's Stub out / Un-stub, the Outliner's menu; `object <project>
  --room ROOM --stub KEY[,KEY...]`, `--unstub`): the objects stay in the room, so everything that names them still works,
  but they start hidden and inactive: not drawn, no collision, no AI, no controllers, and a light of its own switched
  off. A script can show or activate an object again. Stubbed objects are hidden in the level view (Show > Show stubbed
  objects shows them) and marked "(stubbed)" in the Outliner. **Un-stub** puts them back. One undo step each.
- **Compact the room** (a note of Check level, "room carries unread blocks", with its Fix; `mod <project> --compact
  [--room ROOM] [--dry-run] [--forget-history]`): remaking a crowd, a wave arena, a battle ambience or a cutscene leaves
  old versions behind that make the mod and the .jtmod bigger. Compacting takes them out; nothing in the game changes.
  One undo step. `--forget-history` then deletes the mod's undo history, which is most of the mod folder after many
  edits and cannot be undone.
- **Traversal check** (the level view overlay; `traversal <project> --room ROOM [--jump X,Y,Z@DX,DY]`): running
  jumps, wall runs, column catches, wall jumps, chimneys and climbing down, by each game's rules.
- **Top and way up** (Inspector > Traversal; `traversal <project> --room ROOM --object KEY --top`): an object as a
  structure to climb: the floors of its collision the Prince can stand on (the highest is its top), the grab edges
  on it and near it, and the way up from the ground with the moves the Traversal check knows (the jump up to a ledge
  2.5 to 3.2 m above his feet, the run up a wall to a ledge, walking between floors). Climbing from one hanging ledge
  to the next is not among them: a block he can run up in front of a high ledge makes a sure way.
- **Fight poles** (Warrior Within): in a fight, with his sword drawn, the primary or secondary attack with the stick
  pushed toward a fight pole swings the Prince round it, kicking the enemies near him. Any object the mod adds can be
  one (a tree, a column, a statue): select it, Inspector > **Traversal** > **Make it a fight pole** (`traversal
  <project> --room ROOM --object KEY --fight-pole [--height H] [--radius R]`). Its collision gets the pole's line up
  the trunk's axis (found 0.9 m above the floor, where the attack meets the trunk; 2 m high like the game's) and the
  material the attack needs on its faces; **Straight trunk** (`--radius`) makes the trunk's collision a straight
  6-sided prism (the game's fight poles: 0.2 m), so the Prince's hands and his swing (his feet 0.7 m from the axis) fit
  it whatever the trunk looks like. The trunk at 0.9 m up must be thinner than 0.5 m from its axis, best 0.2 to 0.3 m;
  keep 1.5 m round it free of other collision. In a geometry file, `extras.surface: "fightpole"` on a node does the
  same at import. The Traversal check draws each pole's swing and tells from how many sides the attack grips it; the
  level check's **fight pole** row names a pole the attack misses (its trunk too thick, another object in the way,
  faces without the material). Regenerate the room's navigation afterwards so enemies walk round the trunk.

## Performance

**Level setup > Performance** (`perf <project> --level L [--fix [--dry-run]]`) counts what a level makes the game do
every simulation step (60 a second) and every frame, from its data as the mod has it, and sets it next to the game's
own levels: the figure nine levels in ten stay under, and the busiest one (`perf <project> --all-levels` prints the
table). What the game's cost follows:

- **Objects loaded.** Every object of every world the level loads (its rooms, its technical worlds and move kits) is
  walked by about 15 passes each step, active or not. An enemy family's world the level lists but never spawns from
  costs as much as one it uses; the **unused enemy worlds** row names them and its Fix takes them out of the level's
  world list. The Dahaka's and the bosses' worlds come through the story's scripts and are never reported.
- **Enemies alive.** Each enemy a wave arena keeps alive is a clone of its template (its skeleton's bones and its
  parts: 60 to 140 objects) plus its behaviour, its weapon and its share of the fight managers' work. In a battle level
  this is the largest cost: Endless waves > **Alive at once** is the knob. Battle crowds animate every step too.
- **Particles.** Every effect advances each step and every live particle is drawn each frame. The census adds up each
  effect's ceiling (its maximum, or its rate times its longest life when that is lower); the largest come first. Lower
  the rate and maximum of fires and smoke (a little larger sprites keep them full), and take out effects nobody sees
  from far away (sparks a few centimetres across, 100 m out).
- **Collision.** A sphere or sweep test of an actor walks every spatial group of each collision mesh whose box it is
  inside, then the triangles of the groups it touches. A mesh of scattered pieces (a ring of crags, boulders over a
  field, rubble) has a box that takes in the whole fight, so every actor tests all of its groups every step. The
  **spread-out collision** row names them; its Fix, the level view's Collision tools > **Simplify this collision
  mesh** and `object <project> --room R --object K --collision --simplify [--max-island M]` turn each piece into a
  convex hull of up to 32 of its points (its main game material). Ground and pieces wider than the limit (60 m), flat
  pieces and concave ones (an arch, an L of walls: the hull would close what is open) stay exactly as they are, and so
  do grab edges and poles. **Heavy collision** names meshes larger than any of the game's own.
- **Drawing and memory.** Drawn triangles, lights switched on, textures (memory and load time), and textures or meshes
  of the mod that are exact copies of others the level loads (an import that made its own copies: Import
  geometry can reuse the room's materials).

The same rows show in **Check level** and the **Problems** panel, kind "performance: ...", each with its Fix where one is
safe (one undo step each). `level --check --fix` leaves the performance rows alone (they change the level's look or
collision): name them with `--fix-kind`, or `--fix-kind performance` for all of them.

## Relight a game room

**Room > Relight this room...** (level view; `relight <project> --room ROOM`) bakes the room's stored vertex colours anew
and keeps the room's look: a gloomy room stays gloomy, with soft shadows, darker corners and light bounced between its
surfaces (their textures' colours). It works on the game's own rooms of all three games:

- the lights are the room's own light objects (the set that matches the game's colours best), plus **Glows** fitted
  where the game's colours hold light that no light object explains (lava, a window);
- **Keep the original's: light** (the default, `--match light`) keeps the original colours where they fall (warm light
  pools, cool dim corners, their colours) and adds the new bake's soft shadows, darker corners and bounced light on
  top, each region's brightness kept; **mood** (`--match mood`) keeps only the original's broad brightness and colour
  region by region with the new bake's detail, which evens out the original's local light pools;
- **New detail** (0.85) sets how much of the new bake: 0 keeps the original colours, 1 takes all of its detail;
- **Plan** bakes on a job (seconds, on the GPU) and the view shows the new colours at once; **Show: Original / New**
  compares them in the view, before and after **Apply** (one undo step);
- moving objects, effects (light shafts, glows) and skinned meshes keep their colours; when the walls' mean brightness
  moves by more than 5 %, the room's ambient object (what lights the Prince, enemies and flames) follows.

The colours go into each object's vertex colours file, for every bin holding the object. Run it again after the
meshes change (a subdivision): it bakes for the vertices the mod has, starting from the game's colours again.
`relight --bin TEXT` relights every room whose bin name holds TEXT; `--dry-run` prints the numbers (mean, percentiles
and regions before and after).

## Make normal maps from textures

**Room > Make normal maps from textures...** (level view; `normal-maps <project> --level LEVEL`) gives the walls, floors and
props of a level relief: each world texture gets a normal map made from it, and its materials a normal-map layer, as the
game's own normal-mapped walls have. Warrior Within and The Two Thrones (the Sands of Time draws no normal maps).

- **This level**, **This room** or **Every room of the game**; **Relief** sets how deep it looks (1);
- the map is made from the texture as the mod has it (a texture pack's 2048 stays 2048), with every mip level; light and
  shadow painted into the texture are taken out, the map repeats without a seam, and see-through parts of cut-outs
  (grilles, leaves) stay flat;
- the material keeps its baked colours and gets per-pixel specular light, low and broad on stone and plaster, lower on
  wood, brighter and tighter on metal, less on dark textures; **Per-pixel diffuse light too** adds diffuse light as well;
- materials of objects lit at run time (weapons, characters), the sky, glass, glows, decals and shadows are left as they
  are, and so are the game's own normal maps unless **Replace the game's own normal maps** is ticked;
- **Plan** makes the maps on a job and shows each one (the texture, its normal map, a lit preview); **Apply** writes
  everything as one undo step. **View > Normal maps** shows the relief in the level view.

In the game the relief shows near lights of the per-pixel bank: **Lights for the relief** (12) lets up to that many of
the room's strongest lights join it, with their colours and ranges as they are (`--per-pixel-lights N`, 0: none). Lights
of that bank can also be set one by one (Inspector > Light: Lights normal-mapped materials, or `light --set KEY
--per-pixel on`); rooms without such lights show no relief. **32-bit** maps are exact; **DXT1** ones are 8 times smaller with
blockier light (`--format dxt1`). The material editor's **Make a normal map from its texture** does one material.

## Room mood

**Room > Room mood...** (level view) gives the selection's room one look, as one undo step:

- **Ambient** (the colour of the shadowed side) and **fog** (colour, where it starts, where it is full): the room's ambient
  and fog pair is set; a room without one (a Blockout zone) gets a new pair.
- **Key light**: a directional light (sun, moon, fire glow) that lights the Prince and enemies, with its turn and tilt.
- **Post effect** (Warrior Within, The Two Thrones): a post-effect volume over the room with a tint, a brightness (0.5:
  as painted) and smart blur. Sands of Time has no post-effect volumes; its moods do the rest.
- **Light the room** with "match the room's objects", shadows and corner occlusion as the mood asks; **Visible meshes cast
  shadows** and **Shadow light maps on floors**, with their texel size and radius (Warrior Within, The Two Thrones).
- **Character shadows** (Warrior Within, The Two Thrones): a shadow projector kept beside the Prince toward the key light,
  with the **Light left in them**, the **Projector distance** and the radius of the floors they land on.

The form opens with the room's own values (what it was lit with, its own mood's key light and post effect); **The room's own
values** reads them again, **Keep the fields for another room** carries them over. A key light or post effect of the game's own
is shown unticked: ticked, the mood adds one of its own. CLI: `mood <project> --mod MOD --measure ROOM`.

Pick a **preset**, **Copy mood from room** (a room of this game, or `sot:ROOM`, `ww:ROOM`, `t2t:ROOM` of another game's
project set in Settings > Other games), or set the values yourself. **Only a box of the room** gives a region its own
ambient, fog and volume (the objects inside the box take them). **Preview in the view** lights the
view with the values as they change: ambient, fog, the key light with quick shadows, the room's other lights, tint,
brightness and blur; the softer shadows and the corner occlusion come with **Apply**. The box shows in the view and is
dragged there. Applying a mood to the room again sets the earlier mood's key light and volume to the new values.

| Preset | Taken from | Look |
|---|---|---|
| sot-palace-sunset | SoT 0101_Entree | grey ambient, warm far haze, low golden sun |
| sot-sandstorm | SoT 3501_SecretRoomA | thick sand haze (5.7 to 12.4 m), dim sun |
| ww-night-fortress | WW 210_TowerMec1 | near-black ambient, cold fog, cool grade with blur, moonlight |
| ww-sunny-garden | WW 110_LowerGarden | green-gold ambient, short warm haze, high sun |
| t2t-burning-city | T2T 410_FireAlleyPart1 | pale smoky haze, orange fire glow, warm grade |
| t2t-night-rooftops | T2T 500_Roof | blue ambient, dark red-brown fog, moon |
| t2t-dusk-courtyard | T2T 640_Courtyard01 | brown dusk ambient and fog, low warm sun |

**CLI:**

```cli
mood <project> --room ROOM --preset NAME | --from-room [GAME:]ROOM | --set NAME=VALUE ...
    [--box ...]
mood <project> --list
mood <project> --measure ROOM
mood <project> --survey
```

## Sky

A room open to the sky needs a sky: the game draws nothing behind the world, so without one the player sees black
above the walls. **Level setup > Sky** (or **Create > Levels > Sky**) lists the level's rooms (open to the sky or
roofed, and their sky) and the skies of the three games by look, with their textures:

| Game | Skies |
|---|---|
| The Sands of Time | Palace at sunset, Dusk over the tower, Desert night, Sand storm |
| Warrior Within | Night storm, Dark storm, Golden sky (the past), Overcast beach, Grey sky |
| The Two Thrones | Blue day, Dawn with the tower, Golden sunset, Sunset over the desert, Dusk, Orange sunset, Babylon burning (smoky dusk), Purple dusk, Night with the moon, Moonlit night, Starry night, Storm clouds |

Pick a room and a sky, then **Show it in the level**: the dome itself is drawn there (an undo step). Choose another and
show that instead, **Keep it** or **Take it back**. **Outline** draws its outline and lists what it makes, **Use this
sky** writes it at once (one undo step), **Take the sky out** removes it. Another game's skies need that game's
project (Settings > Other games): their
meshes and textures are made for this game, their clouds and stars stay see-through.

- **For the whole level** (on by default): one dome round every room of the level, at least 1000 m off, centred over
  them; it takes the rooms' own skies out. Chambers close together need it: a sky each would have to be small enough to
  walk through, so the level sky is offered there instead of a room's own.
- A room's own sky stands round the room's middle at its floor, never closer than 120 m (more for a big room); it is
  made smaller to stop short of the level's other rooms, and taller when its top would sit under the room's walls.
- It is drawn with its own colours: no fog (tick **Room's fog on the sky** to keep it), never hidden by distance,
  nothing collides with it. Light the room leaves it alone.
- **Room mood** offers the sky that goes with a preset ("And its sky"): sot-palace-sunset with the Palace at sunset,
  ww-night-fortress with the Night storm, t2t-burning-city with Babylon burning, and so on; both are one undo step.
- **Check level** reports an open-air room of the zone without a sky, and a sky that cuts through a room (the Prince
  walks through it).

**CLI:**

```cli
sky <project> --level L --use [GAME:]SKY   # the whole level
sky <project> --room ROOM --use [GAME:]SKY [--reach M] | --remove
sky <project> --list
sky <project> --level L   # its rooms
mood ... --preset NAME --with-sky
```

## Dress the room

**Room > Dress the room...** places props by a rule, keeping the Prince's route clear:

- **Palette**: SoT palace (tiger statues, Arab lamps, tall lamps, plants, cushions), WW fortress (braziers, torches,
  lanterns, crates, cages, skulls), WW fortress with the Level kit's fires (Warrior Within), T2T Babylon (lamp posts,
  standing lamps, lanterns, vase shelves, roof tents, cages, breakable vases). A palette of another game imports its
  props from that game's project (Settings > Other games) the first time each is placed. **Props of my own** takes
  `ROOM:KEY` (a static object of this game, a prefab library id), `kit:ID` (a Level kit item) or `GAME:ROOM:KEY`.
- **Rule**: floor (scattered), along walls (backs to the wall), corners, around the view's eye (a ring), on ledge
  tops (set back from the edge), along a line (its points, one side or both, metres off the line).
- **Region** (a box: only it is dressed), **Jitter** (metres of random shift), **Margin round traversal**.
- **How many**, **Seed** (the same seed gives the same room; **Roll again** takes the next), spacing, scale and turn
  ranges.
- **Kept clear**: the Prince's route (points with a width; **+ view's eye** adds the point under the view), boxes,
  the room's traversal edges (ledges, columns, poles, beams, ladders), Level kit items and doorways, checkpoints and
  starts.

**Preview** draws the planned props (green) and what is kept clear (red: route and traversal, orange: boxes) in the
viewport. **Apply** writes them as one undo step: the first of each prop from its source, the others copies of it in
the room; fire props get a light at their flame (it lights the Prince and enemies); then Light the room bakes them in
the room's colours.

**CLI:**

```cli
dress <project> --room ROOM --palette NAME | --props SOURCE,...
    --rule floor|wall|corner|around|ledge|line [--count N] [--seed N] [--keep-clear BOX]
    [--keep-clear-path POINTS@WIDTH] [--along POINTS --side left|right|both --offset M]
    [--region BOX] [--jitter M] [--margin M] ...
dress --palettes
```

**Drop to floor** (level view, Outliner, Inspector) puts each selected object down onto the room's collision below the
middle of its bounds, or of the other rooms of its levels when theirs is the first floor straight down (a T2T transition
room's ladder over the next room's floor). Where only a drawn floor is below (nothing the Prince stands on), nothing
moves. An object hanging under another one keeps its place
relative to its parent. CLI: `object <project> --room ROOM --drop KEY,...`.

## Activity culling

**Room > Activity culling...** (a Room tool) puts a level's busy decorations to sleep while they are far from the
camera or off screen, so a big level with battle crowds, fires and smoke runs faster. Asleep, an object runs no
script, animation or particle effect (the game's own sleep flag); it keeps its last pose and is still drawn where it is
seen. A director (a script zone running from the level's load) looks at each group a few times a second: awake within
**Always awake within**, asleep past **Always asleep past**, and in between awake while the group is on screen (plus
the **Screen margin**: raise it for VR's wider view and quick head turns). **What sleeps**: the room's battle crowds
(each group as one) and **Objects by name** (`*` and `?` wildcards, such as `BF_Fire_*`; neighbours within **Group
neighbours within** metres sleep and wake together). **Plan**, **Preview in the view** (the near and far distances
round each group), then **Make** (one undo step). The mod's cullings are listed with **Edit** and **Remove**; making one
under a name the mod has replaces it. Objects that start hidden or inactive are left alone, and the level check reports
a culling that names objects which left the room (its Fix makes it again).

**CLI:**

```cli
culling <project> --room ROOM [--name NAME] [--no-crowds] [--objects PATTERN]... [--near M]
    [--far M] [--margin F] [--interval S] [--cluster M]
culling <project> --list | --show NAME | --remove NAME
```

## Subdivide models

**Room > Subdivide every model in this level...** (a Room tool), or **Subdivide...** in the Inspector of a model or of an
object showing one, makes the game's own models rounder where they curve, as a modern game would draw them. Every
original vertex stays exactly where it is, so wall pieces still meet and the collision (left as it is) still fits; new
vertices sit on the smooth surface the model's shape implies:

- **Hard edges stay straight**: faces meeting at more than the **Hard edge angle** (by kind: architecture 38 degrees, so a
  box stays a box and an octagonal pillar stays octagonal while a 12-sided column becomes round; props 45; characters 60,
  whose low-poly limbs have 6 to 8 sides), open borders, and a lone bend between a broad flat face and a narrow one (a
  column's shaft meeting its flared base) or one whose rounding would move a broad face by more than 3 cm (1 cm on props).
- **Flat faces stay flat**; a hard edge whose line runs on smoothly (the rim of a round column, the outline of an arch)
  follows its curve, a corner where three hard edges meet stays put.
- **How much**: each edge gets as many pieces as its curve needs (the silhouette within 1 mm on architecture, 0.5 mm on
  props, 0.3 mm on characters, whose normals also stay within 10 degrees of each other), at most **Most segments per
  edge** (16). With **Vertices on flat walls for the light bake** (on), models drawn with baked light also get edges of at
  most 50 cm on their flat faces (25 cm on props), so a new bake (Room > Relight this room) has vertices to store its
  shadows and corners in.
- Textures, vertex colours, the stored light the objects draw, normals and skin weights (three influences, as the game
  draws them) follow. A model shown by several objects with different baked light carries one of them: bake the light
  again to give each its own.
- A model stays within 65,535 drawn vertices unless the mod allows models over 65k (**Mod > Mod properties**); one that
  would go past it is subdivided less, flat walls first and its most curved parts last, and is listed as capped.
- Left as they are: lower levels of detail, particle and effect meshes, billboards, sky domes, meshes no
  object draws, meshes whose objects store light that does not match them.

**What**: this model, every model of the level in the level view, the models of bins by name, or the whole game. **Plan**
measures every model (vertices and triangles before and after, the capped and the skipped ones); **Subdivide** writes them
into every bin holding the same model, as one undo step, and the level view shows the new models. Subdividing again starts
from the game's models, not from the subdivided ones.

**CLI:**

```cli
# --export writes each model's file and the game's next to it
subdivide <project> --model KEY | --bin NAME | --level NAME | --all [--max-level N]
    [--crease-angle DEG] [--no-baked-light] [--export DIR] [--preview-only]
```
