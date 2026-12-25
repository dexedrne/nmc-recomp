# KH2 iOS Port (mod friendly)

Kingdom Hearts II Final Mix, running natively on iPhone, macOS and Linux. The PC executable is recompiled to C, all 38,242 functions of it, so there is no emulator and no Windows. Roxas May Cry is built in, and you can play with the look of Roxas, Xion or Axel.

This is the source, for people who want to build it or learn from it. There is no app to download, and nothing from the game or the mod is in here. If you just want to play on your PC, get [Roxas May Cry](https://github.com/dexedrne/roxas-may-cry).

## Where it stands

- **iPhone**: playable with a controller at 60 fps, with sound, in landscape and portrait.
- **macOS, Apple Silicon**: draws on the GPU through Metal at 60 fps, the story route plays.
- **Linux x86-64**: boots and plays headless. This is where the tests run.
- **The mod**: all three of its DLLs are ported, with the four difficulties.
- **In progress**: Roxas in the story scenes, Xion at save points, turning the phone while you play.

All switches, numbers and changes are in [docs/STATUS.md](docs/STATUS.md).

## How it works

1. **Lift.** `tools/khlift` turns every function of the executable into C. The result is made from your own copy and never committed.
2. **Runtime.** `runtime/win64/` stands in for Windows: memory, threads, files, Direct3D 12 (to Vulkan or Metal), sound and input.
3. **The mod.** A static build cannot be patched while it runs, so every hook, patch and script call of the mod is ported.
4. **Checks.** A self-check inside the program, and play routes that follow the game's own state.

## Building

This is not a one-click build. The game's own bytes are left out of the sources, and the first step puts them back from your PC executable, your extracted mod and your English PC data. It checks every piece and stops at another version:

```sh
python3 tools/publish/prepare_sources.py ../nmc-private --exe "$KH_EXE" --mod "$NMC_MOD" --data "$KH_DATA"
```

After that you need a Linux workspace with the lifted code, and a Mac with Xcode for the iPhone: [build notes](docs/STATUS.md#building), [iPhone plan](docs/APPLE-PLAN.md).

Working on KH2 with OpenKH or Unity? The [collaborator page](docs/FOR-COLLABORATORS.md) lists the format notes, [how the combat works](docs/mod/MECHANICS.md) and small Python tools that run on their own.

Personal use only.

More Kingdom Hearts mods and tools: [vyvanse.beer/kh-mods](https://vyvanse.beer/kh-mods/)
