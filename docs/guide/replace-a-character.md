# Replace a character with your own model

From a finished model with no bones (a sculpt, a scan, a generated model) to a character in the game: you save the
game's character as one file, fit its skeleton to your model in Blender, take the game's bone weights, cut the model
into the game's parts, and bring the file back in one step. Nothing here needs the command line.

It works the same way in The Sands of Time, Warrior Within and The Two Thrones; only the parts differ (section 1). The
example is the Prince's dressed look in The Two Thrones (**PrinceLoading_Shape**) and a model of 2.3 million triangles
used as it is. For a prop, a weapon or a machine see [An object without bones](#an-object-without-bones).

Most of the work is fitting and weight painting in Blender; the Studio's part is short.

## Before you start

- The game unpacked and a mod, see [Getting started](getting-started.md). Play > Set openjade.exe... names an openjade
  that draws large models.
- Blender 4.2 or later. The menu names below are Blender 5.0's.
- Your model with a texture atlas (one texture for everything is easiest), standing in a T-pose or an A-pose, about
  1.9 m tall, feet on the ground.
- **A model over 65,535 vertices:** Mod > Mod properties... > tick **Allow models over 65k (openjade only)**. Do this
  first: without it the Studio refuses the model. The original game cannot draw such a mod.

## 1. Look at the parts

Task **Replace a whole character or object** (Ctrl+T, type its name) > **Characters**, search, select one, **Next**.
Entries marked *look* are outfits a character wears. The **Parts** step lists everything the character shows:

- its models, each with how it moves: with bones, or rigidly on one bone;
- what it wears: a face or hair that is a character of its own, or a cloth that hangs from a bone (the Dark Prince's
  rags), found by itself and placed where the game pins it.
  Untick it to leave it out; **Wear another...** adds one that was not found;
- models *farther away*: the simpler ones the game switches to at a distance;
- **Models of:** the room whose models are listed, when several rooms hold the character.

On the right the character moves with any clip: pick whose animations, then a clip. Bones are matched by name, so an
outfit without animations of its own moves with those of the character that wears it.

| Game, character | Parts |
|---|---|
| The Two Thrones, PrinceLoading_Shape | M_Prince_Body (body, right arm, hair, cloth), M_Prince_LArm, M_Prince_LArm_Corrupted (the arm after the infection); worn: PrinceDressed_Face with M_Prince_Face_Highres and two eyeballs |
| Warrior Within, Prince | M_Prince_Body, M_Prince_Medaillon; worn: Prince_Head_LowRes (M_Prince_Face), Pr_Hair_Way (M_Prince_Hair) |
| Warrior Within, Mahasti | M_Body; worn: ACT_Enemies_Mahasti_Head |
| The Sands of Time, Prince | **Models of** picks the costume (PrinceCostume01 to 05). The first: M_Prince_Plate_Body, two sleeves, M_Prince_Legs, M_Prince_Veil, two rigid shoulder plates; worn: M_Pr_Face and M_Prince_Hair, the same for every costume |
| An enemy | Usually one body, sometimes a weapon on a hand bone and a body *farther away* |

Bones that move by themselves are the cloth and hair bones. Search `skirt`, `Mod` or `hair` in the Assets panel and look
at **Controllers** in the Inspector. For the example:

| Bone | Hangs from | What it does |
|---|---|---|
| B_MOD_skirtUP_ROOT | the spine, 17 cm above the hips, 20 cm behind them | Where the back cloth hangs. Does not swing |
| B_MOD_skirtUP | B_MOD_skirtUP_ROOT, 38 cm lower | A pendulum: swings back freely, 30 degrees forward and sideways |
| B_MOD_skirtL, B_MOD_skirtR | the thighs | Small springs that push cloth away from the legs |
| B_Pr_Hair_..._01 and so on | their `_Root` bones on the head | Strand pendulums. The `_Root` bones carry no weight |

## 2. Save it as one file

**Save as one .glb...** on the Parts step, **with textures in the .glb** ticked. One object per part, named after the
game's object, and one skeleton in one pose, the face on its place on the head.

**Export its textures...** saves the textures of all the parts, if you want to paint over the game's instead.

## 3. Set up the Blender scene

1. File > New > General, delete everything. File > Import > glTF 2.0, your file. Keep the import setting **Bone Dir** on
   **Blender (best for import/export round trip)**. Hide the extra *Icosphere* collection.
2. File > Append (or Import) your model. The game's character faces **+Y** in Blender, and most models face -Y: rotate
   yours 180 degrees about Z. Scale it so its height matches, move it so the soles and the **eyes and mouth** line up.
   Ctrl+A > All Transforms.

## 4. Pose the game's character onto your model

You do not bend your model. You pose the game's skeleton until the game's character lies inside it, and that pose
becomes the rest pose of your model. The game then maps it back by itself.

Select `Armature`, Pose Mode. Work from the hips outward, with X-ray on (Alt+Z):

- **Move and rotate bones only. Never scale them.**
- Move B_Pr_Bip Pelvis so the hips match, then the spine, the clavicles (shoulder height), upper arm, forearm, hand,
  and the legs the same way. The face follows the head.
- Put each joint where your model bends: elbow in elbow, knee in knee, wrist in wrist. This matters more than the
  surfaces matching.
- Rotate the finger bones until the game's fingers lie along yours. The game's hand has a thumb, an index finger and
  one block for the other three.
- The bones look like sticks pointing sideways. Ignore them and watch the game's mesh.
- If your model's arm is several centimetres too short or too long for the game's, stretch your mesh first (Edit Mode,
  proportional editing).

## 5. Take the game's weights

1. Duplicate the game's parts that move with bones (Shift+D): body, left arm, and the face if yours should talk. On each
   copy, apply the Armature modifier. Select the copies, Ctrl+J. Name the result `Guide`.
2. Select your model, add a **Data Transfer** modifier: source `Guide`; tick **Vertex Data** and **Vertex Groups**;
   mapping **Nearest Face Interpolated**; press **Generate Data Layers**; apply the modifier.
3. Your model now has all the vertex groups. To start over: Object Data Properties > Vertex Groups > the arrow menu >
   **Delete All Groups**. You can hide the game's own meshes from here on.

**A heavy model:** make a copy, give it a Decimate modifier (ratio 0.05) and apply it. Do sections 6 and 7 on the
copy, where weight painting is fast. When it is right, Data Transfer its vertex groups to the full model the same way.
The full model keeps every triangle.

## 6. Make the pose the rest pose

Select `Armature`, Pose Mode, select all bones (A), Pose > Apply > **Apply Pose as Rest Pose**. The game's own meshes
jump; that does not matter any more.

Select your model, then `Armature`, Ctrl+P > **Armature Deform** (the plain one). Rotate a few bones in Pose Mode to
see how it moves, Alt+R to put them back.

## 7. Correct the weights

Use Weight Paint mode with **Auto Normalize** on, and Edit Mode > Vertex Groups > Assign for whole areas.

**Head.** Select the whole head with its hair down to the collar, remove it from all groups, assign it to
**B_Pr_Bip Head.gao** with weight 1. The border of the face cut must be pure Head. For a face that talks, keep the
face bones' weights inside that border.

**Scarf, collar, straps.** They follow the chest, not the arms or the head: B_Pr_Bip Spine2.gao.

**Elbows, wrists, fingers.** A short blend at each joint. Between fingers the transfer often bleeds: in Edit Mode
select one finger at a time and assign it to its own bones (Finger1 and Finger11: index; Finger2 and Finger21: the
other three; Finger0 and Finger01: thumb).

**Boots.** Everything below the ankle to the Foot bone, the toe cap to Toe0.

**Back cloth.** Do this last:

1. Edit Mode, box-select everything above the belt and hide it (H). Put the mouse over the cloth, press **L**: it
   selects the cloth alone as soon as it hangs free. Alt+H shows the rest again.
2. Remove the selection from all groups and assign it to **B_MOD_skirtUP_ROOT.gao** with weight 1.
3. Weight Paint mode, vertex selection on (2), group **B_MOD_skirtUP.gao**, the **Gradient** tool: weight 1, drag from
   the hem up to where the cloth leaves the belt. The hem now swings fully, the top not at all. The game's own cloth
   runs from 3 % at the top through 50 % halfway to 100 % at the hem.
4. Group **B_Pr_Bip Pelvis.gao**, same tool: weight 1, drag from the belt down about 10 cm. The cloth then stays on the
   belt when he bends.
5. Optional, against legs poking through: 10 to 15 % of **B_MOD_skirtL.gao** on the left half and
   **B_MOD_skirtR.gao** on the right half of the middle of the cloth. More than 20 % makes a kink when a knee comes up.
6. Two layers of cloth (a panel over a coat tail) need the same weights at the same height, or they cut through each
   other.

**Hair.** Optional: up to 25 % of the nearest B_Pr_Hair bone (never a `_Root`) on the lower third, 50 % on free
strands, fading to pure Head at the collar and at the face.

**Finish.** Object Mode, Vertex Groups arrow menu: **Limit Total** with limit 3, then **Normalize All** (untick Lock
Active). The game draws three bones per vertex.

**Try it.** Pose Mode: lift an arm, close a hand, bend a knee to 90 degrees, turn the head. For the cloth, put the 3D
cursor on the head of B_MOD_skirtUP_ROOT (Shift+S > Cursor to Selected), pivot on 3D Cursor, and rotate
B_MOD_skirtUP. Undo it all afterwards. The game's own clips come in section 10.

## 8. Cut the model

1. Duplicate your weighted model and hide the copy: you need it uncut for the normals. Name it `Uncut`.
2. **Material:** name it `new_` and a word of your own (`new_wanderer`), your texture on its Base Color. The Studio makes
   one new game material and texture from it and uses it in every part. To use a slot the game already has (its textures
   and shine), name the material `slot_0` (the numbers are on the Parts step) instead.
3. Delete the game's own parts, so their names are free.
4. Edit Mode, face select. Select the **left arm** from the middle of the sleeve outward, P > **Selection**. Name the
   object as the game's part: `M_Prince_LArm`.
5. Select the **face**: the skin from forehead to under the chin, as far back as you like as long as the border is pure
   Head. P > Selection, name it `M_Prince_Face_Highres`. What is left is `M_Prince_Body`.
6. On each of the three, add a **Data Transfer** modifier: source `Uncut`; tick **Face Corner Data** and **Custom
   Normals**; mapping **Nearest Corner and Best Matching Face Normal**; apply it. Without this the cut shows as a line.

The face needs no other weights: the Studio moves weights on the head to the face's own bone, which the game pins to
the head. A part may be several objects (`M_Prince_Body`, `M_Prince_Body.001`, `M_Prince_Body cloth`). A rigid object
without weights, parented to a bone (Ctrl+P > Bone), moves with that bone.

## 9. Export from Blender

Select **your parts and the armature**, File > Export > glTF 2.0:

| Setting | Value |
|---|---|
| Format | glTF Binary (.glb) |
| Include | Limit to Selected Objects |
| Transform | +Y Up |
| Data > Mesh | UVs and Normals on, Tangents off |
| Data > Material | Materials: Export, Images: Automatic |
| Data > Armature | Use Rest Position Armature on |
| Data > Skinning | on, Bone Influences 4 |
| Animation | off |

## 10. Bring it back

Back in the task, **Next** to the **File** step, **Pick a .glb or .gltf...** (or drop the file on the window), **Next**.

**Match** lists the game's parts and which objects of your file each one takes. Objects go to parts by name. Here:

| Part | What to do | Objects of the file |
|---|---|---|
| M_Prince_Body | Replace | M_Prince_Body |
| M_Prince_LArm | Replace | M_Prince_LArm |
| M_Prince_LArm_Corrupted | Replace | M_Prince_LArm (the same object for both arms) |
| M_Prince_Face_Highres | Replace | M_Prince_Face_Highres |
| B_Pr_Face Eye L, Eye R | **Hide**: your face has its own eyes | |

- **Hide** keeps the object, its bones and behaviour, and draws nothing. Use it for every part your model has no use for.
- **Keep** leaves the game's part. A part your file did not change is kept by itself.
- **Hide the small shapes ... bones show inside the body:** many characters draw little boxes inside themselves. Tick it
  when your model is much slimmer than the game's.

Try your model with the game's clips on the right: run, jump, climb, fight. A shoulder that collapses or a cloth that
cuts shows here; fix it in Blender, export again, pick the file again.

**Check** runs every part through the game's converter. What it should say:

- *Every joint with weight is a bone of the skeleton.* An error naming joints means a misspelt vertex group.
- *N vertices weighted to B_Pr_Bip Head move with B_Pr_Face Skull*, for the face.
- *N vertices weighted to ... move with ...: ... does not move with that bone in the game.* In The Sands of Time each
  costume part moves only with its own bones; put those faces in the part that moves with them (a forearm in the
  sleeve). With a few vertices at a cut it does not matter.
- For a large model: a warning that only openjade draws it, and a note that the engine's raw copy is simplified. Both
  are expected. The model is drawn whole.
- A size warning on one part means it was exported with the wrong scale.

**Where: Everywhere**, then **Replace it**. All parts, the new material and what is hidden are one undo step. Copies of
the model that cutscene rooms hold are written too (Warrior Within). A model of a million vertices takes a few seconds
at each step.

## 11. Check, play, share

- Play > **Check the mod now**.
- **F5** at any level where the character appears. The example: any level of the first chapters (`110_Ruelle01` puts you
  straight into a street); the dressed look is worn from the start of the game.
- Try: running and stopping (cloth), crouching and rolling (knees), hanging from a ledge (shoulders), a fight (hands on
  the sword), a cutscene (face against hair).
- Build > **Build and share...** makes the `.jtmod`. A model of this size gives a file of about 70 MB.

To correct something: fix it in Blender, export, run the task on the file again. To change one part only, export that
part alone with the armature: the others are kept. **Replace a texture** changes the texture later (leave **Make full
mipmaps** ticked: a large texture shimmers without them).

## What differs per game

- **The Two Thrones:** the corrupted left arm and the face are parts of their own; the live Prince's other outfits
  (PrinceFinal_Shape and so on) are separate looks. A model over 65,535 vertices works for every part.
- **Warrior Within:** the hair has no edge that meets the body; the task puts it on the head bone, as the game does.
  Cutscene rooms hold copies of the Prince and of Mahasti; **Everywhere** writes them. Some cutscenes show a head
  under another name (Mahasti's, in the throne room): pick that room in **Models of** and run the same
  file there.
- **The Sands of Time:** each costume is a look of its own (**Models of**). A part several costumes share (the legs, the
  plate) changes in all of them. Parts a costume has and your model does not: Hide. The rigid shoulder plates ride the
  clavicles: an object without weights is right for them. The face and the hair are in the Prince's own room and serve
  every costume.
- **Enemies:** a body *farther away* takes your model too (Match: the same object for both), or a decimated copy named
  as that part. Every level that holds the enemy is written.

## An object without bones

A prop, a weapon, a door, a machine: the same task, **Search objects and models**. An object comes with everything
attached to it (a machine with its wheels, a gate with its tiles), each a part where it stands.

1. **Save as one .glb...**, open it in Blender. The objects stand as in the game. A weapon a character carries is a part
   of that character (it rides a hand bone).
2. Reshape or replace them, keeping the object names. A part the game turns or slides moves about its own origin, so
   keep it where it stands.
3. Materials: `slot_<n>` keeps the game's slot, `new_...` makes a new material from yours. An object drawn with a single
   material gets a list of its own for that; other objects with the same material keep it.
4. Export (no armature needed), pick the file on the **File** step, **Match**, **Check**, **Replace it**.

- Objects that show one model (four equal tiles) change together: change one, keep the others.
- A file with one object goes to a one-part object whatever its name.
- Vertex colours in your file become the object's baked light. A file without them makes it fully bright: light the room
  again (the level view's Room menu > Light the room).
- Collision does not change with the model: see the Inspector's **Collision**.

## When something looks wrong

| What you see | Cause | Do this |
|---|---|---|
| A part stands away from the body, or turned | Its armature was moved or rotated in Object Mode, or exported without it | Alt+G, Alt+R on the armature; export the parts and the armature together |
| A line at the sleeve or around the face | Normals changed by the cut | Section 8, step 6 |
| A gap at the sleeve that opens when he moves | Weights differ on the two sides | Weight first, then cut (sections 5 to 8) |
| A gap around the face | The border is not pure Head | Section 7, Head |
| Fingers open or curled too far | Finger bones not rotated onto your fingers | Section 4, then again from section 5 |
| Feet through the floor or floating | Soles not aligned | Section 3, step 2 |
| Spikes to the middle of the model | Vertices with no weight | Select > All by Trait > Ungrouped Vertices, assign them |
| The belt area moves with a leg | Thigh weights in the belt | Paint Pelvis there |
| Cloth swings with the spine, not by itself | Weight on B_MOD_skirtUP_ROOT only | Section 7, Back cloth, step 3 |
| Cloth cuts through the legs | Weight starts too high, or no side bones | Section 7, Back cloth, steps 3 and 5 |
| *Not used: ...* on the Match step | An object of your file has no part's name | Rename it, or pick it for a part there |
| The old low-detail shape shows | openjade without large models, or the mod option off | Before you start |
| Bright stray eyeballs, or boxes inside the model | The game's eyes or the bones' own shapes are still drawn | Section 10: Hide |
| Blender's panel says a big model is checked on request | Edit in Blender does not count a million vertices on every edit | **Check now**, or send: the send checks everything |

## See also

- [Textures, models and characters](textures-models-characters.md)
- [Swaps: the quick tasks](swaps.md)
- [Mod lifecycle and sharing](mod-lifecycle.md)
