# What is not possible, and what to use instead

Some things the games or openjade cannot do, so the Studio does not offer them. Where there is another way, it is named
here.

## Levels and story

- **A story-variant world of your own (WW).** The game's story script chooses among its own variants. You can add or
  remove the game's variants (Level setup > Story variants).
- **Farah as a companion.** In The Sands of Time, use her snipe point, hole, teleport point and goal zone (Level kit >
  Story). In The Two Thrones she has no behaviour that follows or shoots.
- **Navigation path costs (SoT).** Generated grids have walkable and blocked samples only.
- **Renaming a level of the game.** Copy it as a zone (New zone > Copy of a level) and name that. Moving a game level
  works, and so does an exit into one in Warrior Within and The Sands of Time.
- **A doorway into a level of the game (T2T).** Copy the level as a zone and lead into that.
- **A Special Load entry that starts at a chosen checkpoint, and new menu pages.** openjade's menus are its own.
- **Endless waves (SoT).** Its spawners work through their list of enemies once.
- **Bosses now and then, chase and moving stragglers in endless waves (T2T).** The waves themselves work.
- **A battle crowd (SoT).** Its sand creatures fight only the Prince.
- **Fight one-liners (SoT, T2T).** Those games do not play enemy voice lines this way.
- **A sword pickup (SoT, T2T).** Give the sword with Level setup > Player start; in The Two Thrones the Level kit's
  Weapon rack gives a second weapon.
- **A player look zone (SoT).** Its five costumes can be worn in Warrior Within and The Two Thrones.
- **Braziers with fire (SoT) and fires other than the wall torch (T2T)** in the Level kit's Lighting row. Place a torch, or
  a light with a fire effect of your own.
- **A dream portal back into your zone (SoT).** It leads back to the game's room.

## Assets

- **LOD sets** (type 4). Use a LOD selector.
- **Another game's LOD selector with its meshes:** its switch distances come over, the meshes are this game's.
- **Texture format 12 and types 4 / 5**, and **animated textures (WW, T2T).** Use a scrolling or flip-book material.
- **Normal-map layers (SoT)** and **shell layers (SoT, WW).**
- **Double-sided materials.** Set the object's draw flags (Inspector > Visual) instead.
- **A WAV turned into Vorbis (WW).** Give an `.ogg`: it is kept as it is.
- **Chained, switched or multitrack sounds** brought from another game. Import each sample as a sound of its own.
- **A new track in a multitrack stored as legacy ADPCM or Vorbis.** Export the tracks and replace the whole bank.
- **Reverb and occlusion values in a `.jtmod`.** They work in play-tests only; occlusion and obstruction are not heard.
- **Deleting or renaming a game's sound event.** Silence it (Volume -96 dB). The mod's own sounds can be renamed and
  deleted.
- **Fonts outside the archive** (SoT POPData.bf, T2T POP3_54.MFT). Give openjade a TrueType font instead (Fonts, menus
  and saves > openjade menus).
- **HUD layout as a form.** It is in the GameInterface scripts: use the script editor.
- **A 4-bit paletted texture with an odd number of texels.** Choose a size with an even texel count.
- **More than 65,535 vertices in one model for the original game.** Simplify or split it, or make the mod for openjade
  (Mod properties > Allow models over 65k).
- **More than 65,535 positions or UVs in one piece of imported level geometry.** Split it into smaller nodes.
- **Tilting or scaling a whole placed Level kit group.** It turns about the vertical; Alt-click one of its objects to tilt
  or scale that object alone.
- **Converting Warrior Within collision boxes to a mesh:** its rooms have none.

## Behaviours and characters

- **Calls into other behaviours' functions across games.** A character whose behaviour needs them runs this game's
  behaviour instead.
- **Enemy difficulty for some Two Thrones enemies.** The sand guards, dark warriors, guards, sand gate guards, thralls,
  archers, the Brute and the Illusion's damage keep their own numbers. Damage goes up in whole steps (x1 to x4).
- **An enemy behaviour on a character with its own rig.** Such a character plays its own clips only. For an enemy with a new
  look, rig the model to the enemy's own skeleton (Replace a model, or the new enemy variant's model).
- **More than 63 bones in your own rig.**
- **Collision, several outfits or scale keys on a character from your own rigged file.**
- **Throw targets for bosses, and power altars (WW).** Powers come with the player start or the time portal's fountain.

## Level kit

- **The rotating claw and throw targets** are not kit items. Use the blade pillars, roller and axe pillars.
- **Chain walls started by a cinematic** are not in the kit; the standalone one is.
- **Boss arenas leave out** a change of level after the fight, Warrior Within's story manager, The Sands of Time's sand
  vision and monster-room portal, and The Two Thrones Vizier's teleport.

## Live link

- **Swapping a changed room into the running level.** Hot reload restarts the game at the same place.
- **A breakpoint on a line of a script's main part.** Use a line inside a function.
- **Story flags as a list.** They are script variables: watch and set them live.

## Command line

- **`object --move` and `--drop` on an object whose file stands for several rooms.** Move it in the level view: it asks
  where the change applies.
