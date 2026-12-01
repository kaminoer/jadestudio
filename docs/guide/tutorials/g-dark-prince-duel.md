# Tutorial g: Dark Prince Duel — building a custom multi-phase boss fight (The Two Thrones)

This guide walks you step by step through recreating the **Dark Prince Duel** mod for *Prince of Persia: The Two Thrones* entirely in the **Jade Studio GUI**. Instead of building a new zone from scratch, this mod transforms the retail Mental Realm boss room (`900_ThroneRoom`) into a full multi-phase boss encounter against `ACT_Platform_SandPrince` — complete with a live boss health bar, a functional chain whip, cloned shadow fighters with pooled weapons, a glowing sand-bubble shield with custom scrolling materials, light-streak teleports and telegraphs, flaming chain-sweep particles, retargeted and custom animations with script-driven root motion, four dynamic script-triggered cutscenes, ducking custom boss music, an interactive button-mash struggle, and a modular 16-file AI script system.

---

## Overview of what you will build

| System | Assets & Jade Studio GUI tools used |
|---|---|
| **Arena backdrop** | **Copy into level** (`820_TowerTop_P02` Babylon buildings, vegetation, sand gates, and distant smoke into `900_ThroneRoom`) |
| **Boss, clones & chain whip** | **Copy into level** (`Amir_Belt`, `Amir_BeltHead`, `Amir_Hand_Belt` for boss + 6 clones; `999_TransformRoom_SE_Pr_ini` for defeat/loss), **Duplicate** + **Stub out** (`DP_Clone_Template`), **Inspector > Structure** |
| **Shield mesh & materials** | **Import geometry** (`sandbubble.glb` → `DPDuel_SandBubble`, `DPDuel_SandRipple`; seen in the view first, linked to its file), **Material editor** (texture thumbnails) (Alpha add, No depth writes, Texture factor alpha, Scroll U/V, additive rim layer), **Inspector > Visual** (`Start hidden`) |
| **Light streaks & fire particles** | **Create > Effects & sound > Light streaks** (drawn in the level view) / copied `FX_PSPTrans_BEM_Chest` (`DPDuel_SandFlash`, `burst`, `shimmer`, `tell`, `sweepA/B`, `ghost`), **Create > New particle effect** + **Particle editor** (`DPDuel_SwFire_1..14`) |
| **Animations & events** | **Mod > Change the game > Animation bank...** (**Another bank beside**, **Copy entries**, **Retarget by bone name**, **New clip** from `.glb`, **Records** motion control `6`, **Export root curves**), **Animation editor > Events** (channel 38 keys) |
| **Audio & UI text** | **Sounds panel > This mod's new banks** (`j00.sb0` + `plaza_loop.wav`), **Zone banks** (`0xDE003264`), **Text panel > Tutorials** (`5000B2E8.40`) |
| **Dynamic cutscenes** | **Mod > Create new > Cutscene...** (**When a script starts it**, **Keys follow an object**, **No line**): `DPDuel_Summon`, `DPDuel_Final`, `DPDuel_Defeat`, `DPDuel_Loss` |
| **Boss AI & combat scripts** | **Script editor** + **Behaviour...** (**Declare what this script uses**, **New script file**, **Save > Everywhere**): 7 retail script hooks (`0700D5D7`, `0700D5D8`, `0700D5DB`, `0700D5E1`, `0700D5E9`, `0700E50C`, `09001876`) + 16 modular script files on behaviour `0700D5DD` |

### Working in the level view

`900_ThroneRoom` is a level of the game, and the Studio treats it like one of your own: every tool below works in it and writes into your mod. The Cutscene, Import geometry and Create forms stay open **beside the view** and start on the open level. **Pick** takes a point with a click and the eyedropper an object; points, boxes and aims show as handles you drag (**Shift** up and down, **Ctrl** snaps). Coordinates below are the mod's own: type them for an exact copy. The view draws placed animated characters with their bodies (the Dark Prince, the belt props), chains by their parts and light streaks as the engine does (**Show > Light streaks**), so most of this fight can be arranged by eye. **Links of the selected object** (**Show** menu) draws what an object starts, names and is named by.

> **No scripts needed for a simpler boss:** **Mod > Create new > Boss fight** makes one from choices (a family's enemy or what a spawner spawns, its health, what happens as the fight starts, at each share of its health and when it is beaten), and **Event rules** does the same for *when ... do ...* anywhere in a level. See [Bosses and story sets](../bosses-story-sets.md). This tutorial builds what those cannot: a moveset, clones and set pieces of its own.

---

## 1. Create the mod and dress `900_ThroneRoom`

1. Open your unpacked **The Two Thrones** workspace in Jade Studio.
2. Create a new mod: **Mod > New mod...**
   - **Name**: `dark_prince_duel`
   - **Title**: `Dark Prince Duel`
   - **Description**: `900_ThroneRoom: the Dark Prince as a real boss fight (boss bar, combos, clones, voice lines)`
3. Open `900_ThroneRoom` from **Assets > Levels** (or press **Ctrl+T**). Notice that `900_ThroneRoom` is part of the `900_*` level group (12 rooms total, starting with `900_DropShaft_01`).
4. **Add the Babylon Tower Top backdrop** (optional visual framing that replaces the empty void around the throne platform):
   - Open `820_TowerTop_P02` in a second tab (or locate its objects in **Assets**).
   - Select the distant city buildings, vegetation, and spire shadows (`820_TowerTop_P02_LowerBuildings*`, `UpperBuildings*`, `Veg_*`, `2Sided_*`, `Floor_around`, `Shadows_Spikes` — 44 objects), and copy them into `900_ThroneRoom` via **Copy to level...** on the toolbar (or **Copy into level** in Assets). **Shift-drag** draws a selection box.
   - Select the fake sand gates, fade city, and distant smoke plumes (`820_Fake_SandGates*`, `820_Fake_Fade_City`, `820_fake_smok_*` — 33 objects), and copy them into `900_ThroneRoom`.
   - Select each copied batch in `900_ThroneRoom` and use the level view **Move** gizmo to align them below and around the throne arena (`-6.93, 251.86, 679.0`). To move one building about its base rather than its file's origin, use **Set pivot > Foot** in **Inspector > Transform**.

---

## 2. Set up the boss, clone template, chain-whip props, and transform kit

### 2.1 Chain-whip belt props (Boss + 6-clone pool)
The Dark Prince's chain whip consists of three objects from the playable Dark Prince (`AMIR` / `DarkPrince_Shape`): `Amir_Belt.gao`, `Amir_BeltHead.gao`, and `Amir_Hand_Belt.gao`.
1. Use **Copy into level** (with **Unique** copies) to copy `Amir_Belt.gao`, `Amir_BeltHead.gao`, and `Amir_Hand_Belt.gao` into `900_ThroneRoom`.
2. Open **Inspector > Structure** on each copied object to strip player-only behaviour/controller components that would conflict with boss script control.
3. Rename the first set in the **Outliner** to `DP_Boss_Belt.gao`, `DP_Boss_BeltHead.gao`, and `DP_Boss_HandBelt.gao`.
   The outliner, the form fields and the view's labels show the new names at once.
4. Duplicate (`Ctrl+D`) the cleaned trio 6 times for the runtime clone pool:
   - `DP_Clone_Belt_1..6.gao`
   - `DP_Clone_BeltHead_1..6.gao`
   - `DP_Clone_HandBelt_1..6.gao`
   *(The view draws each belt by its chain parts, so you can see all seven sets. Record their hex keys — your chain-whip script `DPChain_Lend` / `DPChain_Return` will lend and reclaim them by slot.)*

### 2.2 Hidden clone template (`DP_Clone_Template`)
1. In `900_ThroneRoom`, select `ACT_Platform_SandPrince.gao` and duplicate it (`Ctrl+D`, unique copy).
2. Rename the duplicate to `DP_Clone_Template.gao` and clean any room-unique links via **Inspector > Structure** if needed.
3. **Stub it out**: right-click `DP_Clone_Template.gao` in the Outliner (or press **Delete** → **Stub out**).
   - Stubbing keeps its key, mesh, skeleton, and behaviour loaded in the room while setting **Start hidden** and **Start inactive**, so it never appears or blocks lock-on until your script calls `Spawn()` on it.
4. Once you add the `dpBossMode` variable in Step 7, open `DP_Clone_Template.gao` in the **Variables editor** and set its instance value `dpBossMode = 2` (so its init script immediately marks it as a non-targetable template).

### 2.3 Transformation kit (`DPDuel_TransformKit`)
1. Copy `999_TransformRoom_SE_Pr_ini.gao` into `900_ThroneRoom` (unique copy) and rename it `DPDuel_TransformKit.gao`.
2. Clean unnecessary components via **Inspector > Structure** so your player-loss script (`DPLs_TransStart` / `DPLs_Swap`) can trigger the Dark Prince transformation effect during the loss cutscene.

---

## 3. Meshes, textures, materials, light streaks, and fire particles

### 3.1 Sand-bubble shield (`sandbubble.glb`) and scrolling additive materials
When the Dark Prince summons clones, he raises a glowing, swirling sand shield around himself.
1. Prepare `sandbubble.glb` in Blender with two objects:
   - **`DPDuel_SandBubble`**: two nested ellipsoid shells (`1.40 × 1.40 × 2.20 m`, centred at pelvis height `1.0 m`) using two material slots — slot 0 (outer shell) and slot 1 (inner shell).
   - **`DPDuel_SandRipple`**: a slightly larger outer shell used for shielded hit ripples and the shield-break burst.
2. In `900_ThroneRoom`, choose **+ Add > Import geometry...**, select `sandbubble.glb` and set its materials to **over** under **Blending (soft transitions)** (parts drawn over get no collision). The shell stands in the view where it will land: drag its point onto the Dark Prince, set **Scale** against his body if needed, leave **Objects turn about their own foot** unticked (the shells keep the pivots of the file), then **Plan the import** and import. The file stays linked: after a change in Blender, **Imported files > Import again** brings it in place and keeps the materials you set below.
3. Open **Inspector > Materials...** on `DPDuel_SandBubble` (opens the **Material editor**). **Choose...** picks each layer's texture from thumbnails, the mod's own and this game room's included; scrolling layers run in the view while **Show > Animate** is on:
   - **Slot 0 (outer shell)**:
     - **Base colour**: `#80664980` (warm translucent sand)
     - **Options**: tick **No depth writes**, untick **Receive projected shadows**
     - **Layer 1 (base sand)**: **Blend** = `Alpha add`, **Color source** = `Material base color`, tick **Wrap U**, **Wrap V**, **Linear filtering**, **Disable depth writes**, **Texture factor alpha** (`factorAlpha = 176`), **Scroll U**, **Scroll V** (set scroll rates in UV offset so sand flows around the shell)
     - Click **Add layer** → **Additive** (Layer 2, Fresnel rim): set **UV source** to sphere/environment mapping (`projectionPlane: YZ`, `projectionSpace: Model`), **Alpha add**, **Texture factor alpha** enabled so the rim flares brightly from any viewing angle.
   - **Slot 1 (inner shell)**:
     - **Base colour**: `#6B4F3380`, **Alpha add**, **No depth writes**, **Texture factor alpha** (`factorAlpha = 112`), **Scroll U/V** in the opposite direction.
4. Open **Inspector > Materials...** on `DPDuel_SandRipple`:
   - **Base colour**: `#9E805780`, **Alpha add**, **No depth writes**, **Texture factor alpha** (`factorAlpha = 0`, controlled at runtime via `SetMaterialBlendField11To15Scaled`), **Scroll U/V** enabled.
5. On both `DPDuel_SandBubble` and `DPDuel_SandRipple`, open **Inspector > Visual** and tick **Start hidden** (and two-sided if needed). Scripts will reveal them with `SetSecondaryListDisabled(0)` and scale/fade them every frame.

### 3.2 Light streaks (teleports, telegraphs, bursts, & sweeps)
1. Either use **Mod > Create new > Effects & sound > Light streaks** (which clones `FX_PSPTrans_BEM_Chest` cleanly with **Start off** enabled) or duplicate `FX_PSPTrans_BEM_Chest.gao` in `900_ThroneRoom` and strip extra components via **Inspector > Structure**. Once made, the level view draws every streak as the engine does, with its noise and layout (**burst**, **ring**, **column**...); one with **Start off** shows 1 m long while it is selected.
2. Create 7 named streak objects for the boss's VFX pool:
   - `DPDuel_SandFlash.gao` — sand-step teleport departure/arrival flash
   - `DPDuel_Fx_burst.gao` — radial shockwave / shield-break burst
   - `DPDuel_Fx_shimmer.gao` — ambient aura / summon shimmer
   - `DPDuel_Fx_tell.gao` — unblockable heavy-attack telegraph glow
   - `DPDuel_Fx_sweepA.gao` & `DPDuel_Fx_sweepB.gao` — clone chain-sweep ribbons
   - `DPDuel_Fx_ghost.gao` — struggle / phantom flash
3. Each streak object is driven at runtime by scripts using `SetType23Float(selector, 0, length)` (0 hides it) and `SetType23Float(selector, 10, opacity)`, plus `SetPosition` / `SetOrientation`.

### 3.3 Chain-sweep fire particles (`DPDuel_SwFire_1..14`)
During the sweeping chain-whip set piece, 14 fire emitters trace the fiery chain across the arena.
1. Open **Mod > Create new > Effects & sound > New particle effect**.
2. Create `DPDuel_SwFire_1` at `(-6.93, 251.86, 670.0)` (parked below the arena floor until moved into place by script).
3. Double-click its particle generator in **Assets** to open the **Particle editor** and tune it for a dense, short-lived glowing flame trail:
   The level view runs the saved generator with its sprite (**Show > Particles**), and the creator's **Show it in the level view** runs it before it is made.
   - **Max particles**: `60`
   - **Emission rate**: `260.0`
   - **Birth shape**: `1` (box/line), **Birth size**: `0.44, 0.015, 0.0`
   - **Width**: `0.10–0.16 m`, **Height**: `0.06–0.10 m`, **Spread**: `0.3`
   - **Primary life**: `0.04–0.07 s`, **Secondary life**: `0.08–0.12 s`
   - **Acceleration Z**: `0.5` (gentle upward lick of flame)
   - **Colours**: Start `#6B4D8CFF` → End `#001A47BF` (bright fire/amber core fading cleanly)
4. Open its material in the **Material editor**: set **Blend** = `Alpha add`, **Color source** = `Visual vertex colors`, **Disable depth writes** = ticked, `factorAlpha = 72`.
5. Repeat (or use **Array... > Make 13 copies** on the toolbar and rename them) to create all 14 emitters: `DPDuel_SwFire_1` through `DPDuel_SwFire_14`.

---

## 4. Animation banks, retargeting, custom clips, root curves, and event keys

This is the heart of giving the Dark Prince boss a real moveset and synchronized struggle/clash animations.

> **Important (multi-room bank copies):** In *The Two Thrones*, `ACT_Platform_SandPrince`'s bank (`0700D5EA`) is stored in all twelve `900_*` rooms, and the Prince's bank (`2D000ACC`) is stored in eleven rooms. Because the game plays the copy from whichever room loads first (`900_DropShaft_01`), **always leave "In every room holding the bank" ticked** when adding clips or editing records!

### 4.1 Copying and retargeting combat moves onto the Dark Prince (`0700D5EA`)
1. Open **Mod > Change the game > Animation bank...**, select room `900_ThroneRoom` and character `ACT_Platform_SandPrince` (bank `0700D5EA`).
2. **Copy Dark Prince playable moves**: open **Copy entries from another bank...**. Beside the room field, **Choose...** lists the characters by name and opens the chosen one's bank next to this one (the same as ticking **Another bank beside**): each entry plays there, Ctrl and Shift choose several, and **Take the ... chosen beside** fills in the entries, or drag them onto an entry on the left. Banks no character of their room plays are named by hand:
   - **Source room / bank**: `Dynamic_Actions_FFF_SandPrince` (75 entries — his sword & chain-whip combos, spins, blocks, and counters).
   - **Source room / bank**: `Dynamic_Actions_SpeedKill_SandPrince` (6 entries — grabs/finishers).
   - **Source room / bank**: `Dynamic_Actions_FFF_Prince` (1 entry).
   - **Check the copy**, then **Copy the entries**. Every record, blend, transition, sound, and hit-window event key (`SendWakeEventWithState(2, 213)` / `(2, 214)`) comes along automatically.
3. **Retarget moves from other skeletons**: use **Copy entries from another bank...** again and tick **Retarget by bone name** (entries dragged over from another skeleton tick it for you; **Choose...** names the rig donor by character):
   - From `AMIR` (32 entries: 19 + 13 in two passes) — retargets Amir/Prince stances, walks, and reactions onto the Sand Prince skeleton.
   - From `ACT_Enemy_DarkWarrior` (5 entries) — retargets heavy enemy attacks/staggers.
   - Jade Studio matches bones by name, corrects the rest pose, scales root motion by hip height, and preserves all hit-window and sound event channels.

### 4.2 Adding custom `.glb` clips (teleports, struggle, & sword clash)
1. In **Animation bank...** on `0700D5EA` (`ACT_Platform_SandPrince`), click **New clip...** (with **In every room holding the bank** ticked):
   - Import `sand_rise.glb` at entry `1020`, `sand_arrive.glb` at entry `1021`, `sand_hover.glb` at entry `1022` (hover loops; rise/arrive play once; set **Frames per second** to match Blender's Frame Rate).
   - The same window takes **From another character's clip** instead: choose the game, the character and the clip, each one playing as it is chosen.
   - Import `DPDuel_BossLock_841.glb` at entry `841` (the boss's side of the sword-lock clash).
2. Switch **Animation bank...** to the **Prince** (bank `2D000ACC`), with **In every room holding the bank** ticked, and import his paired struggle and clash animations via **New clip...**:
   - `DPDuel_Victim_704` through `DPDuel_Victim_708` (entries `704–708`: caught in chain struggle, struggle loop, break free, slam)
   - `DPDuel_Strike_715` (entry `715`: struggle break counter-strike)
   - `DPDuel_LockIn_728` and `DPDuel_Lock_732` (entries `728, 732`: sword-lock clash entry and push loop)

### 4.3 Suppressing root motion & exporting root curves
Retail player animations drive dynamics directly, which can cause a boss AI to slide off ledges or desync from scripts.
1. In **Animation bank...** on `0700D5EA`, click **Records...**.
2. Enter the copied combat entry ranges, tick **Motion control**, set it to **`6` (suppress translation)**, check **In every room holding the bank**, click **Check the change**, then **Change the records** (applies across all ~348 combat records in one undo step).
3. In the same **Records...** window, click **Export root curves...** (under **Root motion**), choose a step interval (e.g., every 2–3 ticks), and export to JSON/CSV.
   - You will embed these sampled `(forward, side)` displacement curves into your root-driver script (`7A02039A`: `DPBoss_RootFwd`, `DPBoss_RootSide`, `DPBoss_RootDrive`) so the boss moves along exact animation arcs while respecting arena bounds and collision.

### 4.4 Adding animation event keys (Channel 38)
1. Open the 12 Prince clash/struggle clips (`7A020558`, `7A02055A`, ..., `7A02056E`) in the **Animation editor** (double-click in **Assets**).
2. Switch to the **Events** tab, scrub the playhead to **tick 4**, and click **New key at the playhead** (with **In a new event channel** → channel `38`) to fire the state/synchronization event expected by the clash/struggle scripts. Sounds of event keys are chosen by name.

---

## 5. Custom boss music, Zone banks, and Tutorial prompt text

### 5.1 Adding the custom looping boss theme (`j00.sb0`)
1. Open **View > Sounds panel** → **This mod's new banks**.
2. Click **New bank**:
   - **Name**: `j00` *(The Two Thrones requires 3-character bank names)*
   - **Settings like**: `000` (`sound/000.sb0`)
3. On `j00.sb0`, click **Add sound**:
   - Pick your trimmed boss music file (e.g., `plaza_loop.wav`, 32 kHz stereo IMA ADPCM).
   - Tick **Loop** so it plays seamlessly; **Play** hears it.
   - Note the assigned event ID (e.g., `0x008A0008`).
4. Switch to **Sounds panel > Zone banks**, select `900_ThroneRoom`'s bank set (`0xDE003264`), and click **Add** → `j00` (giving 12 banks total: `000, 001, 003, 002, 005, 004, 00c, 010, 00w, 00p, 04f, j00`).

### 5.2 Adding the struggle prompt text
1. Open **View > Text panel** → **Tutorials** tab (English).
2. Click **Add / Edit** (or **Create > Text > Tutorial line**):
   - **Key**: `5000B2E8.40`
   - **Text**: `Tap {BC} to break free!`
   - `{BC}` renders the player's bound Attack/Action button icon in-game.

---

## 6. Script-triggered, object-relative cutscenes

All four mid-fight camera cuts (`DPDuel_Summon`, `DPDuel_Final`, `DPDuel_Defeat`, `DPDuel_Loss`) are started dynamically by AI scripts and attached to the boss or Prince so they work cleanly anywhere in the arena.

Open **Mod > Create new > Cutscene...** (it opens on `900_ThroneRoom`, beside the view) and create each one:

1. **Common settings for all four cutscenes**:
   - **Room**: `900_ThroneRoom`
   - **Start**: **When a script starts it** — **Stands at** `(-6.93, 251.86, 679.5)` (or `679.0` for Summon); the manager's spot is a point you drag in the view.
   - Tick **Keys follow an object the script attaches the camera to** (`relative: true` — every key is metres from the attached actor: `+X` left, `-Y` front, `+Z` up).
   - Tick **No line (a script speaks)** (`noLine: true` — your voice script plays dialogue directly).
   - Tick **The Prince stands still during it**; **Jump fast-forwards it** is given per cutscene below.
2. **Per-cutscene camera parts** (all use ease `inout`):
   - **`DPDuel_Summon`** (*Fast-forward: `always`*) — 2 parts:
     - Part 1 (`2.2 s`): tight push-in from `(0.9, -3.6, 1.55)` → `(0.5, -2.3, 1.5)` looking at `(0, 0, 1.35..1.45)`.
     - Part 2 (`2.8 s`): wide pullback from `(2.6, -5.2, 2.3)` → `(3.2, -5.6, 2.6)` looking at `(0, 0.2, 1.2)` as clones emerge.
   - **`DPDuel_Final`** (*Fast-forward: `always`*) — 2 parts:
     - Part 1 (`2.6 s`): dramatic low-angle push-in `(1.3, -3.4, 0.35)` → `(0.7, -2.5, 0.45)` looking up at `(0, 0, 2.0..2.3)` as the boss hovers in a sandstorm.
     - Part 2 (`3.4 s`): opposite low-angle pullback `(-1.4, -3.1, 0.5)` → `(-2.3, -3.9, 0.7)` looking at `(0, 0, 2.1..1.7)`.
   - **`DPDuel_Defeat`** (*Fast-forward: `always`*) — 2 parts:
     - Part 1 (`3.4 s`): side profile `(-2.1, 0, 1.42)` → `(-1.8, 0, 1.38)` looking at `(0, 0, 1.25)`.
     - Part 2 (`3.0 s`): slight shift `(-2.3, 0.8, 1.42)` → `(-2.05, 0.9, 1.38)` looking at `(0, 0.8..0.9, 1.25)` as the Dark Prince dissolves.
   - **`DPDuel_Loss`** (*Fast-forward: `never`*) — 1 continuous 6-key orbital glide (`1.0 s`, `2.1 s`, `0.75 s`, `0.55 s`, `2.4 s`, `8.0 s`) circling from `(-0.55, -3.5, 1.55)` up to `(-2.2, -2.4, 2.9)` and settling at `(-1.9, -2.7, 1.85)` as the Prince falls and transforms.
3. Play the **Preview**: the keys are drawn around the manager's spot, with the Dark Prince's body in the view. Click **Create** for each. Note the manager and camera object keys printed in the review — your scripts will start each cut using the standard relative protocol:
   ```c
   // 1. Place camera at key 1 relative to target, then parent it
   cam.SetPosition(targetPos + worldOffset);
   cam.SetOrientation(lookDir, MakeVec3(0, 0, 1));
   cam.SetPairParent(targetObj);
   // 2. Ask the cutscene manager to start
   started = manager.AskToStart$571B(CurrentHandle());
   // 3. When manager.IsIdle$5727() returns 1 (or on abort), detach:
   cam.DetachPair();
   ```

---

## 7. Boss AI and combat scripting architecture

Rather than replacing `ACT_Platform_SandPrince`'s behaviour (`0700D5DD`), Dark Prince Duel **extends** it cleanly using Jade Studio's **Script editor** and **Behaviour...** menu, keeping all retail throne-room infrastructure intact while gating every new feature behind `vars.dpBossMode == 1`.

### 7.1 Adding variables, functions, and new script files in the GUI
1. Open any script of `ACT_Platform_SandPrince` (behaviour `0700D5DD`, e.g., `0700D5E1`) from **Assets** or **Inspector > Behaviour**.
2. **Create modular script files**: open **Behaviour... > New script file in this behaviour...** to create clean, topic-focused files instead of one huge file. The behaviour's scripts are listed as "..., script 2 of 5", so retail and added ones are easy to tell apart.
3. **Write first, declare after**: paste or write the script using the variables and functions you want, the functions without an id, then open **Behaviour... > Declare what this script uses...**. It lists every `vars.NAME` the behaviour does not have and every function the text defines without an id; check the types (a guess is marked `?`) and start values and click **Declare the ... (one undo step)**. The variables are appended to the behaviour's table (all retail offsets stay valid), the functions get sequential IDs in its new function table (`$6148`, `$6149`, ...), and the IDs are put into your text.
   - Say a type in the text with a line of its own:
     ```c
     // @new int dpBossMode = 1
     // @new int dpMaxHP = 2400
     // @new float dpStateTime = 0
     // @new object dpTurnHolder
     ```
   - Declare the files other files call first. **Add variable...** and **New function...** still add one at a time.
4. **Places by eye**: a vec3 variable has **Pick** and a switch in the **Variables editor** that shows it as a point in the level view, to be dragged there (weapon spots, arena centre, clone points).
5. **Save everywhere**: when you click **Save**, choose **Everywhere** (so all 12 `900_*` rooms get the compiled script). Jade Studio automatically adds your new function table to any calling behaviour's table list across every room!

### 7.2 Wiring the 7 retail script hooks
Add minimal, guarded hooks inside the 6 retail scripts of `0700D5DD` plus `Actors_Manager` (`09001876`):

| Retail script | Hook purpose | Core code added |
|---|---|---|
| **`0700D5DB`** (Init) | Initialize HP, take Boss HUD slot 1, or disarm clone template | Call `DPBoss_Start$6148();` |
| **`0700D5E1`** (Main loop) | Run boss HUD tick, AI brain, clone vanish check, & chase fix | `if (vars.dpBossMode == 1 && vars.dpIsClone == 0) { DPBoss_Tick$6149(); }` and `DPBoss_Brain$6172();` (clones check `DPBoss_CloneGone$6182()`) |
| **`0700D5D7`** (Event handler) | Forward animation hit-window events (`213` on / `214` off) & log hurt events | `if (vars.dpBossMode == 1) { DPBoss_OnAnimEvent$616D(local_1[40], local_1[44]); }` |
| **`0700D5D8`** (Hurt handler) | Route incoming damage through boss shield, stagger, poise, & phase gates | `if (vars.dpBossMode == 1) { return DPBoss_Hurt$6170(); }` |
| **`0700D5E9`** (Death handler) | Release chain whip, notify owner if clone died, or trigger boss defeat | `DPChain_Release$6152();` → `DPBoss_CloneDown$6175();` or `DPBoss_OnDeath$614A();` |
| **`0700E50C`** (Combat queries) | Intercept vault-over strikes (`50..56`) & answer Prince lock-on/block queries | `DPBoss_VaultStrike$6177(...)` and `DPBoss_QueryAnswer$616F(arg0[48], arg0[40])` |
| **`09001876`** (`Actors_Manager`) | Route hits to `ACT_Platform_SandPrince` & expose HP / Max HP to the boss HUD bar | Forward hit events to `arg0.Platform_SandPrince_561F(arg1)` when active |

*(Tip: you can also use **Inspector > Behaviour > Boss health bar** on `ACT_Platform_SandPrince` to auto-wire `Actors_Manager`'s HP/MaxHP queries, then customize the boss logic on top.)*

### 7.3 Modular architecture of the 16 custom script files
Split your boss mechanics into focused script files under behaviour `0700D5DD` (mirroring `dark_prince_duel`'s 16 files):

1. **Core lifecycle & Boss HUD (`7A020001`)** — `DPBoss_Start`, `DPBoss_Tick`, `DPBoss_OnDeath`, `DPBoss_LogEvent/Hurt/Query`
   - Calls `SetPlayerSlot(1)` to claim the retail boss health bar slot, sets `vars.maxHitPoints = vars.dpMaxHP`, and logs telemetry prefixed with `"DPDUEL"` when `[game] script_debug_log = true`.
   - If `vars.dpBossMode == 2` (the stubbed clone template), unregisters from lock-on via `__Actors_Manager.Actors_Manager_51DA(0, CurrentHandle())`.
2. **Chain whip & clone belt pool (`7A020050`)** — `DPChain_Init/Tick/Out/In/Release/Near/Block/Lend/Return`
   - Attaches `DP_Boss_Belt` / `BeltHead` / `HandBelt` to the boss and lends slots `1..6` of `DP_Clone_Belt_*` to spawned clones via a bitmask (`dpPoolMask`).
3. **Combat brain & combo tree (`7A020380`)** — `DPBoss_Brain`, `DPBoss_Decide`, `DPBoss_ComboStart/Next/Link`, `DPBoss_SpinStart`, `DPBoss_GrabStart`, `DPBoss_CounterStart`, `DPBoss_GuardStart`, `DPBoss_TryHit`, `DPBoss_Deliver`, `DPBoss_Hurt`
   - Full state machine (`dpState`): neutral stance, circling, approaching, branching sword/chain combos, spin attacks, guard & counter-attack, vault punish, hit-window delivery (`213`/`214`), and phase transitions (`DPBoss_Phase`).
4. **Clone waves & turn coordinator (`7A020398`)** — `DPBoss_SpawnClone`, `DPBoss_CloneWaves`, `DPBoss_CloneKilled`, `DPBoss_TakeTurn`, `DPBoss_CloneVanish`
   - Clones `DP_Clone_Template` via `Spawn()`, positions them on clear arena points, coordinates attack turns (`dpTurnHolder`) so clones don't pile on unfairly, and tracks wave kills to drop the boss's shield.
5. **Voice lines & taunts (`7A020399`)** — `DPBoss_Say`, `DPBoss_SayNow`, `DPBoss_VoiceTick`, `DPBoss_VoiceOnce`, `DPBoss_VoiceEvent`
   - Cooldown-gated Dark Prince combat taunts, phase lines, and clone-summon lines that never overlap.
6. **Scripted root-motion driver (`7A02039A`)** — `DPBoss_RootFwd`, `DPBoss_RootSide`, `DPBoss_RootHas`, `DPBoss_RootDrive`
   - Uses the curves exported in Step 4.3 to translate the boss cleanly along each animation's forward/side arc while motion control `6` suppresses raw engine root displacement.
7. **Sand-step teleport & chain pull (`7A02039C`)** — `DPBoss_SandStepTry/Go/Tick`, `DPFX_FlashOut/In/Tick`, `DPBoss_PullStart/Launch/Hook/Tick`
   - Gap-closers: teleports behind/around the Prince using `sand_rise`/`sand_arrive` + `DPDuel_SandFlash` streaks, or launches a chain pull (`DPBoss_PullChain`) to reel in a fleeing player.
8. **Summon cutscene choreography (`7A0203A4`)** — `DPBoss_CutStart/Camera/Clones/Beats/Tick/End`
   - Triggers `DPDuel_Summon`, positions the boss and emerging clones on cue, freezes combat safely (`DPBoss_CutNoHarm` / `NoHurt`), and releases control cleanly even if skipped.
9. **Tactics, shield, adaptive AI, enrage, difficulty, final phase & defeat (`7A0203BC`)** — `DPBoss_ShieldTick`, `DPBoss_AdaptTick`, `DPBoss_TellArm/Glow`, `DPBoss_ParryCheck`, `DPBoss_FinStart/Tornado/Tick`, `DPBoss_EnrageTick`, `DPBoss_DfSet/Start`, `DPBoss_DefeatStart/Dissolve/Tick`
   - Scales damage/aggression by game difficulty, detects repeated player habits (`DPBoss_Adapt*`) to counter-taunt and adapt, manages the phase-transition HP gates (`DPBoss_GateCap`), drives the glowing heavy-attack tell (`DPDuel_Fx_tell`), runs the hovering Final Phase sandstorm (`DPDuel_Final`), and plays `DPDuel_Defeat` when HP reaches 0.
10. **Dynamic boss music controller (`7A0203BD`)** — `DPBoss_MusicTick`, `DPBoss_MusicEnd`
    - Plays your custom `0x008A0008` loop on the Prince's Voices route (`prince.PlaySoundEvent(0, sound_event_ref(0x008A0008))`) so Sand Rewinds never cut the music, mutes the retail trigger bed, ducks volume (`-5 dB` during cutscenes, `-2.5 dB` under voice lines), and fades out on victory or death.
11. **Sand Bubble shader controller (`7A0203CA`)** — `DPBubble_Alpha`, `DPBubble_Attach`, `DPBubble_Hit`, `DPBubble_Break`, `DPBubble_Tick`
    - Moves `DPDuel_SandBubble` and `DPDuel_SandRipple` to the boss's pelvis bone (`vars.animChild3`) every frame, pulses opacity via `SetMaterialBlendField11To15Scaled(slot, layer, 0..31)`, and accelerates UV scroll on shield break via `SetMaterialRowValue(0, 0, 4, 0.25f)`.
12. **Chain-sweep set piece & button-mash struggle (`7A02047C`)** — `DPSw_*`, `DPSg_*`, `DPSet_*`
    - Coordinates two clones stretching a glowing chain (`DPDuel_Fx_sweepA/B`) across the arena for the Prince to jump over, and runs the chain-grab struggle (showing `5000B2E8.40` `"Tap {BC} to break free!"`, tracking button mashes `dpSgMeter`, and playing `DPDuel_Victim_704..708` / `DPDuel_Strike_715`).
13. **Sword clash & combat polish (`7A02059F`)** — `DPCl_*`, `DPFix_*`, `DPVar_*`, `DPGr_*`, `DPKd_*`, `DPBb_*`, `DPAct_*`
    - Synchronizes blade-lock clashes (`DPDuel_LockIn_728`, `DPDuel_Lock_732`, `DPDuel_BossLock_841`) with camera lean/shake and mash-off winner resolution, plus variety weights and guard-break checks.
14. **Chain-sweep fire trail (`7A0205D8`)** — `DPSwF_Do/All/Chain/Place/Off/Guard/Init`
    - Distributes the 14 `DPDuel_SwFire_1..14` particle emitters evenly along the active chain-sweep line and parks them back below the floor (`Z = 670`) when the sweep ends.
15. **Opening taunt & high-sweep judge (`7A0205D9`)** — `DPOp_*`, `DPSwH_*`
    - Handles the opening standoff pacing before the first blow and checks jump-clearance height (`DPSwH_Judge`) during chain sweeps.
16. **Player-loss cutscene (`7A0205E2`)** — `DPLs_*`
    - Intercepts lethal damage on the Prince to play `DPDuel_Loss` with `DPDuel_TransformKit` before handing off to Game Over / retry.

---

## 8. Verify, debug, and package

1. **Level & script checks**:
   - Open **Mod > Level setup > Check level** on `900_ThroneRoom` and click **Check**.
   - **Show** on a row selects and frames its objects in the view. Pay special attention to:
     - **Unbound calls**: if any script calls a new `$61xx`/`$62xx` function whose table isn't listed on the calling behaviour, click **Fix** (`Link function tables`).
     - **Bank copies differ**: confirms that every `900_*` room's copy of `0700D5EA` and every room's copy of `2D000ACC` has your new entries and records.
     - **Sound banks**: confirms `j00` is in `900_ThroneRoom`'s bank set (`0xDE003264`).
2. **Debug with script telemetry**:
   - In openjade's config, enable `[game] script_debug_log = true`.
   - Click **Play** in Jade Studio on `900_ThroneRoom`.
   - After testing, check `openjade.log` for `"DPDUEL"` lines (boss HP/HUD state, hit windows, shield state, clone turns, music ducking, and cutscene transitions). If a script fault occurs, Jade Studio's **Problems** panel offers **Open script at the fault** to jump straight to the offending line.
   - The **Changes** panel's search finds an edit by its change, place or file (`DPBoss`, `0700D5EA`, `cutscene`), to look at it or **Revert** it.
3. **Build & share**:
   - Once `Check level` is clean and the full fight plays cleanly through retries, victory, and defeat, open **Mod > Build .jtmod...** to export your finished mod.
