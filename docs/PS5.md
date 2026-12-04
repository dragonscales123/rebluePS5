# re:Blue on the PS5 (homebrew)

This branch builds re:Blue as a homebrew title for a jailbroken PS5. It
renders through plume's Vulkan backend on RADV, which is linked into the
title, and runs on the ReXGlue SDK's PS5 port
(github.com/dragonscales123/rexglue-sdk-PS5, branch `ps5-port-1.4.0`).

Status (1.004.004 on re:Blue v1.4.0, ReXGlue SDK 0.13): boots, migrates 1.3.x
settings, plays with graphics, music, voices and DualSense input; field,
dungeons, the world map, battles, cutscenes, saving and loading, the new
achievements and mod menus, and Exit back to the system tested on Disc 1.
Discs 2 and 3 are untested.

You need your own copy of Blue Dragon. Nothing from the game is in this
repository, and nothing derived from it should be published.

## What you need

- Ubuntu 24.04 (WSL works; keep the work tree in the Linux filesystem, not
  under `/mnt/c`).
- clang/lld 20. clang 18 cannot build the SDK (`std::expected`).
- mihawk-99's PS5 toolchain at these commits:

  | Repository | Commit |
  | --- | --- |
  | PS5_PayloadSDK | `b5efad5` |
  | PS5_Vulkan | `252bf91` (with its RADV release archive built) |
  | PS5_VulkanTemplate | `91179df7` |
  | PS5_Mesa | `47e9eb61ee7` |

  PS5_VulkanTemplate's `ps5/tools/bootstrap.sh` builds the payload SDK and
  RADV. Building Mesa's host kernel compiler needs LLVM 18's SPIR-V
  translator, so `llvm-config-20` must not be found while `mesa_clc`
  configures.
- The checkouts side by side:

  ```
  work/
    reblue/              this repository, branch ps5-port
    rexglue-sdk-PS5/     dragonscales123/rexglue-sdk-PS5, branch ps5-port-1.4.0
    PS5_VulkanTemplate/
    PS5_Vulkan/
  ```

  Initialise the submodules in both repositories
  (`git submodule update --init --recursive`). `ps5/build.sh` applies the PS5
  patches for SDL and FFmpeg (in the SDK's `tools/patches/`) and plume
  (`ps5/patches/`) the first time it runs.

## Game files

Put these from your own Disc 1 into `assets/` (ignored by git):

- `default.xex` from the disc root.
- The 152 shaders (`*.vso`, `*.pso`) from `pack/!necessity.ipk`
  (`bd_system\fx\`). IPK1 records are zlib streams.

## Build

```
ps5/build.sh
```

Options: `--sdk`, `--vulkan`, `--rexsdk`, `--title-id` (default `PPSA99213`).
The script builds the SDK's code generator and XenosRecomp for the host,
compiles the game shaders to SPIR-V, generates and compiles the recompiled
code, and links the title with `ps5/link-title.sh`. The first build takes a
long time (about 110 MB of generated C++).

`REBLUE_PS5_DEBUG_HEAP=ON ps5/build.sh` builds a checking allocator
(`src/platform/ps5_debug_heap.cpp`: guard bytes, a quarantine and a checker
thread) for chasing heap damage. Switching it rebuilds one file.

The result is `out/build/ps5/dist/PPSA99213/`: `eboot.bin`, `sce_sys/`,
`sce_module/` and `.reblue_install`.

The dashboard icon (`ps5/sce_sys/icon0.png`) is TheDigitalArtist's dragon
emblem from Pixabay (Pixabay Content License). To use your own, put a 512x512 PNG at
`ps5/sce_sys/icon0.local.png`. Git ignores it and the build uses it in
place of the placeholder.

## Version numbers

Each release is numbered `1.MMM.BBB`: re:Blue's major version, its minor
version (three digits; from `project()` in `CMakeLists.txt`, now 1.4) and the
PS5 build number from `ps5/build-number.txt` (three digits). Build 3 on re:Blue
1.4 is `1.004.003`; the earlier releases v1.3.1-ps5-r1 and -r2 count as builds
1 and 2, and a merge of a later re:Blue (1.5) would give `1.005.<build>`.
re:Blue's patch number is left out, so the build number alone keeps every
release higher than the last.

The title link writes it into `param.json` as `contentVersion` (`01.004.003`),
and the log has a `PS5 version:` line. GitHub releases are tagged `v1.004.003`.

For every build that goes out, bump `ps5/build-number.txt` **and** set the same
number as `contentVersion` in `ps5/sce_sys/param.json`, in the same commit. The
console compares `contentVersion` to find updates, and the ProsperoStore
catalog reads it from that committed file at the release tag (not from the
zip), so a template left at `01.000.000` hides the update from consoles. The
build stops when the two disagree. RecompStore follows the GitHub releases
themselves.

## Install

1. Copy the title folder to `/data/homebrew/PPSA99213/` (FTP works).
2. Build `game/` from your three disc images with `extract-iso-tools.zip` from
   the releases (see the README), so that `game/default.xex` and `game/pack/`
   exist.
3. Launch it from your homebrew launcher.

The title folder includes `.reblue_install`, a portable install record that
points the title at `game/` next to it; the PS5 build has no setup wizard.

Logs go to `/data/homebrew/PPSA99213/logs/`, and early boot steps to
`boot.txt` in the same folder. Settings and saves live under `profiles/`.
`ps5-env.txt` in the title folder, one `NAME=value` per line, sets environment
variables before startup. If the title closes without a log, its last
messages and exit status are in the console's kernel log, prefixed
`[re:Blue]`.

## What the PS5 port changes

In the SDK (`ps5-port-1.4.0`, on ReXGlue 0.13.0-dev `f160828d`, the SDK that
re:Blue 1.4.0 is built with):

- Platform: `REX_PLATFORM_PS5` (FreeBSD-derived payload SDK) and
  `REX_PLATFORM_POSIX`.
- One static title: SDK 0.13 loads its runtime as shared-library modules,
  which the console cannot. On the PS5 they are built static, each module's
  entry points get a name of their own, and a generated table replaces
  `dlopen` (`cmake/rex_ps5.cmake`). The SDK's entry points are weak there, so
  the title's own hooks win as they do on the desktop, and the title links the
  SDK's libraries whole, so parts that register themselves are kept.
- Guest memory: one direct-memory arena with fixed views, 64 KiB allocation
  granularity (`src/base/memory_ps5.cpp`, `MapViewsPs5`). The 4 KiB host
  offset for guest addresses at `0xE0000000` and up is always added in code
  (`REX_PHYSICAL_OFFSET_IN_CODE`); without it the game reads kernel writes 4
  KiB away (first seen as XMA contexts reading back as null).
- Fibers: the console's `getcontext()` writes a larger context than the SDK's
  `ucontext_t` declares, so fibers switch with their own routine
  (`rex_ps5_fiber_switch`, `src/base/fiber_posix.cpp`).
- Exceptions, crash reports, threads and signals use FreeBSD's register
  layouts and calls; pipes instead of `eventfd`, `poll` instead of `ppoll`.
- libc++ 18: a `std::atomic_ref` for the libc++ that lacks it, and formatters
  that take any format context.
- Shift-JIS without iconv (`src/base/utf8_ps5.cpp`, Microsoft's CP932 table).
- No single-instance lock file (a title cannot write `/tmp`), no pointer-lock
  request, and shutdown flushes the log and returns to the system at once
  (the desktop teardown crashed on the console).
- PS5 patches for SDL3 and FFmpeg (`tools/patches/`).

In reblue:

- `cmake/RebluePs5.cmake`, `ps5/`: PS5 build, link and packaging, and the
  version number (`ps5/build-number.txt`).
- `src/platform/ps5_title.cpp`: startup on the console (paths under `/app0`,
  RADV entry points for volk, boot breadcrumbs, exit to the launcher).
- `src/platform/ps5_libc.cpp`: libc functions the payload SDK lacks.
- `src/engine/glyph_set.cpp`: the touch pad prompt for Back.
- `src/engine/menus/settings_rows.cpp`: rows with no meaning on the PS5 are
  hidden.
- No setup wizard and no updater on PS5; `ps5/link-title.sh` writes the
  install record into the title folder. Shaders are compiled at build time.
