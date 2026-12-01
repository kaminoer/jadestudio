# Tutorial f: Endless Battle — building a custom arena mod (Warrior Within)

This guide walks you step by step through recreating the **Endless Battle** mod for *Prince of Persia: Warrior Within* entirely in the **Jade Studio GUI**. By the end, you will have a standalone custom battlefield level (`BATTLEFIELD`) with imported terrain and ruins, custom materials and textures, baked shadows and lightmaps, live character lighting and shadows, fire/smoke/ember particle effects, a background fighting army, continuous escalating enemy waves with periodic Brute bosses, a climbable Water Sword pickup, an intro cutscene, a hidden Dahaka easter-egg ending, a full results screen, and layered battle audio.

---

## Overview of what you will build

| System | Assets & Jade Studio GUI tools used |
|---|---|
| **Map & terrain** | **Room > Build in Blender**, **New zone (Blockout)** + **Import geometry** (`.glb`, seen in the view before it is imported, linked to its file), **Create > Block**, soft ground blending, **Collision tools**, **Fight poles** |
| **Textures & materials** | **Texture editor**, **Use a texture pack**, **Material editor**, **Make normal maps from textures**, **Inspector > Visual** draw flags |
| **Sky, mood, lights & shadows** | **Level setup > Sky** (the dome shown in the level), **Room > Room mood** (live preview, **Character shadows**), **Level kit > Lighting**, **Create > Omni / Directional light**, **Room > Light the room** (shadows, AO, lightmaps, shadow receivers) |
| **VFX & props** | **Create > New particle effect** + **Particle editor**, **Level kit > Interactive** (health fountains), **Prefabs**, **Create > Kill zone** |
| **Player loadout & sword** | **Level setup > Player start**, **Room > Traversal check**, **Create > Sword pickup** (Water Sword) |
| **Background army** | **Mod > Create new > Battle crowd** (28 fighting pairs in a ring around the arena) |
| **Combat loop** | **Mod > Create new > Endless waves** (continuous battle, squads, Brute bosses, escalation tiers, self-heal, bounded navigation grid) |
| **Audio** | **Mod > Create new > Level music and ambience** (7-track fight playlist, battle ambience at crowds, fire crackle/bonfire emitters, fight one-liners dialog bank, enemy sound banks), **Sounds panel** (custom sound bank for the easter egg) |
| **Cutscenes & Results** | **Mod > Create new > Cutscene** (`BF_Intro` on load, `BF_Dahaka` trigger on arch), **Endless waves > Results screen** |
| **Optimization & shipping** | **Level setup > Performance**, **Level setup > Check level**, **Compact the room**, **Play**, **Build `.jtmod`** |

### Working in the level view

Every place in this tutorial can be typed, but you rarely need to. With `BATTLEFIELD` open in the level view:

- The guided tasks (Import geometry, Cutscene, Battle crowd, Endless waves, Level music and ambience, ...) and the **Room** tools stay open **beside the view** while you click in it, and start on the open level.
- **Pick** takes a point with a click and the eyedropper takes an object (**Esc** ends either). Rings, boxes, points, aims and paths show as **handles**: drag them and the numbers follow. **Shift** moves a handle up and down, **Ctrl** snaps it.
- **Draw in the view** draws a path: click its nodes, drag them, **Del** removes one.
- **Place** carries a ghost under the cursor: **R** turns it, **G** snaps it to a grid, a click puts it down. With **Keep placing** every click puts down another, until **Esc**.
- The coordinates below are the ones Endless Battle uses: type them for an exact copy, or drag to taste.
- The **Show** menu draws what the game draws: **Particles**, **Enemies at spawners, the Prince at checkpoints**, **Characters stand**, **Sound ranges**, **Listen**, **Water**. **Measure...** shows distances and what the Prince can jump or reach.

---

## 1. Create the mod and the Blockout zone

1. Open your unpacked **Warrior Within** workspace in Jade Studio.
2. Create a new mod: **Mod > New mod...**
   - **Name**: `endless_battle`
   - **Title**: `Endless Battle`
   - Fill in your author name, version, description, and optional mod card image.
3. Prepare your base arena `.glb` file (for example in Blender) with:
   - Your main battlefield floor, surrounding hills, walls, and static ruins.
   - An optional empty node named `spawn` where the Prince should start (otherwise Jade Studio places the checkpoint on the highest walkable floor near the origin).
   - **Soft transitions between ground textures** (optional but recommended for dirt/sand/grass borders): duplicate the border triangles into their own node, assign a glTF material with `alphaMode: BLEND` (or `extras.blend: "over"`), and paint vertex alpha (`COLOR_0`) fading from `1` to `0`. Parts drawn *over* automatically get no collision and keep their vertex alpha across light bakes.
   - **Surface overrides** (optional): set glTF custom property `extras.surface` on nodes to `floor`, `ledge`, `wall`, `wallrun`, `column`, `pole`, `beam`, `nograb`, or `fightpole` to control parkour detection at import (the add-on's **Level geometry** panel sets it for you, see 2.2).
   - **Things placed with the import** (optional): empties named `kit:torch`, `enemy:brute`, `light:omni`, `checkpoint`, `trigger`, `sound:...`, `particle:...` or `create:...` become those things where they stand; an empty's custom properties are the thing's settings.
4. Create the zone: **Mod > Create new > New zone...**
   - **Name**: `BATTLEFIELD`
   - **Template**: **Blockout**
   - **File**: pick your base `.glb` terrain file.
   - Click **Plan the zone**, review the summary, and create it.
   - Jade Studio places the new zone at its **zone origin** `(1500, -1500, 0)`, creates its room (`BATTLEFIELD_wow_...`), adds the Prince's technical worlds and parkour move kits, creates a start checkpoint, and generates an initial navigation grid.
5. Open the new level from **Assets > Levels > BATTLEFIELD** (or press **Ctrl+T**).
6. Make it selectable from openjade's Special Load list: open **Mod > Level setup > Order and Special Load**, insert `BATTLEFIELD` into the level order, and save.

---

## 2. Import additional geometry, set up collision, fight poles, textures, and materials

Rather than putting every ruin and prop in one giant `.glb`, split modular sets (terrain, extra ruins, climbable arch, sword tower, fight trees) so you can replace or tweak individual pieces without rebuilding the whole zone.

### 2.1 Importing modular `.glb` geometry sets
1. **Build beside the level** (optional): open **Room > Build in Blender...** and click **Open in Blender**. The room (or **Every room of the level**) opens in Blender as a reference with its textures and its collision as a hidden wire mesh; none of it is ever imported again. Model your ruins around it, then use **Export for Import geometry** in the sidebar's **Jade Studio** tab.
2. With `BATTLEFIELD` open in the level view, choose **+ Add > Import geometry...** on its toolbar (or **Mod > Create new > Import geometry...**).
3. Choose your `.glb` file (for example `BF_TERRAIN.glb`, `BF_EXTRAS.glb`, `BF_FIGHTTREES.glb`, `BF_ARCHCLIMB.glb`, `BF_SWORDTOWER.glb`, `BF_RUINARCH.glb`).
4. In the import form's **Options** step:
   - **Where**: the file already stands in the level view where it will land, its triangles in the colour of their surface (grey ones do not collide), green lines for the ledges the Prince will grab, orange for rails, yellow for columns, bars and beams. Drag its point and arrow, or set **Offset**, **Turn** and **Scale**; tick **Objects turn about their own foot** so each piece gets its own pivot.
   - **Blending (soft transitions)**: verify any ground-overlay materials are set to **over** (`BLEND`) and foliage/banners/spears to **cutout** (`MASK`).
   - **Surfaces (traversal)**: override any node's parkour surface if needed, and watch the edges in the view follow (for example set trees meant for pole-spins to `fightpole`).
   - **Game materials**: keep the `.glb`'s own textures, or draw a material with one of the game's; **Choose...** shows them as thumbnails (this level's, the mod's own, the whole game's).
   - **Lighting**: pick **Quick** (flat ambient, ready for **Light the room** later) or **Vertex** if you baked vertex colours (`COLOR_0`) / lightmaps (`TEXCOORD_1`) in Blender.
5. Click **Plan the import**, read the review, then import. Repeat for each `.glb` set.
6. **Changing a piece later**: each import stays linked to its file. After exporting it from Blender again, click **Imported files > Import again** (or tick **Import again when a file is saved**): the new geometry comes in place, and its room, position, materials, surfaces, recorded lighting and whatever names its objects are kept.
7. **Plain pieces without Blender**: **Mod > Create new > Meshes & collision > Block** makes a box, ramp, stairs, room, column, beam or pole, sized by its handles in the view. **Array...** on the toolbar repeats a selection in a row, along a path or round a point (palisades, spears, grave markers); **Save as prefab...** keeps a group for reuse.
8. If you replace an older mesh (like an initial road or blockout piece), select the old object in the level view and press **Delete** → **Delete cleanly** so no dangling references remain.

### 2.2 Making walls runnable, poles swingable, ledges grabbable, and fight poles

In the Jade engine, parkour works through two things on an object's **collision mesh**:
- **Game-material flags on faces** (e.g., whether a steep wall allows wall-running, or whether a column/ladder face can be caught in mid-air).
- **Collision events (line segments)** stored along edges or axes (ledge grab lines, swing-pole axes, column axes, beam lines, fight-pole axes).

You can set these **in Blender before export**, **during Import geometry**, **after import in the Jade Studio GUI**, or by placing ready-made **Level kit** parkour pieces.

#### Complete surface-type reference

| What you want | Surface value | How it works in-game | Best way to make it |
|---|---|---|---|
| **Wall-runnable wall** (run up or along) | `wallrun` (or `auto`) | **Wall-running is ON by default** on any steep wall without the "no wall run" material flags (`0x10000` / `0x20000`). Use `wallrun` to force it on. | Default on steep imported walls; set `extras.surface = "wallrun"` or name the node `..._wallrun` to be explicit. |
| **Non-runnable wall** (blocks wall-run) | `wall` / `nowallrun` | Assigns the game's "no wall run" material (`0x10000 \| 0x20000`) to steep faces so the Prince cannot run up or along it. | Set `extras.surface = "wall"` (or `"nowallrun"`), or pick **Surface: `wall`** in **Import geometry** / **Inspector > Traversal**. |
| **Grabbable ledge / climbable top** | `ledge` (or `auto`) | Auto-detected on convex top edges with a drop ≥ `1.0 m` and a lip ≥ `0.25 m` (classified automatically as ledge, overhang, free-hang, or balustrade rail). Also gives floors a **take-off edge** so the Prince jumps across gaps instead of rolling off. | Automatic (`auto`), or force with `extras.surface = "ledge"` / `extras.grab = true`. |
| **Non-grabbable edge** | `nograb` | Suppresses ledge-grab events on that object (useful for decorative trims or rocks you don't want the Prince catching). | Set `extras.surface = "nograb"` or `extras.grab = false`, or name the node `..._nograb`. |
| **Swing pole (horizontal bar)** | `pole` (or Level kit) | Writes a single horizontal **pole event** (`0x1000`) along the bar's axis so the Prince catches and swings from it. | **Easiest:** **Prefabs > Level kit > Parkour > Swing bar** (WW/SoT). **Custom mesh:** model a horizontal bar as its own node and set `extras.surface = "pole"` (or **Inspector > Traversal > Surface: `pole`**). |
| **Climbable column (vertical pillar)** | `column` (or Level kit) | Writes a vertical **column event** (`0x20`) along the axis AND assigns the column catch material (`0x2` + no-wall-run) so the Prince can grab it in mid-air and climb up/down. | **Easiest:** **Prefabs > Level kit > Parkour > Column**. **Custom mesh:** model the vertical pillar as its own node and set `extras.surface = "column"`. |
| **Walkable balance beam** | `beam` (or Level kit) | Writes a **beam event** (`0x80000`) along the beam's axis so the Prince balances and walks along it. | **Prefabs > Level kit > Parkour > Beam**, or custom node with `extras.surface = "beam"`. |
| **Fight pole (WW combat spin)** | `fightpole` | Writes a **fight-pole event** (`0x2000000`, `2 m` tall) on the trunk axis + catch material (`0x2`). In combat with sword drawn, attacking toward it swings the Prince around the trunk kicking nearby enemies (never climbed). | Select any tree/column in the level view → **Inspector > Traversal > Make it a fight pole** (tick **Straight trunk**, radius `0.2–0.3 m`, keep `1.5 m` around it clear), or tag `extras.surface = "fightpole"` in glTF. |
| **Ladder, Rope, Wall Banner, Trapeze** | Level kit | Require specialized collision/animation/behaviour setups beyond a plain static mesh. | Place from **Mod > Create new > Place from the Level kit... > Parkour** (`Ladder 6–15 m`, `Rope`, `Wall banner`, `Trapeze`). |

#### Five ways to author traversal surfaces in the GUI

1. **In Blender (before export, fastest for whole structures like `BF_SWORDTOWER.glb` or `BF_ARCHCLIMB.glb`)**:
   - Keep each parkour element (each swing pole, column, beam, climbable wall, or fight tree) as a **separate object/node** in Blender.
   - With the Jade Studio add-on (**Room > Build in Blender...** loads it): select the objects and set **Surface**, **Grab edges** and **Collision** in the sidebar's **Level geometry** panel; **Make collision helper** adds a simplified copy, a box or a convex hull as `<name>_col`, and **Show grab edges** draws the edges the Prince will grab. **Export for Import geometry** writes the settings with the file.
   - Without it: select the object → **Object Properties > Custom Properties > New**:
     - Name: `surface`, Value: `wallrun`, `wall`, `ledge`, `nograb`, `floor`, `column`, `pole`, `beam`, or `fightpole`.
     - Optional: Name: `grab`, Value: `true` or `false` (overrides ledge detection).
   - When exporting glTF (`.glb`), tick **Include > Data > Custom Properties** so Blender writes `extras.surface` into the `.glb`.
   - *(Shortcut: putting keywords like `ledge`, `nograb`, `floor`, `wallrun`, or `nowallrun` in the node's name — e.g., `Tower_WallRun_01` — is also recognized automatically at import.)*
2. **During Import geometry or Create > Block**:
   - In **Import geometry**, set the **Surface** column per node to `auto`, `floor`, `ledge`, `nograb`, `wall`, `wallrun`, `column`, `pole`, `beam`, or `fightpole`; the preview in the view shows the edges each choice gives. (**Create > Meshes & collision > Block** makes columns, beams and poles that work as they are.)
3. **After import, on any placed object in the level view**:
   - Select the object and open **Inspector > Traversal**:
     - Change **Surface** (plus **Grab edges** / **Wall runs**) and click **Apply** to rebuild that object's collision events and face materials in one undo step. Poles and beams follow the part, so a diagonal bar keeps its slope.
     - Click **Make it a fight pole** for Warrior Within combat poles (tick **Straight trunk** with radius `0.2 m` so irregular tree trunks grip cleanly from all sides).
     - Click **Top and way up** to inspect every standable floor, grab edge, and climb path from the ground to the top of a tower or arch.
   - For fine-grained per-face control on a single mesh (for example making only one section of a wall non-runnable), turn on the toolbar's **Collision** toggle and use **Collision tools > Paint faces** to paint specific game materials onto individual triangles.
4. **By hand, edge by edge** (Collision tools, or **Inspector > Traversal**):
   - **Grab edges and lines, one by one**: the object's edges are drawn and listed. Click one, drag its ends, change its **Kind** (ledge, overhang, free edge, rail, beam, pole, column, ladder...), **Delete this edge**, or draw a new one by clicking its two ends; then **Write the edges**.
   - **Another shape, or its model's shape**: add a box, sphere or cylinder placed in the view, or the model's own triangles (also for an object without collision), or rebuild the collision from the model.
   - **Set pivot** (**Inspector > Transform**): put the point the object turns and scales about at its **Foot** or **Middle**, or drag it; what is drawn and collided with stays where it is.
5. **Always verify with the Traversal check**:
   - In the level view, open **Room > Traversal check** (and toggle the **Ledges and wall runs** overlay in the toolbar).
   - It runs each game's actual Prince move queries (running jumps up to `6.5 m`, wall runs, wall jumps / chimneys between walls `≤ 3 m` apart, column catches, beam ends, fight-pole grip angles, and climbing down) and highlights any broken gap, missing take-off edge, or blocked pole directly in the 3D viewport.
   - After editing collision or adding fight poles, regenerate **Room > Enemy navigation...** so enemies walk cleanly around trunks and obstacles.

### 2.3 Editing textures, materials, normal maps, and draw flags
1. **Swapping individual textures**: double-click any imported texture in **Assets** to open the **Texture editor**, then click **Replace...** with a PNG/DDS/TGA image (openjade supports any resolution).
2. **Batch texture swaps (Texture pack)**: for upgrading multiple imported textures at once, use **Mod > Change the game > Use a texture pack...**, point to a folder of `<KEY>.png` files, preview, and apply.
3. **Editing materials**: select an object and click **Inspector > Materials...** (or double-click a material in **Assets**) to open the **Material editor**.
   - Reorder, add, or remove texture layers (`base`, `overlay`, `additive`, `detail`, `chrome`, `normal-map`). **Choose...** picks a layer's texture or a slot's material from thumbnails; **Export texture...** saves the one it has.
   - Toggle render flags (wrap U/V, alpha test, no depth writes, scroll U/V) and UV scale/offset.
4. **Generating normal maps**: open **Room > Make normal maps from textures...** in the level view.
   - Scope: **This room** (or **This level**).
   - **Relief**: `1.0`; **Lights for the relief**: `12` (so your key and fill lights join the per-pixel bank).
   - Click **Plan** to inspect the lit previews, then **Apply**. Toggle **Show > Normal maps** to preview relief in the viewport; the level view draws the shine of the lights flagged for per-pixel lighting too.
5. **Draw flags**: for thin props like spears, shields, or distant towers that need two-sided rendering or special sorting, select the object and adjust **Inspector > Visual > Draw flags** (and **Draw priority** `-4..3` for transparent layers).

---

## 3. Sky, Room mood, lights, dynamic shadows, and baking

Warrior Within combines **baked vertex colours + floor lightmaps** on static geometry with **run-time lights + shadow projectors** on the Prince and enemies.

### 3.1 Adding the Sky
1. Open **Mod > Level setup > Sky** (or **Create > Levels > Sky**).
2. Choose a stormy Warrior Within sky with **For the whole level** ticked — in Endless Battle, the final sky is **`ww-dark-storm`** (`120_Ciel_Skydome` with `120_Ciel_clouds01` and `120_Ciel_clouds02`).
3. Click **Show it in the level** to see the dome itself, try others the same way, then **Keep it** (or **Take it back**). The sky pieces are excluded from light baking automatically.

### 3.2 Setting the Room Mood
1. In the level view, open **Room > Room mood...**. It opens on the room's own values; with **Preview in the view** ticked the view is lit by the fields as you change them (ambient, fog, the key light with quick shadows, tint, brightness, blur).
2. Configure the atmospheric base (or start from a dark outdoor preset and tweak):
   - **Ambient**: muted grey-ash (`R: 0.24, G: 0.235, B: 0.235`).
   - **Fog**: matching atmospheric colour, with start/full distances tuned to hide the far horizon.
   - **Key light** (`BATTLEFIELD_MOOD_Key`): directional light, colour `#6B6366`, yaw `-35°`, tilted downward. Drag its arrow in the view to turn it.
   - **Post-effect volume** (`BATTLEFIELD_MOOD_PostFX`): covers the room with subtle tint, brightness near `0.5`, and **Smart blur**.
   - **Character shadows**: ticked, **Light left in them** `0.45`, **Projector distance** `20 m`, **They land on floors within** `60 m`. This makes the shadow projector `BATTLEFIELD_MOOD_Shadow` and the script zone `BATTLEFIELD_MOOD_ShadowFollow` that keeps it beside the Prince toward the key light, so there is no script to write.
3. Click **Apply**. Jade Studio creates `BATTLEFIELD_MOOD_Ambient`, `BATTLEFIELD_MOOD_Fog`, `BATTLEFIELD_MOOD_Key`, `BATTLEFIELD_MOOD_PostFX` and the character shadows in one undo step. Opening Room mood later brings these values back.
4. Select `BATTLEFIELD_MOOD_Key` and tick **Inspector > Light > Lights normal-mapped materials (per-pixel bank)**.

### 3.3 Adding fire lights and live-only character lights
1. **Level kit fire props (visual flame + live light)**:
   - Open **Mod > Create new > Place from the Level kit...** → **Lighting** row and tick **Keep placing**: each click puts one down under its ghost.
   - Place **Standing braziers** (at the gate flanking the arena and on the hill tower) and **Fire bowls** (flanking the starting approach). Each brings a live light that illuminates the Prince and enemies.
2. **Pyre & siege glow omni lights**:
   - Open **Mod > Create new > Lights > Omni light**.
   - Place warm orange-amber omni lights (`BF_Glow_Pyre0` through `BF_Glow_Pyre9`, plus `BF_Glow_SiegeTower`, `BF_Glow_SiegeTowerFoot`, and `BF_Glow_Catapult`) `1.0–1.5 m` above each burning pyre/wreckage.
   - In **Inspector > Light**, set warm fire colour and a falloff range (drag the light's range spheres in the view while creating it) that illuminates the surrounding floor and ruins without washing out the whole map.
3. **Live-only character lights (Key & Fill)**:
   - Open **Create > Lights > Directional light** twice to create `BF_CharKey` (yaw `-35°`) and `BF_CharFill` (yaw `145°`, subtle fill colour `#333030`, **Lights normal-mapped materials (per-pixel bank)** ticked).
   - Tick **Inspector > Light > Lights characters only (left out of Light the room)** on both so the baker ignores them while the Prince and enemies stay clearly readable from every angle.
4. **Check them**: set the shading list to **Live lights** to see the room lit by its lights as they stand, before any bake. The projector made by Room mood's **Character shadows** can be tuned in **Inspector > Light** (**Casts character shadows (shadow projector)**, **Light left in the shadow**).

### 3.4 Baking static lighting, shadows, AO, and floor lightmaps
1. Open **Room > Light the room...** in the level view.
2. Tick:
   - **Match the room's other objects** (bakes all mod geometry and links runtime objects to the room's ambient/fog pair)
   - **Shadows (the room's collision blocks the lights)**
   - **Visible meshes cast shadows** (casts shadows from non-colliding meshes like tree crowns and banners)
   - **Darker corners (ambient occlusion)** (darkens crevices and ruin bases)
   - **Placed static prefabs too**
   - **Shadow light maps on floors** → set **m a texel** to `0.05` and **Only floors near** to `(1500, -1500)` radius `60 m`, as a ring dragged in the view (keeps texture memory focused on the playable arena)
   - **Character shadows land on it** → set **Only floors near** to `(1500, -1500)` radius `60 m` (every receiver redraws for the shadow map each frame, so limiting to 60 m saves substantial frame time)
3. Click **Light the room**. Re-run this step whenever you add/move major ruins or lights.

---

## 4. Particles, health fountains, props, and kill zone

### 4.1 Fire, sparks, smoke, embers, and dust particles
1. Open **Mod > Create new > Effects & sound > New particle effect**. With **Show it in the level view** ticked the effect runs at its point while you set it up; drag the point onto the pyre.
2. For each battlefield pyre (`Pyre0`–`Pyre15`), siege tower (`SiegeTower`, `SiegeTowerFoot`), and catapult (`Catapult`), place a stacked triplet:
   - **Fire** (`BF_Fire_*`): Fire look, placed `0.3 m` above the ground/wreckage.
   - **Sparks** (`BF_Sparks_*`): Sparks look, placed `0.2 m` above the fire.
   - **Smoke** (`BF_Smoke_*`): Smoke look, placed `1.5–4.5 m` above the fire.
3. Place two wide-area atmosphere emitters at the arena centre `(0, 0)` (tick **From the zone's origin**):
   - **`BF_Embers`** at `(0, 0, 1.0)`: drifting burning embers across the battlefield.
   - **`BF_Dust`** at `(0, 0, 0.3)`: low ground dust.
4. Double-click any particle generator in **Assets** (or via **Inspector > Particles**) to open the **Particle editor**:
   - Keep **Max particles** (e.g., `40–50`) and **Emission rate** (e.g., `20–30/s`) reasonable, using slightly larger sprite widths (`0.7–1.5 m`) so fires look full without hurting frame rate.
   - A saved generator shows at once where it is placed (**Show > Particles**), with its sprite.
   - Delete or lower distant sparks that are too small to see from the arena.

### 4.2 Health fountains, retail props, and kill zone
1. **Health fountains**: open **Prefabs > Level kit > Interactive**, pick **Health fountain**, and place two with the ghost on opposite flanks of the arena (e.g., local `(-40, -20, 0)` yaw `90°` and `(40, -2, 0)` yaw `-90°`). Adjust their exact height/rotation with the level view gizmo.
2. **Retail props**: open **Prefabs** (or **Copy into level**) to bring in breakable/decorative retail props (such as rubble from `035_Grotte` or crates from `070_MainRoom`): drag one from the panel into the view, **Keep placing** for several, and sink/align them with the gizmo. **Room > Dress the room...** scatters many by a rule; its region, line and the Prince's route are drawn in the view.
3. **Kill zone**: open **Mod > Create new > Zones & triggers > Kill zone**.
   - **Name**: `BF_KillFloor`
   - Tick **From the zone's origin**, point `(0, 0, -12)` (below the terrain floor), kind **Fall**; its box shows in the view.

---

## 5. Player start loadout and the Water Sword pickup

### 5.1 Configuring Player Start
1. Open **Mod > Level setup > Player start**.
2. Set the starting loadout for an endgame arena:
   - **Powers**: `9` (all Sand powers unlocked)
   - **Life upgrades**: `9` (full health bar)
   - **Primary sword**: `0` (Eagle/starting sword — or your preferred base sword, with **Tier** `3` and **Combo level** `4` so all combos are available)
   - **Fill sand & life**: enabled.
3. Click **Apply**. Jade Studio creates a player-start script zone that enforces this loadout on load without overriding a sword the player picks up later.

### 5.2 Placing the Water Sword pickup
1. Ensure you have a climbable structure (such as `BF_SWORDTOWER.glb`) with a flat top reachable by parkour.
2. Select the tower and run **Inspector > Traversal > Top and way up**, plus **Room > Traversal check**, to verify every jump, ledge grab, and wall-run up to the top is valid.
3. Open **Mod > Create new > Zones & triggers > Sword pickup**.
   - **Point**: click the floor at the top of the tower (e.g., world `(1580.05, -1409.85, 27.71)`).
   - **Sword**: `water_sword`
   - **Glow**: enabled (places `JS_SwordPickup_1_Glow`, a pale blue omni light)
   - **Reward screen**: enabled (shows the Water Sword reward screen and saves the checkpoint so retries keep the sword)
4. Click **Create and select**. Jade Studio automatically updates the Player Start script so respawning after pickup keeps the Water Sword equipped.

---

## 6. Background fighting army (Battle crowd)

1. Open **Mod > Create new > Battle crowd...**
2. Start from **Choose a size... > A battle** (24 groups round the fight), then set the ring around the outer perimeter of the playable arena. Drag the two rings in the view, or type:
   - **Name**: `Battle`
   - **Room**: `BATTLEFIELD`
   - **Shape**: **Ring**, tick **Relative to the zone's origin** (switching it converts the numbers), centre `(0, 0, 0)`
   - **Inner radius**: `22 m`, **Outer radius**: `46 m`
   - **Groups**: `28` (each group is a Soldier vs. Pirate pair; 24–30 gives a dense battle without excessive CPU cost)
   - **Kinds**: leave all 4 enabled (*Sword duel*, *Long duel*, *Short clash*, *Three exchanges*)
   - **Crowded at the inner edge**: `0.5`; under **Advanced**: **Spacing** `4.5 m`, **Max slope** `0.3`, **Seed** `1`
   - **Kept clear > Path**: **Draw in the view** the Prince's entry corridor from `(0, -36)` to `(0, 0)`, **Path width** `6 m`, so no crowd fighters block the intro walk-in.
   - **Their fight sounds** (under **Advanced**): **Heard** = `near`, **Level** = `0.6` (plays sparse distance-attenuated clashes and shouts, and automatically creates `Battle group clashes` emitters for silent duel loops).
3. With **As I change it** ticked the plan follows the values, and **Preview in the view** draws the ring, the clear path and each group's two fighters.
4. Click **Make**. (Wait a minute or two while the 28 pairs are placed; **Cancel** leaves the mod as it was.)

---

## 7. Endless waves (Continuous battle) and navigation

Always build or rebuild the wave arena **after** placing all terrain, ruins, and fight poles so the bounded navigation grid matches the final obstacles.

1. Open **Mod > Create new > Endless waves**.
2. Choose **Choose a kind of fight... > Big battle** first: it sets the continuous battle's numbers in one go (twelve at once, surges, tiers); the values below adjust it.
3. Configure the arena:
   - **Name**: `BF_Waves`
   - **Room**: `BATTLEFIELD`
   - **Centre**: tick **Relative to the zone's origin**, `(0, 0, 0)`
   - **Spawn ring radius**: `28 m` (drag the ring in the view), **Spawn points**: `12`; **Add a point** (or a click in the view) adds spawn points of their own at the field's edges
   - **Mode**: **Continuous battle**
   - **Start**: **When the level loads**, **Start delay**: `2.0 s` (waves automatically wait for the intro cutscene to finish)
4. Configure the **Waves** (in a continuous battle each count is a share):
   - Wave 1: `pirate: 4`
   - Wave 2: `disciple: 3`, `initiate: 2`
   - Wave 3: `pirate: 3`
   - Wave 4: `disciple: 2`, `initiate: 2`
   - Wave 5: `silhouette: 1`
5. Configure the **Continuous battle**:
   - **Alive at once**: `12` (leaves headroom under the engine's 15-fighter limit)
   - **Spawn interval**: `0.8 s`
   - **Surge every**: `15` kills, **Surge**: `2` more at once
   - **Not nearer than**: `20 m`
   - **Enemies run for the Prince**: ticked
   - **Appear near the Prince, out of view**: ticked — **Distance**: `14–24 m`, **Bosses**: `20–28 m`, **Off camera**: `65°`
6. Configure **Bosses, Squads, & Family caps** (squads and caps are under **Advanced**):
   - **Bosses now and then**: **Brute**, every `40` kills or every `3.0` minutes, **Counts as**: `0` (regular enemies keep coming)
   - **Squads**: add `thief-ground: 3`, `shadow-ground: 3`, `assassin-ground: 3`; **Between squads**: `60 s`
   - **Most alive per family**: `brute: 1`, `silhouette: 1`
7. Configure **Escalation, Self-heal, Chase & Cleanup** (under **Advanced**):
   - **Tier every**: `50` kills, **HP % a tier**: `25`, **Damage % a tier**: `15`, **Tiers at most**: `10`
   - **Self-heal**: ticked — **After**: `20 s`, **Far**: `40 m`, **No kill for**: `60 s` (leave **Call back after** off so armed enemies don't respawn without weapons)
   - **Chase beyond**: `10 m`
   - **Most weapons on the ground**: `5` (prevents dropped swords from piling up and hurting performance)
8. The plan follows the values (**As I change it**) and **Preview in the view** draws the centre, the spawn points and the box; click **Make**. Turn on **Show > Enemies at spawners, the Prince at checkpoints** to see each family standing where it appears.
   - Jade Studio generates the bounded navigation grid, adds every enemy family's world + `Prince_ActKitBrute` to the level's world list, places the spawners, and writes the `BF_Waves_Director` script zone.
   - If you ever edit the arena later, select `BF_Waves` at the top of the Endless waves window, click **Edit**, adjust values, and click **Make** again.

---

## 8. Audio: music playlist, battle ambience, fires, voices, and custom sound bank

With `BATTLEFIELD` open, open **Mod > Create new > Level music and ambience**: it stays beside the view and holds every section of steps 1 to 5 (**View > Sounds panel > Music and ambience** has the same ones). Step 6 is in the Sounds panel. **Show > Sound ranges** draws how far each emitter is heard and **Show > Listen** plays them from the view's camera, so you can fly through the battle and hear it before Play.

1. **Whole level music (Fight playlist)**:
   - Under **Whole level music**, tick **A playlist of themes**, click **The fight themes** (selects Warrior Within's 7 distinct fight themes, ~14 minutes per cycle), set **Order** to **Shuffle**, and set **Volume** to `0.5` (-6 dB so sword clashes and voices cut through).
   - Click **Set the level music**. This creates `BATTLEFIELD_SND_LevelMusic` and wires the checkpoints.
2. **Battle ambience (distant war soundscape)**:
   - Under **Battle ambience**: **Sounds** = `deck-battle`, **At crowd** = `Battle` (without a crowd, drag the ring in the view), and under **Advanced** the **Name** `Battle soundscape`.
   - Click **Preview** to audition, then **Make the battle ambience**.
3. **Fire sounds**:
   - Under **Fires heard**, choose **At objects whose name holds** and create four sets with **Add the fires' sounds**; the **Within** and **Beyond** distances show as rings round the **Of** point and are dragged:
     - `Pyre crackle` — **Name holds**: `BF_Fire_Pyre`, **Of** `(0, 0, 0)` with **From the zone's origin** ticked, **Within**: `50 m`, **Kind**: `crackle`
     - `Far pyre roar` — **Name holds**: `BF_Fire_Pyre`, **Beyond**: `50 m`, **Kind**: `bonfire`
     - `Siege tower fire` — **Name holds**: `BF_Fire_SiegeTower`, **Kind**: `bonfire`
     - `Catapult fire` — **Name holds**: `BF_Fire_Catapult`, **Kind**: `bonfire`
4. **Fight one-liners (Prince & enemy taunts)**:
   - Under **Fight one-liners**:
   - **From**: `045` (includes Prince, pirates, disciples, initiates, silhouettes, brutes, and thieves).
   - Click **Add the fight one-liners** (places `045_Master_SND_Dial002` and adds `LOCSTRM` to the bank set).
5. **Enemy sound banks**:
   - Under **Enemy sounds**, click **Check the enemies' sound banks**, then **Add them to the level's set** so every enemy family has footsteps, swings, and voices.
6. **Custom sound bank for the Dahaka easter egg**:
   - In the **Sounds panel**, browse `sound/english/locstrm.sb0`, find event `0x00360003` (the Prince's panic line), and click **Export** to WAV. Similarly export `0x001F000C` from `musamb.sb0` (the Dahaka roar/sting).
   - Go to **This mod's new banks** → **New bank**: name `bfegg`, sound settings from `dahsfx16.sb0`.
   - Click **Add sound** on `bfegg.sb0`: select the exported Prince line WAV, tick **Part** to trim just `"No! No, no, no!"` (e.g., `26.3 s` to `28.6 s`), and add it (note its new event ID, e.g., `0x0041E121`).
   - Repeat **Add sound** for the Dahaka sting WAV (e.g., `0x0041E122`).

---

## 9. Cutscenes and the Results screen

### 9.1 Intro cutscene (`BF_Intro`)
1. Open **Mod > Create new > Cutscene...**
2. Configure:
   - **Name**: `BF_Intro`, **Room**: `BATTLEFIELD`
   - **Start**: **When the level starts**; under **Options**: **Jump fast-forwards it** = once seen, **The Prince stands still during it** ticked
   - **Camera**: **Add a path** (fly the view to each shot and use **Add key from the view camera** or a key's **From view**; 1 path, ease `inout`, 4 keys sweeping from a high battlefield overview down through the fighting crowd to the Prince):
     - Key 1: pos `(1440, -1570, 34)`, lookAt `(1500, -1490, 0)`, `2.0 s`
     - Key 2: pos `(1470, -1514, 3.2)`, lookAt `(1478.4, -1492, 1.2)`, `2.0 s`
     - Key 3: pos `(1494, -1485, 3.0)`, lookAt `(1502, -1477.6, 1.2)`, `2.0 s`
     - Key 4: pos `(1502.2, -1493.3, 1.8)`, tick **Look at the Prince** (offset `0, 0, 1.55`), `1.0 s`
   - **Line**: pick a retail Prince intro line (e.g., event `0x0022005F` / sample `0x00220095`, starting at `1.4 s`).
3. Play the **Preview** to verify the camera sweep (tick **Show > Characters stand** to see the crowd fight in it), then click **Create**.

### 9.2 Hidden Dahaka easter-egg cutscene (`BF_Dahaka`)
1. Open **Mod > Create new > Cutscene...**
2. Configure:
   - **Name**: `BF_Dahaka`, **Room**: `BATTLEFIELD`
   - **Start**: **When the Prince walks into a box** → select your climbable arch in the view and click **The selected object** next to **On top of** (e.g., `BF_ARCHCLIMB` arch; Jade Studio places the trigger box on its highest walkable top and checks climbability). Tick **Only once he stands in it**.
   - **Actors**: click **Add actor** → clip `120_Main:3100D816` (the Dahaka leaping 27 m across and 21 m up), placed below the arch at `(1535.11, -1433.74, -20.74)`, yaw `-53.1°` (it and its end marker show in the view and are dragged there), **The cut waits for** `6.0 s`.
   - **Camera segments** (3 cuts, ease `inout`):
     - Part 1: 2 keys looking at the Prince (`3.0 s` slow pull back on top of the arch)
     - Part 2: 3 keys looking out at the Dahaka's leap path (`1.2 s`, `1.0 s`, `1.2 s`)
     - Part 3: 2 keys back on the Prince (`3.6 s`)
   - **Lines**:
     - First line: your custom `bfegg` event `0x0041E121`, **Starts at** `6.6 s`, **Speaker**: `Prince`, **Subtitle**: `No! No, no, no!` (automatically written into `text/English/Subtitles.json`)
     - **More lines**: add `0x0041E122` at `3.0 s` (the Dahaka sting)
   - **Music from its start**: **Dahaka chase** (`0x00140166`)
   - **Afterwards the level ends: back to the main menu**: ticked, **fade**: `1.0 s` (creates `BF_Dahaka_Cutscene_MenuReturn`, which fades to black and hands off to the Results screen or Main Menu).
3. Click **Create**.

### 9.3 Results screen
1. Open **Mod > Create new > Endless waves**.
2. Next to `BF_Waves` in **This mod's arenas**, click **Results screen**.
3. Configure:
   - **Numbers shown**: tick all five — **Enemies killed**, **Bosses killed**, **Highest tier**, **Time survived**, **Longest streak**
   - **The run ends**: tick **When the Prince dies (instead of the Game Over page)** AND set **After the cutscene** to `BF_Dahaka`
   - **Title after a death**: `You have fallen`
   - **Title after the cutscene**: `The battle is over`
   - **Retry button**: `Retry`
   - **Main menu button**: `Main menu`
   - **Hint line**: `Up or down to choose, jump to confirm`
4. Click **Make**. *(If you ever edit `BF_Waves` or `BF_Dahaka` later, click **Make it again** here so the results screen stays linked to the new director keys.)*

---

## 10. Performance pass, level checks, compacting, and building

1. **Performance audit**: open **Mod > Level setup > Performance** for `BATTLEFIELD`.
   - **Unused enemy worlds**: click **Fix** to remove any enemy worlds no longer used by your wave arena (such as `ACT_Enemy_Horde_Normal` or `ACT_Enemy_Thrall`).
   - **Spread-out collision**: click **Fix** (or select scattered rock/ruin meshes and run **Collision tools > Simplify this collision mesh**) to turn scattered islands into clean 32-point convex hulls.
   - **Particles**: review the particle ceiling list and trim any high-cost faraway emitters.
2. **Level & mod checks**:
   - Open **Mod > Level setup > Check level** and run **Check**. **Show** on a row selects and frames its objects in the view. Fix any reported warnings (missing bank set entries, room load order, grid out of date, fight poles).
   - If Check level notes **"room carries unread blocks"** (common after iterating on waves, crowds, and cutscenes), click its **Fix** (**Compact the room**) to strip unused blocks and keep the `.jtmod` small.
3. **Play-test**: click **Play** on the toolbar with `BATTLEFIELD` selected. Verify the intro sweep, crowd fights, continuous waves, Brute spawn, Water Sword climb, Dahaka easter egg, and Results screen.
4. **Share**: open **Mod > Build .jtmod...** to package your finished mod.
