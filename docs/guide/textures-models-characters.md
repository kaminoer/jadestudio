# Textures, models and characters

## Textures

- **Texture editor:** double-click a texture in the Assets panel. Replace it with an image, see it on the models
  that use it. A palette (`palette-png`) opens in the texture editor too.
- **Replace a texture** (task) and **Use a texture pack** (task): see [Swaps](swaps.md).
- **Create > Texture** makes a new texture (DXT1, DXT5 or ARGB32); "Largest side" has no limit by default.
- **Create > Texture of another kind:** paletted (format 1, its own 256-colour palette; all three games) or animated
  (type 9; The Sands of Time only).

  ```cli
  create <project> --what texture-kind --set kind=paletted|animated ...
  create --describe texture-kind
  ```

- **No size limit:** openjade draws any size. Only the header's 16-bit size words bound a side.

## Materials

- **Material editor:** double-click a material or a multi-material in the Assets panel, or **Materials...** in the
  Inspector of a selected object (the level view's selection too). The view's text with its **Fields** form stays
  below, under **Text**.
- **A new material** (Create > Material) shows on a square in the level view before it is made: its texture, blending, cut-out,
  tiling and colour.
- **Texture layers** (a material): the game draws a material's layers one over the other. The list shows each layer
  with its texture; **Up** / **Down** reorder, **Remove layer** takes one out, **Add layer** adds one of a kind with a
  texture (**Choose...** shows every texture as a thumbnail: this level's, the mod's own, the whole game's; or a
  texture key of the project, a texture made in this mod by its key or `texture:created:KEY`, or **Image file...**:
  PNG, BMP, JPEG, GIF, TIFF, TGA, DDS, any
  size, made powers of two). Each layer (and each slot of a multi-material) has **Export texture...**: its texture
  as the mod has it, in its own format. Hover a thumbnail for a large preview; double-click it to open the texture's
  tab. The selected layer's fields: **Make it a** (another kind, the texture kept), **Set
  texture**, blend, colour source, UV source, every render and lighting flag (wrap, filtering, alpha test, scroll U /
  V, inactive...), the UV numbers (scale, offset: with scrolling on, the scroll rate; rotation), the alpha test
  reference and the shell count.
- **Made in this mod:** a material or multi-material from Create opens here too, placed or not; an edit writes the mod's copy
  and every placed copy (they share its key). New layers, slots and textures also go into a zone's rooms and next to
  what the mod placed in a game room. The row above the layers has **Export...**, **Rename** and **Delete**.
- **Layer kinds:**

  | Kind | What it is | Games |
  | --- | --- | --- |
  | base | the texture itself, lit by the vertex colours | all |
  | overlay | a texture blended over the layers before it by its alpha | all |
  | additive | a texture added on top (light, glow) | all |
  | detail | a texture multiplied over the layers before it; tile it with the UV scale | all |
  | chrome | a reflection texture mapped by the view, added in the material's base colour | all |
  | normal-map | the normal map of the layer before it (per-pixel light) | WW, T2T |
  | shells | the texture drawn again in shells around the mesh (fur) | T2T |

  A Sands of Time material has no normal-map layer (the game draws no per-pixel light); shells exist in The Two
  Thrones' materials only. Lightmaps are the object's, not a material layer.
- **Slots** (a multi-material: the list of materials a mesh's parts pick by number): **Add slot** (a material's key, or
  `new`: a copy of the selected slot's material, its first layer drawing the texture given), **Replace slot's
  material**, **Up** / **Down**, **Remove slot**. The meshes drawn with the multi-material keep their look: their
  parts' slot numbers follow. A slot a mesh still draws is removed only with a replacement (**submeshes take slot N**).
  A behaviour that picks a slot by number is not changed.
- Every room holding the material changes alike (rooms keep their own copies); **Only this room** edits one room's
  copy. A texture or a material a room does not hold yet goes into it where its load reads it. Each action is one
  undo step with Changes rows.
- **A model's own materials:** Replace a model offers, per material of your model, an existing slot, **New slot from
  this material** (its base colour texture as a new texture of any size, alpha mask or blend from its alpha mode, its
  normal and emissive textures as layers where the game has them), or a game material's key. New slots go at the end
  of the object's multi-material; its other models keep their look. Edit in Blender: name a material `new...` for a
  new slot from it, `mat_<KEY>` for a game material. A model drawn with one material (no multi-material, most props)
  gets one of its own from a new slot: its objects then draw that list, their old material in the slots their models
  number. A list whose other models number a slot past its end is filled up to it with its last material (what the
  game draws for such a number) before the new slots. Without a new model: Material editor > **Slots for a model drawn
  with this material alone** (pick the object, **Give it a second slot**) keeps its look (its material in every slot
  its submeshes number) and adds a slot after them.

  ```cli
  multimaterial --object OBJ --room ROOM --add-slot MATERIAL|new
  multimaterial ... --objects MATERIAL
  ```

  Double-sided is not carried over: a game material has no such setting.

- Create > Material / Multi-material make new ones.
- **CLI:**

  ```cli
  material <project> --key KEY --list | --kinds | --add-layer KIND [--texture T]
      | --remove-layer N | --move-layer N --to I | --set-layer N FIELD=VALUE...
  multimaterial <project> --key KEY --list | --add-slot MATERIAL|new [--like N] [--texture T]
      | --remove-slot N [--replace-with I] | --move-slot N --to I | --set-slot N MATERIAL
  swap <project> model --key K --file F.glb
      --materials slots|new|NAME=slot:N,NAME=new,NAME=mat:KEY
  # sets any field as the forms do
  view <project> <view file> --get [POINTER] | --set POINTER=JSON
  ```

## Models

- **Replace a model** (task, `swap ... model`): a `.glb` (or a `.gltf` with its `.bin` and images) in place of an
  object's model. Its first step searches any object or model by name, or lists the characters; a character (found
  either way) asks which part of its look next.
- **Export a model** (Inspector > **Export...**, `swap <project> model --key K --export F.glb`): the `.glb` carries the
  textures the model draws with, as PNG images on its `slot_<n>` materials (a cut-out level as an alpha mask at the
  material's own reference), found
  through the object that shows it (directly, through a LOD set or selector, or a character's pool); a texture your
  mod changed is your copy. Untick **with textures** (`--no-textures`) for the model alone. Importing it back ignores
  the images (an unchanged export changes nothing); `--materials new` reads them as any model's.
- **Replace a whole character or object** (task, `swap ... whole`): every model of a character in one `.glb`, or an object
  with what is attached to it; see [Replace a character with your own model](replace-a-character.md). The file holds one
  object per part (named after the game's object), one skeleton in one pose (two parts of a character can bind a bone
  differently in the game; the file does not), and what is worn where the game pins it. Brought back, each part gets the
  objects with its name; weights on the bone a face is pinned to become the face's own bone's, and weights on a bone a
  part does not move with go to the next one up (the check says both).
- **Hide this part:** an object that draws no model any more (Inspector > Visual > **Hide its model**, here or in every
  room; the two Replace tasks' **Hide**). The level view and the previews show it hidden.
- **Bone weights:** a vertex keeps up to four bones in the model's own skin; the game draws its **three strongest**
  (the weakest goes, wherever the file puts it), scaled to add up to 1. The swap's report counts the vertices this
  touches.
- **Edit in Blender** (on a model or a character part; the **Blender** panel): the model opens in Blender with the
  Studio's add-on loaded from its folder (nothing installed); each send from Blender comes back through the model
  swap's checks, one undo step per send. **End session...** closes the Blender started for it. What a send changes, by
  the material's name in Blender: `slot_<n>` keeps that game slot, and **a texture you painted or replaced on it
  replaces that slot's texture** (an unchanged one is left alone; every model using that texture changes too);
  `new...` makes a new slot with a new material and
  texture from it; `mat_<KEY>` uses that game material. Painted images need not be saved in Blender: the send packs
  them. A model over 150,000 vertices is not counted on every edit: **Check now** in Blender's panel does it, and
  every send. The panel and `blender --pull` take a send the same way: painted textures, new slots and the model are
  one undo step (Ctrl+Z takes all of it back). The panel asks once where the model goes (Everywhere, this level, this
  room) when it is in several rooms; the command line writes the session's room (every room when the session names
  none). Your mod's own models (a zone room's, one you inserted into a game room) open in Blender too, with your mod's
  textures.

  ```cli
  blender <project> --status | --start --key MESH [--launch] | --push | --pull [--send N]
      | --stop
  ```

  The command line's session works as the panel's: materials Blender renamed are matched to the model's slots, the
  textures are the mod's copies of textures you changed, and a mesh shown through a LOD selector or by a character
  gets the textures of the object that shows it.

- **Import geometry** (task; `import-geometry`): your own level geometry from glTF. See
  [Levels, rooms and zones](levels-rooms-zones.md).
- **LOD selector** (Create > Meshes & collision > LOD selector; `create --what lod-selector --set room=R
  --set object=KEY --set meshes=KEY,...`): an object shows another mesh far away. Not for objects that already show a
  LOD set or selector. An object with baked vertex colours: the game gives every mesh of the selector
  the object's one colour list by vertex number, so a farther mesh is accepted when its vertices are the near mesh's
  first ones in the same order; a mesh with more vertices than colours is not taken (they would draw black); any other
  needs **Use baked colours anyway** (`--set anyColours=true`). Another game's selector:
  Prefabs > Other games > Effects, LOD selectors (`effects --import sot:KEY --room R --set object=KEY --set
  meshes=KEY,...`): its switch sizes over this game's object and meshes.

## Characters

- **A character's look:** Replace a model > Characters, then the part (body, head, hair, what it carries): a `.glb`
  rigged to the character's own skeleton; all parts at once through Replace a whole character or object; its textures
  through Replace a texture. A character that shows no model of its
  own (T2T's Amir) points to the objects wearing its look on the same skeleton (PrinceFinal_Shape).
- **New enemy variant** (task; `jadestudio-cli character`): a new enemy from one of the game's: its own skin,
  stats, cloned behaviour and animations, placed in a level or a zone's room (the needed world added to the level).
- **Skeleton view:** the animation editor's Skeleton tab shows the character's bones and (Mesh / Bones) its skinned
  meshes posed by any clip. **Shown on** poses another look on the same skeleton with the clip: an outfit the game lends
  the character (The Two Thrones' Prince shapes), a costume, or a model your mod replaced. CLI: `animation <project> pose [--mesh]`.
- **Characters of another game:** Prefabs > Other games > Characters. See [Cross-game import](cross-game.md).
- **A character with your own rig:** Prefabs > Characters > **New character from a rigged file...** takes a `.glb` or
  `.gltf` with an armature of any bone names (up to 63 bones: Blender, Mixamo...), the mesh bound to it, its materials
  and its animations. Its bones, skinned mesh, materials (each with its own texture from the base colour image, else a
  flat colour), and a bank holding every animation of the file (sampled at 30 keys a second) are written as new
  objects into the level view's room (a game room or a zone's), standing where the view looks, one undo step. Pick the
  clip it **plays**: it loops from the moment its room loads; the other clips follow in its bank. An armature's scale
  (Mixamo's 0.01) is baked into the bones' positions; scale keys are not kept (the game's bones have no scale). It
  runs no behaviour (see [What is not possible](not-possible.md)). The skeleton view, the rig view and the bank editor
  show it like any character.

  ```cli
  character <project> --new FILE.glb --into ROOM[@X,Y,Z] [--name N] [--play CLIP] [--yaw D]
  character --new-sample FILE.glb   # writes a small rigged model to try it with
  ```

  - **In game:** walk to it in its room: the model stands where it was placed, drawn with its textures, playing its
    clip in a loop; it is lit like the room's other characters and the Prince walks through it (it has no
    collision).
- **The Prince's look per area:** Level setup > Player look (`player-look`): the Prince wears another game's Prince
  inside a look zone. See [Cross-game import](cross-game.md#the-princes-look-per-area).
- **Models over 65,535 vertices:** the game draws at most 65,535 vertices per model, and a bigger model is refused
  when it is imported (geometry, Replace a model, a character's look, Edit in Blender). A mod made for openjade
  only can turn on **Mod > Mod properties... > Allow models over 65k (openjade only)**
  (`mod <project> --properties --wide-models on`; `--allow-over-65k` on a command for that run): a static model is
  then written with 32-bit indices and a skinned one split into draws of at most 48 bones. openjade draws the whole
  model; the original game does not. Imported
  level geometry stays within 65,535 positions and texture coordinates per node.
- **A whole character replaced, step by step:** [Replace a character with your own model](replace-a-character.md).

## Objects and their parts

- **Inspector:** transform, visual, light, particles, collision shapes, controllers, behaviour of the selection.
- **Draw order (Inspector > Visual):** **Draw priority** (-4 to 3, default 0) orders see-through things: blended meshes
  and particles draw in 8 groups, -4 first (behind) to 3 last (in front), by distance only within a group; overlapping
  decals follow it too. Opaque meshes ignore it (the nearest is in front). The other switches are under **Draw flags**
  (depth test off: draws over everything; force / never transparent sorting) and in the material's options (no depth
  writes with a negative depth bias: a decal). CLI: `view <project> <object view> --set /visual/drawPriority=2`.
  Next to it, **Draw after decals** moves the mesh into the group drawn after decals, and **Draw before
  transparency, depth test off** draws it just before the see-through things without the depth test (with both:
  the depth test is off only for what draws before the world's objects). Either one also keeps the mesh out of
  water refraction. CLI: `view ... --set /visual/modes/afterDecals=true` (`/visual/modes/beforeTransparency`).
- **Ignored light channels (Inspector > Visual):** "Ignore lights of channel N" (N = 0-7) makes the object skip
  every light of that channel (a light's channel is in its Light component). CLI:
  `view ... --set /visual/excludedLightChannels/channel3=true`.
- **Update and behaviour flags (Inspector):** objects with a behaviours section: "Sways in the area's wind",
  "AI suspended at start" (WW/T2T: until an event wakes it), "Its collision blocks cloth and rope points",
  "Freeze animation and AI while not drawn", "AI keeps running during in-engine cutscenes", what in-engine
  cutscenes record of it, the sound roll-off switches and (T2T) "Use the four chosen lights". Hover a box for what it
  does; FLAGS.md in the project folder lists them all. CLI: `view ... --set /render/updateOptions/freezeWhenNotDrawn=true`,
  `/render/behavior/aiSuspended`, `/header/stateFlags/windReceiver`, `/render/soundRolloff/flags/noMaximumDistance`,
  `/render/lightSelection/useAuthoredLights`. Structural switches ("Direct wind target", "Four chosen lights are
  stored") are shown, not changed: add or remove those parts with Inspector > Structure.

- **Controller switches:** the Controllers section shows named switches for wave deformations (axis, axial, vertex
  alpha, noise), shadows ("Clear the shadow each frame"), camera placement (`placement`: screenPlane, aroundTarget,
  fromTarget), physics (start at rest, attached to its target, no collision with objects; per point: fixed,
  independent...), dissolves and post-effect diffusion.
- **Inspector > Structure:** add or remove parts (visual, animation, parent, behaviour, script properties, collision,
  navigation links, sound roll-off...) and controllers, copied from a donor object of the same room.

  ```cli
  object <project> --room R --object K --structure | --add PART --from DONOR | --remove PART
      | --add-controller --from DONOR[:N] | --remove-controller I
  ```

- **Rename, delete, re-parent:** the Outliner and the Inspector.

  ```cli
  object --rename NAME
  object --delete KEY,...
  object --reparent PARENT|none
  ```

- **Collision:** the level view toolbar's **Collision** box moves, turns or scales a shape; **Collision tools** has
  exact numbers and **Paint faces** (a game material of the mesh's table). Boxes turn in quarter turns; **Convert this
  box to a mesh** makes it a mesh of its 12 faces (its game material kept) that turns any way (`--to-mesh`).

  ```cli
  object --collision [--shape I --move X,Y,Z --scale X,Y,Z --turn D | --paint --at X,Y,Z
      --radius R --material TAG]
  ```

- **Game materials:** Create > Game-material table; Create > Game materials of another game (an entry is taken
  only when this game's own table uses every value it carries). A table works for collision your mod added too (a
  zone's room, or geometry put
  into a game room): .
- **Raw editor** (Full mode): **Override with a file...** / **Revert override** for any block.

  ```cli
  raw <project> --pack P --list | --block KEY --extract F | --override F | --revert
  ```
