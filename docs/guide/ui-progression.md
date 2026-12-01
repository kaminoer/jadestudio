# UI and progression: fonts, menus, saves

**Mod > Change the game > Fonts, menus and saves...** has the tabs below.

```cli
ui <project> ...   # the archive's data
menus <project> ...   # openjade's own menus
```

## Fonts

Every font opens in the **font editor**: its glyph sheet (the atlas and the rectangles). Change a glyph's rectangle or
spacing, or **Redraw from a TrueType font** (the font's own characters packed into its atlas). When they do not fit
at the line height, the atlas texture grows (its smaller side doubled until they fit, any size): the glyph rectangles
are fractions of the atlas, so the game draws them at the same pixel size. Untick **Let the atlas grow** to keep its
size (a height that does not fit is not taken); a paletted atlas always keeps its size.
The Sands of Time has no glyph spacing.

**CLI:**

```cli
ui <project> --fonts | --font KEY [--glyph C --rect ... --spacing ...]
    [--from-ttf F --size PX] [--keep-atlas-size] [--atlas OUT]
```

## Menu and HUD textures

The textures openjade's pages and the in-game interface draw, replaced from an image file (PNG, JPEG, BMP, GIF, TIFF,
TGA or DDS) at its own size in every room holding the texture, as Replace a texture writes it (your mod's copies too).
Tick **Resize to the texture's size** to keep the size it has, **Keep the palette** to keep a paletted texture's
palette.

```cli
ui <project> --textures | --texture KEY --with FILE [--keep-size] [--keep-palette]
```

## Save captions and Special Load names

- Save captions are menu text (SaveNames.Checkpoint.<n>: SoT 0-42, WW 0-53, T2T 0-47; WW Chapter.<n>).
  CLI: `ui --captions [--set N=TEXT | --revert N]`.
- Special Load names renamed or hidden as menu text "SpecialLoad.<label>" (`ui --special-load --name L=NEW | --hide L
  | --restore L`). This needs an openjade that reads those names.

## openjade menus (mod data for openjade)

The **openjade menus** tab writes `Mods/<game>/<mod>.json`, which openjade reads beside the game:

- a TrueType font for the menu, tutorial or subtitle role (when the player left that role at the game's font);
- loading-screen textures (in turn, or one per level);
- your own Special Load entries (a label and its world list);
- buttons on the main menu or Extras (start an entry, open a page, open a web link).

**CLI:**

```cli
menus <project> [--mod MOD] --list | --font ROLE FILE | --loading PNG [--world KEY]
    | --special-load L --world KEY | --menu-entry PAGE ACTION TARGET --label T
```

Play stages it; the `.jtmod` packs it. The Changes row's Revert takes it all out. This needs an openjade that reads
these files.

## Not mod data

The task's **Not mod data** tab (`ui --not-data`) lists what a mod cannot change here: SoT POPData.bf and T2T
POP3_54.MFT fonts, openjade's TrueType settings, menu pages, loading screens without textures,
HUD layout (GameInterface scripts: use the script editor), unlocks and story flags (see [Live link](live-link.md)).
