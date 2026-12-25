# How to cut a new release (TEMP — delete or fold into docs once stable)

Working recipe for publishing a GitHub release of HogsOfWarRecomp, as validated
for v0.1.0 on 2026-12-24. Paths are relative to the repo root
(`C:\RecompDev\hogs-of-war-psx-port`).

## Prerequisites

- Repo is clean and pushed; `VERSION` file bumped to the new version (e.g. `0.2.0`).
- `recomp-ui` submodule checked out and initialized (`git submodule update --init recomp-ui`).
- Vendored packagers are committed (since `ecdae6e`): `psxrecomp/tools/package_game_release.sh`
  (+ `package_title_release.py`, `runtime_hot_pgo.py`, `PERMISSIONS.md`,
  `runtime/licenses/TinyCC-LICENSE.txt`). If the vendored framework changes,
  re-copy these from `C:\RecompDev\psxrecomp\tools` and re-apply the conditional
  `stage-execution` patch (it must be skipped when the build publishes no
  `*.execution.json` sidecar — older framework pins never do).

## 1. Bump the version

Edit `VERSION` (only content, e.g. `0.2.0`). Nothing else needs the number —
the build takes the stamp from this file (or an explicit `-DPSX_GAME_VERSION`).

**Bump `VERSION` BEFORE configuring.** A sticky CMakeCache from a previous
version is what produced the "binary stamp=0" trap below.

## 2. Configure the build (release channel + version)

From **Git Bash (NOT PowerShell** — PowerShell passes the `-D` args through a
path that mangled `-DPSX_GAME_VERSION=0.1.0` into cache `0`):

```bash
CM="C:/Users/casta/.local/share/retcomm/toolchains/cmake-clang-v1/latest/bin"
"$CM/cmake.exe" -S . -B build -DPSX_RELEASE_CHANNEL=public -DPSX_GAME_VERSION=0.1.0  # <- put the version here
```

`PSX_RELEASE_CHANNEL` is unused by this vendored framework version (CMake
warns "Manually-specified variables were not used") but it MUST be set: the
packager reads it from `build/CMakeCache.txt` and refuses a dev build.

Verify before building:

```bash
grep "PSX_GAME_VERSION" build/CMakeCache.txt   # must say the new version, not a truncated "0"
```

## 3. Build

The channel/version define touches only the lobby-stamp source, so this is a
fast relink, not a full rebuild. Build the two runtime targets **sequentially**
(these post-build steps fight over `build/mods/bundled` if run in parallel):

```bash
"$CM/ninja.exe" -C build psx-runtime && "$CM/ninja.exe" -C build psx-runtime-pgxp
cat build/psx_game_version.txt    # must print the new version
```

## 4. Package

```bash
# Bash, from repo root:
export RELEASE_VERSION=<VERSION>            # e.g. 0.2.0
bash scripts/package_prebuilt_release.sh build windows-x64 build/overlay_toolchain
```

- 3rd arg: the overlay toolchain dir the build already staged (`build/overlay_toolchain`
  holds `psxrecomp-game.exe`, python, tcc). The default `build-recompiler` does not exist here.
- Requires `python`/`python3` on PATH in Git Bash.
- Output: `dist/hogsofwar-<VERSION>-windows-x64.zip` + stage dir next to it.
- It downloads pinned python + tcc archives on first use (cached under `dist/.dl-cache`).

Sanity-check the zip before uploading:

```bash
python -c "import zipfile; names=zipfile.ZipFile('dist/hogsofwar-<VERSION>-windows-x64.zip').namelist(); print(len(names)); print(names[:20])"
```

Expected flat layout: `Hogs_of_War_Recompiled.exe`, `bios/openbios.bin`,
`mods/`, `overlay_toolchain/`, `assets/`, `game.toml`, `licenses/`, `README.txt`,
`psx_game_version.txt`. NO sources, NO disc dumps, NO saves/settings
(the packager gates verify this; if it ever fails, trust the gate).

The packager also **strips the developer's `[game] disc = "..."` line from the
staged game.toml** (exact line, verified before and after): the repo game.toml
keeps the dev path for codegen, but the shipped config must not pin it — the
runtime's resolution order is game.toml disc → remembered `disc.cfg` → disc
picker, so a shipped path would be consulted first and never exist on a
player's machine. With it stripped, first launch prompts the player to select
their disc and remembers the choice in `disc.cfg`.

## 5. Publish

```bash
git tag -a v<VERSION>-m "v<VERSION> release"
git push origin v<VERSION>

sha256sum dist/hogsofwar-<VERSION>-windows-x64.zip   # print digest first
printf '%s  %s\n' "<DIGEST>" "hogsofwar-<VERSION>-windows-x64.zip" > dist/hogsofwar-<VERSION>-windows-x64.zip.sha256

gh release create v<VERSION> \
    --title "v<VERSION> — ..." \
    --notes "..."
gh release upload v<VERSION> dist/hogsofwar-<VERSION>-windows-x64.zip dist/hogsofwar-<VERSION>-windows-x64.zip.sha256
gh release edit v<VERSION> --notes "$(cat final-notes.md)"   # or set notes at create time
```

Note: `package_prebuilt_release.sh` does NOT write the `.sha256` sidecar
(that's only the heavier `package_title_release.py` flow) — make it yourself.

## Known traps (all hit at v0.1.0)

| Trap | Symptom | Fix |
| --- | --- | --- |
| Wrong branch name | `error: src refspec main does not match any` | Branch is `master`, not `main` |
| Unquoted exe name in wrapper | `error: unknown arg: of` | Fixed in `ecdae6e`; don't re-break `scripts/package_prebuilt_release.sh` |
| PowerShell `-D` args | Cache gets `PSX_GAME_VERSION=0`, packager: "binary stamp=0" | Run cmake via bash |
| Parallel ninja targets | `Error removing directory build/mods/bundled`, post-build fails | Build `psx-runtime` and `psx-runtime-pgxp` sequentially |
| Missing PERMISSIONS.md / TinyCC notice | `cp: cannot stat .../PERMISSIONS.md` | Vendored copies exist since `ecdae6e`; restore if framework re-vendored |
| Unconditional stage-execution | `invalid choice: 'stage-execution'` | Vendored `package_game_release.sh` skips it when no `*.execution.json` sidecar |
| Dev build (no channel) | `has no release channel (PSX_RELEASE_CHANNEL='')` | Set `-DPSX_RELEASE_CHANNEL=public` (see step 2) |

## Not in this artifact (deliberate)

- **Unsigned**: no `WINDOWS_SIGN_PFX` cert configured.
- **No PGO**: clang toolchain can't run the GNU selective-PGO path. The optimized
  build would need a mingw64 gcc toolchain + `psxrecomp/tools/package_title_release.py`
  (heavier: full rebuild, disc regeneration, in-build PGO training run).
- **No overlay shard cache**: compiled from the disc at package time; the static
  AOT shard is compiled into the exe and the shipped toolchain autocompiles
  the rest on the player's machine (that reason is passed verbatim to the packager).
- **No execution contract**: the vendored framework pin predates `*.execution.json`.

## 6. Linux build & package (validated for v0.1.0 linux-x64, 2026-12-25)

Produces `dist/hogsofwar-<VERSION>-linux-x64.zip` — x86_64 Linux binary
(glibc 2.35 floor from the Ubuntu 22.04 build environment), verified to boot
end-to-end from OpenBIOS into the game on a headless X display with the real
disc.

### 6a. Where to build: Docker Ubuntu 22.04

The local WSL distro (`Ubuntu-20.04` name, actually jammy) has a GCC stack
broken by a leftover toolchain PPA (every gcc-N-base package upgraded by PPA;
any `-dev` install collides) — do not repair it, use a container instead:

```bash
docker rm -f hogbuild
docker run -d --name hogbuild -v "C:\RecompDev\hogs-of-war-psx-port:/src:ro" ubuntu:22.04 sleep infinity
docker exec -e DEBIAN_FRONTEND=noninteractive hogbuild bash -c \
  'apt-get update -qq && apt-get install -y -qq build-essential ninja-build cmake zlib1g-dev ccache python3-tomli rsync dos2unix libx11-dev libxext-dev libxtst-dev libxfixes-dev libxrandr-dev libxi-dev libxkbcommon-dev libwayland-dev libegl1-mesa-dev libgl1-mesa-dev libxss-dev libxcursor-dev'
```

Copy the pruned tree into the container filesystem (never build on the mount —
drvfs is slow and the Windows tree carries GB of artifacts):

```bash
docker exec hogbuild bash -c 'rsync -a --exclude build/ --exclude build-wsdiag/ \
  --exclude .git/ --exclude .cache/ --exclude dist/ --exclude saves/ --exclude .claude/ \
  --exclude "psx_freeze_dump*" --exclude psx_cps_exit_trace.json \
  --exclude psx_last_run_report.json --exclude psx_freeze_heartbeat.json \
  /src/ /work/ && cd /work && find . -type f \( -name "*.sh" -o -name "*.py" \
  -o -name "*.cmake" -o -name CMakeLists.txt -o -name "*.toml" \) \
  ! -path "./build*" -exec dos2unix -q {} \;'
```

**dos2unix is mandatory**: the working tree has CRLF line endings, and
`package_game_release.sh` dies with `set: pipefail: invalid option name` under
Linux bash without it.

### 6b. Build (recompiler binary + game runtimes)

SDL3 fails configure without X11/Wayland dev headers (installed above; expect
another missing-X dep to surface — currently XTEST needs `libxtst-dev`).

```bash
# 0.1.0 is this artifact's version — must match the released binary stamp
docker exec hogbuild bash -c 'cmake -S /work -B /work/build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DPSX_RELEASE_CHANNEL=public -DPSX_GAME_VERSION=0.1.0 \
  && grep PSX_GAME_VERSION /work/build/CMakeCache.txt'
docker exec hogbuild bash -c 'ninja -C /work/build psx-runtime'                                  # 532 targets, ~15 min at 8 cores
docker exec hogbuild bash -c 'ninja -C /work/psxrecomp/recompiler -B /work/psxrecomp/recompiler/build-linux psxrecomp-game'  # see note A
```

**Note A**: there is **no `psx-runtime-pgxp` target on Linux** (the Windows
configure had `PSX_PGXP_VARIANT=ON`). Not needed: the v0.1.0 Windows zip ships
only the base exe. For the recompiler binary:
`cmake -S /work/psxrecomp/recompiler -B /work/psxrecomp/recompiler/build-linux -G Ninja -DCMAKE_BUILD_TYPE=Release && ninja -C /work/psxrecomp/recompiler/build-linux psxrecomp-game`.

Stage it where the packager looks:
`mkdir -p /work/build/overlay_toolchain && cp /work/psxrecomp/recompiler/build-linux/psxrecomp-game /work/build/overlay_toolchain/`

### 6c. Overlay shard cache (Steam Deck: the only native-coverage source)

The Deck ships NO C compiler and the runtime probes `gcc`/`cc`/`clang` on PATH
(`autocompile.c`); there is no pinned tcc for Linux in the framework. The cache
must therefore ship precompiled shards.

Capture reality (all from 2026-12-24): the repo's `build/overlay_captures.json`
holds ONE region. The richer source is `build-wsdiag/overlay_captures.json`
+ `.d` history (Nov 17 wsdiag session — 29 entries, 9 regions). Merging both
and building offline recovered **13 f0 shards of the 24 the dev-session Windows
cache holds** — the rest (`00019000`, `0005D000`, `0005E000*`, `00061000*`,
`000F8000*`, `000FA000*`) came from in-session captures that never persisted
anywhere. On the Deck those regions run interpreted; on gcc'd Linux they
autocompile. (Framework-wide fix, unshipped: persist the capture store after
every autocompile session.)

```bash
docker cp "C:\RecompDev\hogs-of-war-psx-port\build\overlay_captures.json"        hogbuild:/work/build/
docker cp "C:\RecompDev\hogs-of-war-psx-port\build\overlay_captures.json.d"      hogbuild:/work/build/
docker cp "C:\RecompDev\hogs-of-war-psx-port\build-wsdiag\overlay_captures.json" hogbuild:/work/wsdiag_captures.json
docker cp "C:\RecompDev\hogs-of-war-psx-port\build-wsdiag\overlay_captures.json.d" hogbuild:/work/wsdiag_captures.d
# merge the two stores (python heredoc concat + sha1 dedup), then, both flavors:
docker exec hogbuild bash -c 'cd /work && for fl in 0 2; do python3 psxrecomp/tools/compile_overlays.py \
  --captures build/overlay_captures_merged.json --game-toml game.toml \
  --recompiler build/overlay_toolchain/psxrecomp-game --runtime-include psxrecomp/runtime/include \
  --out-dir build/cache --flavor $fl; done'
# then DROP the untested BIOS-region shard the older store carries
#   (the Windows cache has no 00000000 shard; never shipped one):
#   rm -f /work/build/cache/SLES-01041/gcc/linux-x64/*_f*/00000000*
```

The merge dedup and removal are manual — keep them (see the 2026-12-25 release
log in git history for the exact heredoc). The packager stages only the f0 tag
("the runtime ignores other namespaces" — f2 shards are refused at packaging);
f2 was compiled anyway as a dev fallback.

### 6d. Package from the container

```bash
docker exec hogbuild bash -c 'cd /work && RELEASE_VERSION=0.1.0 \
  PSX_OVERLAY_CACHE_ROOT=/work/build/cache \
  bash scripts/package_prebuilt_release.sh build linux-x64 build/overlay_toolchain'
```

Output: `/work/dist/hogsofwar-<VERSION>-linux-x64.zip` +
`dist/stage-game-linux-x64/`. It downloads the pinned linux CPython for
`overlay_toolchain/` (~21 MB, cached in `dist/.dl-cache`). Copy out with
`docker cp hogbuild:/work/dist/hogsofwar-<VERSION>-linux-x64.zip dist\` and
write the `.sha256` sidecar yourself — same format as the Windows one
(`hash lowercase + filename`).

### 6e. Verify before upload (validated 2026-12-25)

- Zip listing: `Hogs_of_War_Recompiled` at root with **0755** (the stager's
  zip writer sets `create_system=3` + external_attr from st_mode — preserved);
  no `.c` outside `overlay_toolchain/`; no disc/memory-card files; no dev
  disc path in `game.toml` (packager strips and verifies).
- `ldd`: no unexpected "not found" beyond standard system libs.
- Boot test (Xvfb in the container needs the disc copied in):
  `DISPLAY=:99 timeout 100 ./Hogs_of_War_Recompiled --no-launcher --disc "/disc/<disc>.cue"`.
  Expected: `bios_backend=LLE`, `disc region PAL (serial SLES-01041)`, mods
  active, no crash until the timeout. The GUI launcher also works on a real
  display; on Linux there is NO graphical disc dialog at all (framework
  `pick_runtime_file` is Win32-only) — hence `LINUX_STEAMDECK.txt` in the zip
  telling players to pass `--disc` once (remembered via `disc.cfg`) and to set
  Steam launch options on the Deck.

### Known traps (Linux)

| Trap | Symptom | Fix |
| --- | --- | --- |
| CRLF in scripts | `set: pipefail: invalid option name` | dos2unix the copied tree (6a) |
| SDL3 configure | X11/Wayland dependency errors | install dev headers; add missing ones as they surface |
| WSL distro GCC | any `-dev` install collides on `gcc-N-base` | don't fix the distro; build in Docker (6a) |
| Missing shards vs Windows cache | Deck runs those regions interpreted | expected (6c); framework fix pending |
| BIOS-region shard in merged store | `00000000_*.so` untested | remove before packaging (6c) |
| python 3.10 staging | `LinkOutsideDestinationError` on pinned CPython terminfo symlink | fixed in vendored `release_stage.py` (`_extract_tar_top_level` falls back to `filter='tar'` after sha256 verify); re-apply if re-vendoring |
| No pgxp target | `ninja: unknown target 'psx-runtime-pgxp'` | expected on Linux; ship base exe only |
