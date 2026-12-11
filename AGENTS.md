# RedCat Spookkasteel for Nintendo DS

This standalone Nintendo DS port converts the classic project's five levels and assets into NitroFS data, then builds a C game and DS cartridge image with BlocksDS. The DS runs its own rendering, collision, actors and sound, and its script VM executes the compiled level scripts. [README.md](README.md) documents controls, RAM and polygon limits, gameplay differences and emulator observations. The [Spookkasteel port index](https://github.com/NostalgiaRealm/RedCat-Spookkasteel/blob/main/docs/ports.md) identifies the other ports.

| Work area | Files |
| --- | --- |
| Game loop, player and progression | [source/main.c](source/main.c), [source/player.c](source/player.c), [source/gameplay.c](source/gameplay.c), [source/game.h](source/game.h). `source/save.c` handles saves on writable FAT storage. |
| World geometry, script, rendering and audio | [source/level.c](source/level.c), [source/script.c](source/script.c), [source/render.c](source/render.c) and [source/audio.c](source/audio.c). |
| Asset conversion | [tools/convert_level.py](tools/convert_level.py) reads the sibling `../RCSPOOK_NEW` and uses `convert_game.py` for gameplay data. [tools/convert_assets.py](tools/convert_assets.py) prepares sound and HUD art. Both write `nitrofiles/` for the ROM. |
| Build and checks | [env.sh](env.sh) selects the Wonderful toolchain and BlocksDS SDK. [Makefile](Makefile) builds the ARM game. `build/` contains intermediates and `redcat_ds.nds` is the game image. [CHANGELOG.md](CHANGELOG.md) distinguishes compiled and exercised features. |

## Build and exercise

Run from this project, with BlocksDS under `/opt/wonderful` as used by the project, Python 3, NumPy and Pillow. Use the existing classic checkout as the read-only conversion input.

```sh
. ./env.sh
python3 tools/convert_level.py
python3 tools/convert_assets.py
make BENCH=0
```

When changing the `BENCH` value, refresh the C file timestamps with `touch source/*.c` before rebuilding, as the Makefile does not track the flag. `BENCH=1` runs the performance tour, `BENCH=2` stresses script execution, and `BENCH=3` supports the fixed poses in [test/pose-test.sh](test/pose-test.sh). [test/run-melonds.sh](test/run-melonds.sh) documents the local emulator setup. Saving requires FAT access, via a flash card or melonDS DLDI. The published figures are emulator results from before some later changes. Record the tested ROM, configuration and scenario when updating them. Keep this guide in sync with paths and tooling.
