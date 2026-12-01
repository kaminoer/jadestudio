# Scripts and behaviours

An object's **behaviour** (its AI model) is its scripts, its function tables and its variables. Objects of the same
behaviour share the scripts; each has its own variable values.

## The script editor

Open a script from the Assets panel or the Inspector's Behaviour section. It compiles as you type (errors on their
line), completes names, shows signatures and hovers, goes to a definition, finds references, and has a Snippets strip.
When the game logs a script fault after Play, the Problems panel's **Open script at the fault** opens it at the line.

Scripts your mod adds (a cloned behaviour's scripts, a new script file) work like the game's: they compile the same
way; **References** and **Definition** find the
game's scripts and the mod's (its edited copies, its new scripts and functions), on the lines of the text you saved;
**Changes vs game** shows a script the game does not have as all new lines.

**CLI:**

```cli
# compiles every changed script as the cook will (the mod's new scripts too)
check <project> [--mod MOD]
script <project> [--mod MOD] --list   # lists the scripts the mod adds or edits
script ... --show KEY   # prints a script's text
# every use of a script function (Name, Name$62A0), a variable (vars.name) or an object,
# as the References tab finds them
script ... --references NAME

# the script editor's Behaviour... menu: New function..., New script file in this
# behaviour..., Clone this behaviour... (one undo step each)
script <project> --behaviour MODEL --new-function NAME [--returns int]
    [--params float,object]
script ... --new-file [--file TEXT.txt]
script ... --clone --objects ROOM:KEY,...
```

A behaviour opened from the Assets panel or the Inspector opens its first script; a behaviour's scripts are named "..., script
2 of 5" (the Inspector's **Uses** lists them). **Open as data** shows the stored list.

**Declaring what a script uses.** **Behaviour... > Declare what this script uses...** lists every `vars.NAME` the
behaviour does not have and every function the text defines without an id, with a type (marked ? when it is a guess
from how the text uses it) and a start value, and makes them all in one undo step; the functions' ids are then put
into the text. A type is said in the text with a line of its own: `// @new float dpHome = 2.5` (int, float, bool,
vec3, object; "saved" and "rewind" after the value).

```cli
script <project> --behaviour MODEL --declare --file TEXT.txt [--out TEXT.txt] [--dry-run]
```

**Save** writes the script's text into the mod. The text is compiled onto every copy it is written to (a script that
several rooms hold has a copy in each); one that does not compile stops the save with the compiler's line. When
several rooms hold the script, Save asks where: **Everywhere** keeps one text in every room, **This level** or **This
room** writes only those copies. One undo step.

```cli
# the same Save
script <project> [--mod MOD] --set-text KEY --file TEXT.txt [--room ROOM] [--dry-run]
```

It writes the whole text of script KEY from the file (as `--show KEY` prints it; the header lines are brought up to date as Save
does), every room's copy, or only `--room ROOM`'s.

**Calling another behaviour's functions.** A script can call a function of another object's behaviour
(`arg0.NewFunction$6148()`), but the game binds such a call only when the calling behaviour lists the other behaviour's
function table: the game's own scripts do so (The Two Thrones' Actors_Manager lists the Sand Prince's table). A function
the mod adds to a behaviour goes into that behaviour's own table, so Save (and `script --set-text`) adds that table to
the list of every behaviour running the script, in every room holding it (the table copied into a room that lacks it).
A call to a function that no table registers stops the save. `check` and the Level check list
such a call as **unbound calls** (an error: in game the call does nothing); the Level check's **Fix** (`level <project>
--level L --check --fix --fix-kind "unbound calls"`) adds the tables.

## Variables

The variables editor shows a behaviour's defaults and each object's own values; bulk edits over several objects; **Add
variable...** (appended, so old offsets stay valid). **Tweak a character's stats** (task) is the quick way. **Apply to
every copy** (Bulk edit) changes one plain number in the behaviour's starting value and every placed object's own
value at once (one undo step). A variable that is a place (three numbers) has **Pick** and a switch that shows it as a
point in the level view, to be dragged there; the same in **Tweak a character's stats**. Variables the mod added show
and set by the names given to them, like the game's.

```cli
# every pair, one undo step
variables <project> --room R --objects K,... --list | --set NAME=VALUE [NAME=VALUE...]
# Add variable; an object's own value with --room R --objects KEY
variables <project> --behaviour MODEL --add NAME --type int|float|bool|vec3|object
    [--default V]
# Apply to every copy
variables <project> --behaviour MODEL --every-copy NAME --times X | --plus X | --to X
    [--behaviour-only | --objects-only]
```

## Level scripts

**Level setup > Level scripts**: a script of the mod's own that runs every frame from the level's load, wherever the
Prince is (a script zone with a behaviour of its own and a new script file). Give it a name, a room and a point (typed
or **Pick**ed in the level view), write the script in the code editor and **Make the level script** (one undo step).
The mod's level scripts are listed: **Edit** loads one's script (Write the new script), **Remove** takes it out of its
room.

```cli
level-script <project> --room ROOM --at X,Y,Z --name NAME --file SCRIPT.txt
level-script ... --edit NAME --file
level-script ... --list [--show NAME]
level-script ... --remove NAME
```

## Event rules: when ... do ..., without code

**Mod > Create new > Event rules** (beside the level view) makes a level script from choices:

- **When:** the level starts (after some seconds), the Prince comes near a point or an object, a spawner's enemies are
  beaten, or the health of an enemy (or of a spawner's enemies) falls under a percentage.
- **Do**, one after the other, each after its seconds: send an event to an object (110 starts it, 111 stops it), bring
  enemies of a spawner (WW, T2T), give a spawner's enemies more health, play a sound (chosen by name), move the Prince.
- **Only once**, or each time again.

Points and distances are dragged in the view, objects picked with the eyedropper. The mod's rules are listed: Edit,
Remove. One undo step each.

```cli
rule <project> --name NAME --room ROOM --at X,Y,Z --when WHEN --do ACTION...
rule ... --list
rule ... --remove NAME
```

## Your own behaviour

- **Clone this behaviour...** (the script editor's Behaviour... menu; `script --clone`): a copy of everything the
  behaviour owns alone, new keys, every function id renumbered, its calls rewritten. Copy into level and Duplicate
  offer "Clone behaviour" too.
- **Run another behaviour...** (Inspector's Behaviour section, or the script editor): point an object at another
  behaviour of the same room (`rebind <project> --room R --object KEY --behaviour MODEL`; `run-behaviour` is the same
  command).
- **New function...**, **New script file in this behaviour...** (the script editor's Behaviour... menu).
- **Create > Scripts & behaviours > Behaviour / Variable / Script function / Script file.**

## Add a behaviour (task)

Wires the game's own pieces with no new script, or adds a small script to a tutorial-trigger zone:

- "Wire" templates: a lever or plate opens a door, an area starts a spawner, go to a zone (WW / SoT ChangeMap), a
  checkpoint here, a timed trap.
- "Script" templates: a zone goes to a zone, opens a door, starts enemies or runs a trap.

A template that cannot wire what you picked tells you why.

```cli
behaviour <project> --list | --template ID --set FIELD=VALUE... [--dry-run]
```

Trigger zones also have the actions arm-kill-zone / disarm-kill-zone.

## Behaviours of another game

Prefabs > Other games > **Behaviours** (`import-behaviour <project> --from GAME --list ROOM | --source ROOM:OBJ
--to ROOM:OBJ,...`): a behaviour's model, variables, scripts and tables carried onto objects of this game. It carries
when this game has a counterpart for everything it calls; what has none is listed. Calls into other behaviours'
functions never carry.
