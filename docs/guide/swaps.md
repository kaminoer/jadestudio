# Swaps: the quick tasks

The tasks are one-page wizards for the common changes. Open them from the **Tasks** panel, the start page, the
**Mod > Change the game** menu, Ctrl+T (type the task's name) or the command palette (Ctrl+Shift+P). Every place lists
the same tasks, each once. A task the open game cannot do is greyed, with the reason in its tooltip. Each ends in one
undo step with a Changes row.

| Task (Studio) | What it does | CLI |
|---|---|---|
| Replace a texture | Your image (PNG, TGA, BMP, JPEG, DDS; any size) in place of a game texture, with every mip level (**Make full mipmaps**) | `swap <project> texture --key KEY --file IMAGE` |
| Replace a model | A `.glb` (or `.gltf` with its files) in place of a model: search any object or model (a sword, a prop), or pick a character and then the part of its look (body, head, hair), rigged to its own skeleton. A character's textures go through Replace a texture | `swap <project> model --key KEY --file F.glb` (a character's part: its mesh key) |
| Replace a whole character or object | A character with every model it shows and what it wears (a face or hair that is a character of its own), or an object with what is attached to it, saved as one `.glb` on one skeleton and brought back part by part: parts are matched by name, kept when unchanged, or hidden; a new material is made once for all of them; the result is tried with any clip first. See [Replace a character with your own model](replace-a-character.md) | `swap <project> whole --key KEY --list \| --export F.glb \| --file F.glb [--part PART=OBJECT\|keep\|hide]` |
| Replace an animation | A `.glb` (or `.gltf`) animation on the same bones | `swap <project> animation --key KEY --file F.glb` |
| Tweak a character's stats | Health, speed, damage... values of a character or enemy. **This one only** writes just the values you changed as the object's own, in every pack that lists it (the same edit as Enemy difficulty and the CLI); **Every instance** changes the behaviour's starting values | `variables <project> --room R --objects K,... --set NAME=VALUE` |
| Use a texture pack | A folder of textures matched to the game's by key or name; each is converted once and written to every room holding it, with other textures for chosen rooms | `texture-pack <project> --import DIR [--pick KEY@ROOM=FILE]` |
| Export textures | A character's (outfits without animations of their own too), a level's or the whole game's textures as PNG, DDS or as stored, to paint | `swap ... --export FILE`, `texture-pack --export DIR [--character KEY] [--format png\|dds\|own]` |
| Replace a sound or music | A WAV, OGG, FLAC or MP3 file in place of a game sound; **Open the Sounds panel** for the rest | `simple <project> sound BANK EVENT FILE` |
| Replace a video | Your video (or a gallery still) in place of a game video; **Open the Videos panel** to list and play them | `simple <project> video TARGET FILE` |
| Change a text | A menu text or a tutorial hint, in any language; **Open the Text panel** for subtitles and new languages | `simple <project> text KEY TEXT [--tutorial]` |
| Room mood over a whole level | The level view's Room mood in every room of the level: the same presets or your key light and fog colours | `level-wide <project> --level L --mood PRESET` |
| Swap a level's enemies | Every enemy of one family a level spawns becomes another family | `level-wide <project> --level L --roster FROM:TO` |
| Enemy difficulty | Scale the enemies' health and damage; **Only these families** picks the families scaled | `level-wide <project> --difficulty --health X --damage Y [--families a,b]` |
| Fonts, menus and saves | See [UI and progression](ui-progression.md) | `ui ...`, `menus ...` |
| Build and share | See [Getting started](getting-started.md) | `jtmod`, `mod --conflicts` |

Everything your mod added works the same way as the game's own assets: the textures, meshes, materials, collision and
vertex colours of geometry you imported into a zone or into a game room (Import geometry, Create's static mesh, Copy
into level, the material editor's new textures), and the objects your mod placed. The first edit gives the asset its
own file in the mod (in the same undo step); export, swap, the material editor, collision edits, game-material tables,
object edits, texture packs (`--room` of the room) and Edit in Blender read and write it like any other.

## Notes

- A swap is converted and checked before it is written.
- A model swap and edits of the objects that show the model (a rename, a structure change, a move) go together in any
  order, before or after the swap, with undo and redo between: the objects take the new model's vertex colours and bounds.
- `--export` writes the asset as the mod has it (a texture as `.png` or its own format, a model as `.glb` carrying the
  textures it draws with as PNG images on its `slot_<n>` materials; `--no-textures` for the model alone, as the
  Inspector's **with textures** box). Importing the file back ignores those images: an unchanged export changes nothing.
- Every place that takes a `.glb` also takes a `.gltf` with its `.bin` and image files beside it (Replace a model,
  Replace an animation, Replace from file, the character's model, New clip, Import geometry).
- A model or animation swap lists what the import leaves out or changes: a vertex weighing on four bones (the game
  draws its three strongest, scaled to add up to 1), an animation's scale tracks (the game's animations have none),
  animated nodes that are not bones, bones the clip did not animate (they get new channels), cubic-spline tracks
  (sampled into keys at every frame of the clip's rate).
  "Edit in Blender" is `--export`, your edit, then `--file` (or the Blender panel, see
  [Textures, models and characters](textures-models-characters.md)).
- A swap without `--room` writes every room that holds the asset (converted once), your mod's own copies under the same
  key included (an object copied into a zone keeps the game's key when its content is the game's); `--room R` writes
  only that room's copy; `--match-size` (**Resize to the texture's size** in every
  panel) resizes an image to the texture's size. There is **no size limit**: openjade draws any size; DXT sides are
  rounded up to multiples of 4, and the image keeps its own size. A texture with mip levels keeps the levels the game
  can store: the game halves each level's size in whole 4 x 4 blocks, so power-of-two sides keep every level, sides
  that stop halving evenly keep fewer (a 300 x 200 texture keeps only its full-size level). Use
  `--match-size`, or a power-of-two image, to keep them all. A 4-bit paletted texture with `--keep-palette` needs an
  even number of texels (width times height).
- Every place that turns an image into a texture does it the same way, so the same image and options give the same
  texture whichever you use: Replace a texture, **Replace from file...** (and the check step before it), texture packs,
  Edit in Blender, menu and HUD textures, character variants, a cross-game look, Create > Texture, Import geometry and a
  particle effect's sprite. They read PNG, JPEG, BMP, GIF, TIFF, TGA and DDS, and resize with one filter: the nearest
  texel (it never makes a colour the image does not have, so pixel art stays sharp and a paletted texture keeps its
  colours).
- A model swap (the Replace a model task, Edit in Blender, `swap model`, `blender --pull`) runs the same checks
  everywhere: the game's limits (65,535 positions and texture coordinates), the rig against the skeleton (joints with
  weight that are not its bones, 100 bones at most, a 4th weight), normals and texture coordinates, the size against
  the model now, and which slot each material takes. The command line prints them; a model with an error is not written.
- A model is written to every room that holds it. Rooms that hold the same shape with other settings (Warrior Within's
  cutscene rooms hold copies of the Prince and of Mahasti) are among them and keep their settings; a room with another
  shape under the key is left as it is.
- **Hide this part** (Replace a model > Part, Replace a whole character or object, Inspector > Visual > **Hide its
  model**): the object draws no model, in every room or one; its bones, collision and behaviour stay. **Show** takes
  it back.

  ```cli
  object <project> --hide KEY,... [--room R]
  object <project> --show KEY,... [--room R]
  ```

- **Try it with a clip** (Replace a model on a character's part, Replace a whole character or object): the character with
  the new model moves with the animations of any character on the same skeleton; bones are matched by name.
- The Studio's Replace tasks, **Replace from file...** (Inspector, texture and model editors) and Edit in Blender write
  exactly what `swap` (and `blender --pull`) writes. When the asset is in several rooms the Studio asks where:
  **Everywhere** is a swap without `--room` (with a texture made in Create, its library entry too), **This room** is
  `--room` of that room, **This level** writes the rooms of that level only.
- The pickers of the Replace tasks list your mod's own textures, models and animations too (a zone room's, blocks you
  inserted into a game room, textures made in Create); the browser and the material editor show their thumbnails. An
  editor opens such an asset before it has a file in the mod; the first save gives it one, in the same undo step.
- Enemy difficulty works on all three games. On T2T damage goes up in whole steps (x1 to x4), and the sand guards,
  dark warriors, guards, sand gate guards, thralls, archers and the Brute keep their own numbers.

## Texture packs: one texture everywhere, others per room

A texture (one key) has a copy in every room that loads it. A pack converts each texture **once** and writes the same
result to every copy, so a key held by 12 rooms costs one conversion, not 12. To give some rooms another texture:

- name a file `KEY@ROOM.png` (ROOM is the room's name, its stem before `_wow_`, or its key): that room gets it, the others
  keep the pack's `KEY.png`;
- or click the row's **Rooms...** button in Use a texture pack: tick rooms, then **Use a texture for the ticked...**,
  **Keep the game's texture there** or **Back to the pack's texture**. **Save the per-room choices into the folder**
  writes them into the folder's `texturepack.json`, so the pack keeps them;
- on the command line, `--pick KEY@ROOM=FILE` (or `=keep`), `--save-picks` to store them, and `--rooms KEY` to list the
  rooms of a texture.

Each different texture is converted once too: a cat for 11 rooms and a bird for one is two conversions. Files can be
PNG, JPEG, BMP, TGA, GIF, TIFF or DDS. A DDS put onto a DXT texture is used as it is (its own compression and mip
levels); anything else is compressed in the game texture's own format. Export textures saves PNG (to paint), DDS (DXT
textures exactly as stored, the others as uncompressed DDS) or each texture as it is stored, and writes the rooms your
mod already gave another texture as `KEY@ROOM` files listed in `texturepack.json`, so the folder imports back to the
same mod. The textures of rooms your mod adds (zones) and the textures it put into game rooms are included.

### Big packs: archive dumps, full mipmaps, chosen levels

- **Archive dumps.** A folder of textures dumped from the game's archive, named `KEY_BIN@OFFSET.dds` (for example
  `01004F3F_FF08FE21@099B7800.dds`), is taken as it is: the first 8 hex digits are the texture's key and the file is for
  every room holding it, like `KEY.dds`. A `manifest.csv` in the folder with `key` and `file` columns gives each file's
  key (other columns are ignored); it is read before the names.
- **Make full mipmaps** (on by default). Upscaled packs often keep the original's mip levels: a 2048 texture with one
  level, or six of the twelve it needs. Far away such a texture shimmers. With the option on, a DXT texture with fewer
  levels gets the missing ones down to 1x1, made from its base level in linear light, with the see-through share of
  fences, leaves and grilles kept on every level, and compressed in the texture's own format (DXT1, DXT3 or DXT5). The
  file's own levels are kept. A 32-bit or paletted texture gets the levels the game texture has.
  On the command line: `--no-full-mips` turns it off.
- **Chosen levels.** Apply the pack everywhere, or tick one or more levels in the list next to **Everywhere**: only their
  rooms get the pack. On the command line: `--level LEVEL` (the level's rooms' name before `_wow_` / `_wol_`, as
  `615_Forge`) and `--room ROOM`, both repeatable.
- The command line's report counts the files taken and refused (grouped by reason) and the textures of the chosen rooms
  the folder has no file for (`--list-uncovered` lists them). `--dry-run` converts and checks everything and writes
  nothing.

### Paletted textures

Many textures are paletted: each texel is an index into a palette of 256 (or 16) colours, and several textures often
share one palette. They export as PNG (or DDS) in their palette's colours. When you import one:

- if every colour of your texture is in its palette (you repainted it with the palette's colours, or it is the export
  unchanged), it stays paletted, exactly as you painted it;
- otherwise it becomes a **32-bit texture**, every colour kept. Its palette is left alone, so the other textures
  sharing it do not change;
- tick **Keep the palette** (`--keep-palette`) to keep the palette instead: colours it does not hold change to the
  nearest one it has. Every panel that replaces a paletted texture offers it (Inspector, texture editor, Replace a
  texture, texture packs, menu and HUD textures).

The report says how many paletted textures became 32-bit. Replace a texture and the texture editor's Replace work the
same way. This covers the palettes of all three games: a texture's own palette, and the engine's fixed 16-colour
palettes Sands of Time uses.

### TGA textures and palette-index textures

Some older textures are stored as a whole TGA file (The Two Thrones has 35, Warrior Within 8, Sands of Time 1). They
export as PNG or DDS like any other, and any file imports onto them: it is written as a TGA of the game's depth (24 or
32 bits; a 24-bit one with see-through texels becomes 32-bit).

A palette-index texture (one in Sands of Time, one in Warrior Within) holds only indices; another texture binds its
palette. It exports as grey levels, one per index, and imports the same way: the grey levels of your file are its
indices.
