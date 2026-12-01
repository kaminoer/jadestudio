# Effects: particles, lights, fog, post effects

## Particles

- **Particle editor:** every particle generator opens as a form (flags as checkboxes, colours as pickers) with a live
  preview drawn as dots in the generator's colours.
  Save asks where (Everywhere / This level / This room). **New effect from this** starts a new one. The objects and
  emitters it names are chosen from the open level (by name, or clicked in the view), its impact sound from the sounds,
  heard first.
- **A new particle effect's sprite** can be an image file (**Sprite texture file**, `--set spriteFile=FILE`,
  any size) or another game's texture (`sprite=GAME:KEY`), painted over the look's sprite.
- **Create > New particle effect:** a new generator from its numbers, on a fire, smoke, sparks or dust look of the
  game (all three games). **Create > Particle emitter** places one.

  While the form is open the effect runs at its point in the level view, with the look's sprite (**Show it in the level
  view**).

**CLI:**

```cli
particles <project> [ROOM:]KEY --show | --set FIELD=VALUE | --preview S | --write-view FILE
```

The editor's preview shows dots only; the level view draws the sprite.

## Lights and fog

- The Inspector edits a light (colour, range, cone, kind, main bank, channel, "keeps lighting in ambient-only
  mode") and a fog.
- **Colour** shows the colour as the game draws it. Some older lights reach half brightness at most (the colour's
  tooltip tells you). `jadestudio-cli light --colour` and Room mood store a colour the same way, so one colour gives
  the
  same light from any of them.
- An edit of a light, a fog or any other field of a room's object also reaches the mod's copies of it in the room, in
  the same undo step.
- **Light channels:** every light has a channel (0-31, Light component > Channel). An object skips the lights of
  the channels its **Visual > Ignored light channels** ticks ("Ignore lights of channel N"), for example to keep a
  torch from lighting the wall it hangs on. Only channels 0-7 can be ignored: a light on channel 8-31 lights every
  object it reaches. The kind **unlit** never lights objects at run time.
- **Keeps lighting in ambient-only mode:** objects drawn in ambient-only mode (Draw flags > "Ambient-only
  directional mode") fold directional lights into their ambient colour; a directional light with this box still
  lights them as a light.
- Create > Omni / Spot / Directional / Ambient light, Fog; Level kit > Lighting (torches, braziers, lamps: a light
  that lights the Prince and enemies, with its flame).
- **Light the room** (level view: Room > Light the room...) bakes the room's static geometry from its lights;
  "Match the room's other objects" bakes every mod object and moves the fog to cover the room.
- **Vertex lighting** (Inspector, on a placed object): the colours the object stores for its own mesh, its baked
  lighting. It says whether the game draws them (the visual's "baked vertex colors" draw flag; without it the
  room's lights light the object at run time and the stored colours are not drawn) and how many there are.
  - **Export...** writes the object's mesh with its colours (and lightmap UVs) as a .glb. Paint it in Blender
    (Vertex Paint), export glTF with the vertex colours (Data > Mesh > Vertex Color: Active), then **Import...**:
    only the colours and lightmap UVs come back, so the points must stay where they are (change the mesh itself
    through its own .glb). Blender may reorder or split the vertices; they are matched by place.
  - **Bake for this object**: Light the room for this one object (also one of the game's own), from the room's
    enabled lights and the ambient colour it links to; Shadows and Ambient occlusion as Light the room.
  - **Fill with this colour**: every colour becomes one (alpha kept). Mid grey shows the texture as painted,
    white twice as bright.
  Each is one undo step. The object must store colours of its own and not show a LOD set. Works on the Sands of Time,
  Warrior Within and The Two Thrones.
- **Room mood over a whole level** (task): the level view's Room > Room mood in every room of the level, from the same
  presets; `level-wide --mood night` gives each room what Room mood gives it.

**CLI:**

```cli
# one object's Vertex lighting; vertex-lighting is the same command
vertex-colors <project> --room ROOM --object KEY --export F.glb | --import F.glb | --bake
    | --fill R,G,B
light <project> --room ROOM [--match] [--shadows]   # Light the room; light-room is the same
# one light
light <project> --room ROOM --set KEY --range A,B --colour R,G,B --channel N
    --keep-in-ambient on|off
# an object ignores channel 2
view <project> <object view> --set /visual/excludedLightChannels/channel2=true
level-wide --level L --mood PRESET
```

## Post effects (WW, T2T)

- The Inspector's Controllers section has a form for post-effect controllers: tint, colour scale, blur,
  brightness, colour lookup (strength, black and white point, gamma, hue, saturation: on while the saturation is
  above 0), distance, boundary envelopes. **Add block...** / **Remove block...** under the form give a volume or
  distance post effect a block it lacks (at a value that changes nothing: white tint, scale x1, blur on, brightness
  0.5, lookup off) or take one out, one undo step. The diffusion block's two switches ("Glow from the scene's alpha",
  "Blur each level") are under
  the controller's fields. The form writes as `effects --post-effect ... --set` does (one undo step).
- **Create > Post-effect volume:** a box with tint, brightness, blur.
- The Sands of Time has no post effects.

**CLI:**

```cli
effects <project> --post-effect [ROOM:]KEY
    [--set tint=R,G,B --set brightness=F --set lookup=S,B,W,G,H,SAT ...]
effects ... --add-block KIND
effects ... --remove-block KIND   # tint, scale, blur, brightness, lookup
```

## Light streaks

**Create > Effects & sound > Light streaks** makes streaks of light: thin quads from points along directions, each
as long as **Length** (plus **Length noise** by its place), coloured from **Start colour** at the root to **End
colour** at the tip, drawn additively with the game's white streak texture. The defaults are the Sands of Time sand
creatures' teleport flash: 46 streaks over a man-sized body, trailing behind him, pale gold to amber, 5 m long.

- **Layout**: sot-sand-body (the sand creatures' body: 46 points from the feet to the head, the streaks pointing away
  from a point 5 m ahead, so they trail behind the way the object faces), burst (all round from a body-high column),
  ring (outward at mid height), column (straight up from a disk). **Streaks**, **Height** and **Radius** size it.
- **Segments (advanced)**: your own list of `[x, y, z, dx, dy, dz]` (metres, the object's axes, z up, the object faces
  -Y) instead of a layout.
- **Start off**: stored at length 0, so nothing shows until a script sets the length.
- **Selector**: the number a script names the streaks by. A script shows, sizes and hides them:
  `obj.SetType23Float(8, 0, 5f)` sets the length (0 hides them), `obj.SetType23Float(8, 10, 0.5f)` the opacity,
  `SetPosition` / `SetOrientation(facing, up)` move and turn them.
- **Material**: another material of this game the level loads (empty: the game's streak material).

The level view draws every streak as the engine does (Show > Light streaks), its layouts and its noise; streaks a script shows are
drawn 1 m long while they are selected. Chains and animated objects without a drawn body are drawn by their parts.

The new object is copied from a streak object of the game (The Two Thrones: FX_PSPTrans_BEM_Chest of 900_ThroneRoom,
whose texture comes from Prince_Weapons; Warrior Within: FX_Impact_Beam of Generators; Sands of Time:
GFX_SandMan_SliceSlash_Beam2 of ACT_SandMan_01). It is always drawn (never culled). One undo step.

**CLI:**

```cli
create <project> --what light-streaks --into ROOM@X,Y,Z [--set layout=burst --set count=32
    --set length=4 --set startColour=1,0.8,0.4 --set startAlpha=0.4 --set startOff=true
    --set selector=8 ...]
```

## Effects of another game

Prefabs > Other games > **Effects**: the particle objects, lights, fogs, LOD selectors and light streaks of SoT / WW /
T2T. Place opens Create with this game's own creator (lights and fog with the source's values; particles carried field
by field, the sprite painted over the look's; light streaks on Light streaks with their points, colours, length, width
and opacity).

```cli
effects <project> --other GAME [--search T]
effects <project> --import GAME:KEY --room ROOM --at X,Y,Z
```

**Light streaks of another game** (filter: Light streaks). An object that is listed as something else too, as the
Sands of Time sand creatures' bodies (LOD selectors), is listed once more as "<name> streaks": M_SMan01_Body streaks
is the sand creature's teleport flash. A body carries several streak controllers; the one with the most points comes
over (SoT's teleport: selector 8). Skinned points become fixed segments in the body's rest pose (they do not follow
bones here), aimed as the source aims them.

```cli
effects <project> --import sot:1A0014B9 --streaks [--selector 8] --room ROOM --at X,Y,Z
    [--set startOff=true]
```

## Sky

A room open to the sky gets a dome of this game or another one (Level setup > Sky, Create > Levels > Sky; CLI `sky`).
See [Levels, rooms and zones](levels-rooms-zones.md#sky).

## Room mood

The level view's **Room > Room mood...** sets a room's ambient, fog, key light and post-effect volume and lights it in
one step, from a preset. See [Levels, rooms and zones](levels-rooms-zones.md#room-mood). CLI: `mood`.
