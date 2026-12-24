# Hogs of War Recompiled

<!-- retcomm-readme-metrics -->
[![GitHub downloads (all assets, all releases)](https://img.shields.io/github/downloads/castanhojfc/HogsOfWarRecomp/total)](https://github.com/castanhojfc/HogsOfWarRecomp/releases)
[![GitHub downloads (latest release)](https://img.shields.io/github/downloads/castanhojfc/HogsOfWarRecomp/latest/total)](https://github.com/castanhojfc/HogsOfWarRecomp/releases/latest)
[![GitHub release](https://img.shields.io/github/v/release/castanhojfc/HogsOfWarRecomp)](https://github.com/castanhojfc/HogsOfWarRecomp/releases/latest)
<!-- /retcomm-readme-metrics -->

A native PC version of **Hogs of War** (European release, Infogrames, 2000)
for the PlayStation, built by static recompilation: the game's MIPS code is
translated to C and compiled into a Windows program that runs against a
hardware-accurate runtime, without an emulator.

Adapted from [Nero2611/FrontschweineRecomp](https://github.com/Nero2611/FrontschweineRecomp),
the German-release port. The European disc uses the same boot EXE
(SLES-01041 as `SLES_010.41`), so the game code and every hook address match
the German build; the disc data differs, and `generate` verifies every digest
against the European dump.

The game plays from start to finish. On top of the original it comes with
these enhancements:

| Enhancement | Default | Effect |
|---|---|---|
| CPU Overclock | On, 200 % | Removes the slowdowns of the original hardware |
| Widescreen | On, 16:9 | Wider view in battles, HUD kept at its 4:3 layout |
| CD Audio Smoothing | On, 100 ms | Fades instead of clicks when CD audio stalls |
| Instant Loading | On | Loads game files from an extracted copy of the disc, without waiting for the emulated drive |
| Fast Enemy AI | On | Runs the AI's terrain line checks natively, so the picture no longer freezes while the enemy thinks |
| 60 Hz Mode (P/N Selector) | On | Plays like the classic PAL/NTSC selector patch: 60 Hz, battles at 30 instead of 25 fps, everything 20 % faster |

Each one is a mod you can switch on, off or adjust in the launcher's **Mods**
page; widescreen also offers 21:9.

Instant Loading takes over the game's own file loader: each data file is
copied into memory at once from `extracted/` next to the program, which is
filled from your disc the first time a file is needed. Speech, music and
cutscenes keep streaming from the emulated drive with their original timing.
The framework's generic CD Speed and Fast Loading mods are therefore not
shipped with this game.

Built on [psxrecomp](https://github.com/RetroPortingToolKit/psxrecomp), via
the fork [Nero2611/psxrecomp](https://github.com/Nero2611/psxrecomp) (branch
`frontschweine`). The framework is **vendored** into `psxrecomp/` in this
repository (see [Framework versions](#framework-versions)) — no framework
clone is needed — together with
[recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui), which stays a
git submodule.

<!-- retcomm-readme-launcher -->
## Retro Launcher

You can run this title **standalone** (download the release zip, point it at
your disc, play), or manage installs, updates, and disc/BIOS wiring with
**[Retro Launcher](https://github.com/RetroPortingToolKit/Retro-Launcher)** —
the Retro Compilation Manager hub for self-compiling recomps.

[Downloads](https://github.com/RetroPortingToolKit/Retro-Launcher/releases) ·
[Full README & features](https://github.com/RetroPortingToolKit/Retro-Launcher#readme)
<!-- /retcomm-readme-launcher -->

## You need

- **Your own copy of the game**: the European PAL release, serial SLES-01041,
  as a CUE file with its three BIN tracks. The build checks the data track
  against known checksums; other releases are not supported.
- Windows 10 or 11 (x64)
- [Git](https://git-scm.com/) and [Python](https://www.python.org/) 3.11 or
  newer

The compiler toolchain (clang, CMake, Ninja) is downloaded automatically on
the first build. No PlayStation BIOS is needed: the open-source OpenBIOS
bundled with psxrecomp is used.

## Build

```bash
git clone --recursive https://github.com/castanhojfc/HogsOfWarRecomp.git
cd HogsOfWarRecomp
python psxrecomp/psxrecomp_cli.py generate --project-root . --disc "path/to/Hogs of War (Europe).cue"
python psxrecomp/psxrecomp_cli.py rebuild --project-root . --build-dir build
```

`generate` verifies your disc, prepares a working copy of it in `disc/` and
translates the game code; `rebuild` compiles the program. Pass `--disc` again
if the rebuild warns it can't find the disc for its profile-guided training
runs (or use `--no-pgo` to skip them). Then run the game:

```powershell
.\build\Hogs_of_War_Recompiled.exe
```

The battle modules the game unpacks at runtime are compiled ahead of time by
`generate`, from your disc (`aot/overlays.json`). Other code the game loads at
runtime is translated in the background the first time it runs and cached in
`build/cache/`.

**If `rebuild` warns** `overlay toolchain staging failed; overlays will run
interpreted`, the Tiny C Compiler archive could not be downloaded from
`download.savannah.gnu.org` or its mirrors. Fetch `tcc-0.9.27-win64-bin.zip`
from any GNU mirror (for example
[mirror.netcologne.de](https://mirror.netcologne.de/savannah/tinycc/)), place
it in `.cache/overlay-toolchain/` and run `rebuild` again. Its checksum is
verified against the pinned value, so any mirror is safe.

## Hotkeys

While playing (game window focused). All modifier combos work with a
single-sided modifier.

| Key | Action |
|---|---|
| `Alt+Enter` or `Ctrl+F` | Fullscreen ⇄ windowed |
| `Tab` (hold) | Turbo / fast-forward |
| `F9` | Turbo toggle (latches until pressed again) |
| `F` | Performance display |
| `F6` | Scanlines on/off |
| `F7` | Save-state slot menu — `←`/`→`/`↑`/`↓` pick a slot, `Enter` loads, `Shift+Enter` saves, `Esc` closes |
| `F8` | Rewind filmstrip (enable **Rewind** in the launcher's Settings first) |
| `Keypad +` / `Keypad -` | Volume ±5 % |

Not wired on this title's PSX host (deliberate profile choice): the
universal catalog's `Ctrl+R` (*Reset*) and a mid-game `Ctrl+L`
(*re-open launcher*) — the launcher appears at every program start
instead. There is also no in-game renderer switch: pick the renderer
(`opengl` / `software` / `vulkan`) in the launcher's Display card.

Keyboard → DualShock mapping defaults (Player 1): arrows = d-pad,
`A` = triangle, `S` = circle, `X` = cross, `Z` = square, `W`/`R` = R1/R2,
`Q`/`E` = L1/L2, `T`/`Y` = L3/R3, `Return` = Start, `Right Shift` =
Select. The launcher's **Controls** page edits these live (writes
`keybinds.ini` next to the exe).

Any hotkey can be rebound by hand in `config.ini` next to the exe:

```ini
[KeyMap]
Fullscreen = F10, Alt+Return, Ctrl+F
TurboToggle = F9
```

Values are SDL key names (see `keybinds.ini`'s header for the common
ones), comma-separated multi-binds are allowed, and modifiers use the
`Ctrl+`/`Alt+`/`Shift+` prefixes. An explicit row replaces the default
for that action. Restart the game after editing.

## Development quick start

```bash
git submodule update --init recomp-ui
python psxrecomp/psxrecomp_cli.py generate \
  --config game.toml --project-root . --disc disc/<your>.cue
git add generated && git commit -m "Regenerate game C"
python psxrecomp/psxrecomp_cli.py rebuild \
  --config game.toml --project-root . --build-dir build-release --no-pgo
```

`generated/` (the recompiled game C) **is committed**: releases ship the
compiled game, built by CI from that tree. Regenerate and commit it whenever
seeds or the vendored framework change.

Official optimized Windows/Linux releases use the shared builder
(`scripts/package_release.sh --channel public`); see
`psxrecomp/docs/RELEASING_A_TITLE.md`.

## Symbols

Progressive map: `symbols.toml` → `python3 tools/sync_symbols.py` →
`psx_symbols.h` (`PSX_FN_*`). See `psxrecomp/docs/SYMBOLS.md`.

## Framework versions

The recompiler and runtime framework is **vendored in `psxrecomp/`**, so the
project builds from this repository alone. `psxrecomp/` was taken from
[Nero2611/psxrecomp](https://github.com/Nero2611/psxrecomp), branch
`frontschweine`, commit `e23b15f` (its current tip), with its nested libraries
flattened in (`lib/recomp-net` @ `ee93f6d`, `lib/retcomm-rbengine` @
`953b272`, both upstream `main`) and one local fix applied on top:
`runtime/src/host_keymap.c` matches single-sided modifier keys correctly
(SDL reports `KMOD_LCTRL`, not the composite `KMOD_CTRL` mask the match
compared against).

`recomp-ui` remains a git submodule (currently `298a4c5`, upstream master)
and its gitlink is authoritative — do not float it on `master` in release
CI. To update the vendored framework or its libraries, re-copy from upstream
and regenerate; to update `recomp-ui`, bump the submodule deliberately.

## Legal

You must own the original game. Disc images under `disc/` are gitignored and
must never be committed. Retail BIOS dumps are not redistributed and no C
derived from one may be committed; releases run on the bundled OpenBIOS.
This repository contains no game data: no disc image, no executable code and
no assets of the original game, and no PlayStation BIOS. The translated code
is produced locally from your own disc and never leaves your machine.

*Hogs of War* and *Frontschweine* are trademarks of their respective owners;
PlayStation is a trademark of Sony Interactive Entertainment. This is an
unofficial, non-commercial fan project and is not affiliated with or endorsed
by any of them. The psxrecomp framework is licensed separately under
PolyForm Noncommercial 1.0.0 by its author.

## Credits

- [psxrecomp](https://github.com/RetroPortingToolKit/psxrecomp) by Matthew
  Stanley and the RetroPortingToolKit team, PolyForm Noncommercial 1.0.0
- [recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui), the launcher
- [Nero2611/psxrecomp](https://github.com/Nero2611/psxrecomp), the
  `frontschweine` fork vendored into `psxrecomp/`
- [Nero2611/FrontschweineRecomp](https://github.com/Nero2611/FrontschweineRecomp),
  the German-release port whose game analysis and enhancements this project
  adapts for the European disc

## Disclaimer

This project is under active development. Features described here can change
without notice, parts may be incomplete or broken from time to time, and
nothing is guaranteed stable yet. Save often.
