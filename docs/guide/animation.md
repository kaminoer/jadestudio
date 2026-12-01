# Animation

## The animation editor

Open any animation in the Assets panel. Tabs:

- **Skeleton:** the character's bones (and, with Mesh, its skinned meshes) posed by the clip; play, pause, step,
  speed, loop, root motion on or off, a timeline with the event keys. The bones are listed in their tree with their
  names and how many vertices each moves; the view shows the clip's pose, the **bind pose** (the meshes as stored,
  the bones where the skin holds them) or the **rest pose**. Pick a bone to see its weights painted on the mesh
  (blue: not moved by it, through green and yellow to red: moved by it alone).
- **Channels:** the clip's channels. **Matrix keys** can be set here (no retail clip of the three games has any).
  **Object-driving keys:** a channel with an object key in its header turns or moves that object (key 0: the object
  playing the clip) instead of a bone. Pick a key: **Set this key** (a rotation as a quaternion x, y, z, w, or a
  position), **Move to the playhead**, **Remove**, or **New key at the playhead** with the value shown. One undo step
  each; an edited channel is written again with plain keys, each key keeping its flags. In the games only The Two
  Thrones has such a clip (740_Well_TopWell, clip 5C00564A: a rotation and a position channel).

  ```cli
  animation <project> driving ROOM CLIP [--channel N]   # lists them
  animation ... --channel N --key T --set "x y z w"   # no key at tick T: a new one
  animation ... --move T2
  animation ... --remove   # changes one
  ```

- **Events:** the event keys (footsteps, sounds, events) as markers and a table. Move a key, copy it to the
  playhead, remove it, point it at another sound event, or **New key at the playhead** from the room's program list.
  A clip without an event channel gets one with its first new key (see Limits).
- **Root motion:** the character's own channel (where the clip moves and turns it) every few ticks: position, change
  from the start, yaw; **Export...** writes it as JSON or CSV (see Records under Banks).
- **What a key is given:** pick an event key and the values its script hands the game are listed under
  **What ... is given**, one field each, named where the game's function names them: a whole number (a sound route,
  an event code, a camera slot), a number (a field of view, a fade time, a time scale), a tick box (on/off), or a
  key in hex (a sound event, an object). Change a field and press Enter: the key is checked and written, one undo
  step. A value has room for 32 bits of its own kind: a fraction for a whole number, a number too large, or a word for
  a key is not taken, and a value's kind cannot be changed (that would be another script). Values worked
  out by another call of the script (the vector `MakeVec3` builds for a push or a move) are shown, not edited:
  change that call's numbers.

  What retail event keys call, on all three games: sounds (`PlayObjectSoundEvent`, `SubmitSoundEvent`,
  `SendEventAndPlaySound`), camera field of view (`SetWorldViewFov`, `SetInterpolatedWorldViewFov`), events sent to
  the character (`SendEvent3`, `SendWakeEventWithState`, `SendFullEventRecord`), fades and post effects
  (`CreateFullscreenFade`, `PostEffect`), effect sets and dissolves (Warrior Within and The Two Thrones), moves
  (`TranslateLocal`, `TranslateByWorldOffset`) and the time scale (`SetWorldTimeScale`).

**CLI:**

```cli
jadestudio-cli animation --help
animation <project> show | pose | rig | events | event | event-add | programs | matrices
    | matrix | driving
animation <project> events ROOM CLIP   # lists each key's values numbered
# sets value I (--arg 1=1.45, --arg 1=0x2F0012A4)
animation <project> event ROOM CLIP CHANNEL KEY --arg I=VALUE
```

The clip's events view (`animevents-json`, `view --set` on it) has them as `arguments` (`value` is the field).
`animation <project> rig ROOM CHARACTER [--bone B]` prints the rig: the bone tree, or one bone's parent, children,
weights and where it sits at rest and at bind.

**Mod > Change the game > Animation bank...** also has **Rig...**: the same rig view for the chosen character, without a clip.

## Banks: which clips a character plays

**Mod > Change the game > Animation bank...** lists a character's bank. Replace an entry with another clip of the same skeleton, or
add one (**Write it**, one undo step; CLI `animation <project> bank ROOM CHARACTER --set INDEX=ANIM`). **New clip...**
makes a new clip:

- from a glTF animation (Blender's animation export), or
- from another character's clip, of this game or another: choose the game, the character and the clip in the list, each
  clip playing as it is chosen (**By room and key** takes a clip no bank lists). It is retargeted by bone name (exact,
  else the 3ds Max Biped
  part after the rig's prefix, else the name after the rig's prefix, so `B_Pr_Sword_R` takes `B_SP_Sword_R`; rest
  pose corrected; the source's root motion always kept, scaled by hip height). At least half the bones must match.

**Another bank beside** shows a second character's bank next to this one. A chosen entry of either plays; drag entries
(Ctrl and Shift choose several) onto an entry on the left and its review opens under Copy entries (clips of another
skeleton are retargeted by bone name). Dragging one of the bank's own entries onto another points that one at its animation.

**Rig...** shows the skeleton: click a bone in the view or the list, drag its arrows to move it under its parent
(Apply writes it), or hang it under another. **Swing** runs the bones that hang as pendulums (capes, belts, hair) while
the character stands, sways or walks round; the picked bone's pull, feel of its parent's motion, speed and wind are
edited there, a bone can be made to swing or stop (`animation <project> rig ROOM CHARACTER --bone B --swing
AX,AY,AZ[:GAIN[:SPEED[:WIND]]]`,
`--no-swing`). Sounds of event keys are chosen by name.

The new clip keeps the replaced clip's event keys, retimed.

```cli
animation <project> new-clip [--from ROOM:KEY [--from-game sot|ww|t2t]]
    [--glb FILE [--fps F]] [--entry N] [--record-from ENTRY[:RECORD]] [--play-once | --loop]
    [--room-only] [--dry-run]
```

Create > Animation > Animation clip does the same from the Create page.

- **Frames per second**: a glTF file holds its animation's times in seconds. A file the Studio wrote (an animation view
  export) says its own rate; a Blender file says it when the scene's frame rate is exported as a custom property named
  `fps` (Scene properties > Custom Properties, then Include > Custom Properties when exporting). A file that says
  nothing is refused until you give the frame rate it was made at (the **frames per second** field, `--fps`; Blender:
  Output Properties > Frame Rate).
- **Record from entry**: the new entry's record (rate, transitions, motion control, AI flags, repetitions) is copied
  from the entry it replaces, else the bank's first animation. Tick it and give an entry (and its record, default 0) to
  copy another one, such as an attack's for a one-shot move; that entry's clip also gives the event keys kept.
- **When the clip ends**: **play once** ends the animation after the clip (a script waiting for its end goes on);
  **loop** plays it again from its start until another animation plays; **as the record copied** keeps what that
  record did.
- **In every room holding the bank** (on by default): the entry goes into every room's copy of the bank at the same
  number, each copy with its own animation and clip keys, because the game plays the copy of the room it loads first
  (see below). Untick it (`--room-only`) to write this room's copy alone. The level check warns ("bank copies differ")
  when the copy of the room a level loads first lacks entries
  the mod wrote into another room's copy.

**Copy entries from another bank...** (same window) copies whole entries of another bank into this character's bank:
every record of each entry (its clips and blends, rate, flags), its transitions and the event keys of its clips (hit
windows, sounds), copied as they are under new keys. The bank can be one no character of its room plays, such as a
player form's moves in a dynamic-action room (The Two Thrones' Dark Prince's moves, in
Dynamic_Actions_FFF_SandPrince). **Choose...** lists the characters by name
and opens the chosen one's bank beside this one, where each entry plays; **Take the chosen beside** fills in the entries.
Or name the room, the bank (or a character whose bank it is) and the entries (`745-771,773`,
in any order; empty ones are passed over). They keep their numbers, or the lowest goes to **first number** and the
others keep their spacing from it (`745-750,709-714` from 20: 709-714 become 20-25 and 745-750 become 56-61);
transitions between copied entries follow them, the others play this bank's entries of the same numbers (the review
lists them). An entry here that is not empty stops the copy unless **replace entries in the way** is on. The clips must
be made for this skeleton: they are checked bone by bone against the character that plays them in their room, the
**rig donor** you name, or a player form look with this skeleton (else every bone they drive must be one of this
character's).

Clips made for another skeleton (the Prince's combo moves onto the Throne Room's Sand Prince) are copied with
**Retarget by bone name**: each clip of every record (the clip an entry plays and its blends) is retargeted as **New
clip...** does (bones matched by name, rest pose corrected, the root motion kept and scaled by hip height, or by the
**scale** you give), and its event channels (hit windows such as `SendWakeEventWithState(2, 213)` / `(2, 214)`, sounds)
are kept key for key on the bone of the same name. The clip an entry plays also holds the bones this character's own
clips drive that the source leaves alone, at rest; selector map entries follow their bone by name. The review says how
many bones mapped, which were held at rest or left out, and in how many clips the root motion was kept. Retargeting
needs the skeleton the clips are made for: the character that plays them, or the rig donor.

Resources the event keys name that the room lacks come along. **Suppress root motion** gives every copied record
motion control 6 (the clips play in place, see Records below). One undo step.

```cli
animation <project> bank ROOM CHARACTER --copy-from SRCROOM:BANK --entries LIST [--at N]
    [--overwrite] [--rig RIGROOM:RIGCHARACTER] [--retarget [--scale S]]
    [--root-motion keep|suppress] [--dry-run]
```

### Records: motion control, rate, repetitions, AI flags

An entry plays one or more **records**. Each record names its clip (and up to seven blends), its **rate** (ticks per
second, 60 = 1x), how often it **repeats**, its **motion control** (what the clip's root motion does to the
character), the **AI flags** and **AI parameters** the character's script reads, and its **transitions** (a request
code and the entry it plays, with flags and blend frames).

**Records...** (same window) lists the records of the entries you name (`56` or a range `20-126,130`) and changes them:
tick the fields to set (motion control, rate, repetitions, AI flags, AI parameters), **Check the change**, then **Change
the records** (one undo step). **record** limits it to one record number of each entry (-1: every record). Transitions
are shown, not edited.

A bank is often in several rooms (The Two Thrones' Throne Room Sand Prince bank 0700D5EA is in all twelve 900 rooms),
each room with its own copy of the entries, and the game plays the copy of the room it loads first (900_ThroneRoom
loads 900_DropShaft_01 first). So a change goes to **every room holding the bank** by default; each room's copy of an
entry's animation is changed (copied entries have keys of their own in each room). Untick it to change this room's
copies only. Empty entries are passed over; the review lists the rooms and how many records change in each.

What motion control does in the game (the value is copied to the character when the record starts playing):

| Value (low four bits) | Root motion |
| --- | --- |
| 0 drive dynamics | The clip's movement is taken back off the character and handed to its dynamics as a speed, so collision and gravity move it. A character without dynamics moves as played. Most retail records. |
| 1 direct | The clip moves the character as played. |
| 2 match dynamics rate | The character moves as played and the clip's speed follows the dynamics' speed (walk and run cycles). |
| 6 suppress translation | The character's position is put back every frame: the clip plays in place. Its turning still turns the character. A script moves it instead (for example along the curve Export root curves writes). |
| 8, 9 | Like 0 and 1, for a transition out of the clip. |

The bits 10, 20 and 40 (hex) go into the character's dynamics flags; with all three set its dynamics stop steering.

**Export root curves...** (Records, under **Root motion**) writes, for each record of the entries, the clip's root
motion: the character's own channel sampled every N ticks (**ticks between samples**), as JSON (or CSV, by the file's
extension). Each sample has the tick, the seconds (tick / rate), the position in the character's animation space (where
it stands and faces when the clip starts; metres, Z up; most moves go along -Y), its change from the start, the yaw
in degrees about Z (unwrapped, so a full turn reads 360) and the rotation as a quaternion. A script that suppresses the
root motion can move the character along it. The animation editor's **Root motion** tab shows the same for one clip,
with **Export...**; click a row to put the playhead there.

**CLI:**

```cli
# lists the records and the rooms holding the bank (CHARACTER: a character, or the bank's key)
animation <project> record ROOM CHARACTER --entries LIST [--record N|all]
# sets them, one undo step
animation ... --motion-control N | --rate R | --repetitions N | --ai-flags N
    | --ai-parameters N [--room-only] [--dry-run]
# writes the curves (FILE.csv: CSV)
animation <project> root-curve ROOM CHARACTER --entries LIST [--record N|all]
    [--step-ticks N] --out FILE
```

**Replace an animation** (task, `swap ... animation`) replaces a clip with a `.glb` (or `.gltf`) animation on the same
bones. Each bone the file animates takes its rotation and position keys; a bone the clip did not animate gets a new
channel; bones the file leaves alone keep theirs. The Check step (and the CLI's plan) lists what is left out: scale
tracks (the game's animations have no scale), animated nodes that are not bones, morph weights; cubic-spline tracks
are sampled into a key at every frame of the clip's rate (the game draws straight lines between keys), stepped
tracks hold each value until the frame before the next key.

## Limits

- Replacing an entry with a new clip can copy many blocks ahead in the room (its read order shifts); it loads in
  place but the room grows.
- A clip without event keys gets an event channel of its own with its first **New key** (the actor's; **In a new event
  channel** adds one to a clip that has some). CLI: `animation event-add ROOM CLIP new --tick T --program N`.
