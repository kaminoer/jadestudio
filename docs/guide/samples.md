# Sample mods

Five PowerShell scripts in the `samples` folder build each tutorial's mod with `jadestudio-cli`, step by step,
and print what each step did. Read them next to the tutorials: each step names its Studio menu path.

| Script | Tutorial | Mod it makes |
|---|---|---|
| `samples/tutorial-a-texture-sound.ps1` | [a: a texture and a sound](tutorials/a-texture-and-sound.md) | sample_texture_sound |
| `samples/tutorial-b-zone.ps1` | [b: a new zone](tutorials/b-new-zone.md) | sample_zone (zone SampleZone) |
| `samples/tutorial-c-cutscene.ps1` | [c: a cutscene](tutorials/c-cutscene.md) | sample_cutscene (zone SampleCut) |
| `samples/tutorial-d-boss-arena.ps1` | [d: a boss arena](tutorials/d-boss-arena.md) | sample_boss (zone SampleArena) |
| `samples/tutorial-e-other-game-character.ps1` | [e: a character of another game](tutorials/e-character-from-another-game.md) | sample_guest (zone SampleGuest) |
| `samples/SampleLib.ps1` | the shared helpers | - |

## Run one

Work on a **copy** of an unpacked game:

```
robocopy "D:\Jade Studio\WW" "D:\Jade Studio\WW-try" /MIR
powershell -File samples\tutorial-b-zone.ps1 -Project "D:\Jade Studio\WW-try"
powershell -File samples\tutorial-e-other-game-character.ps1 -Project "D:\Jade Studio\WW-try" -Source "D:\Jade Studio\T2T"
```

Options: `-Mod NAME`, `-Cli PATH` (the `jadestudio-cli.exe` to run); tutorial a takes `-TextureKey`, `-Bank`,
`-Event`; b `-Family`; c `-Line`,
`-Then`, `-Actor`; d `-Boss`; e `-Character`. Then open the copy in the Studio: the mods are there, each step one row
in the Changes panel, and Play starts them.

Each step ends as **done**, **refused** (not possible on this game; the script goes on), **failed**, **problems** (it
ran, a check listed problems) or **skipped** (nothing to do on this game).
