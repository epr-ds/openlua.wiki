# OpenLua Wiki

**OpenLua** is a clean-room, [OneLua](http://onelua.x10.mx/psp/)-API-compatible
**Lua 5.1** engine for the Sony PlayStation Portable (PSP), built with
[PSPSDK](https://github.com/pspdev/pspsdk).

It runs a single `script.lua` on the console and exposes game-oriented Lua
modules on top of the PSP hardware: graphics, images, fonts, 3D, audio, input,
ECS worlds, storage, archives, savedata, networking, camera, UMD and system
telemetry.

[![Build](https://github.com/epr-ds/openlua/actions/workflows/build.yml/badge.svg)](https://github.com/epr-ds/openlua/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/epr-ds/openlua/blob/main/LICENSE)
[![Lua 5.1](https://img.shields.io/badge/Lua-5.1-2c2d72)](https://github.com/epr-ds/openlua/tree/main/third_party/lua)

## Start here

| I want to… | Read |
|---|---|
| Install a prebuilt release on my PSP | **[Installation](Installation)** |
| Write and run my first script | **[Quick Start](Quick-Start)** |
| Look up a Lua function | **[API Reference](API-Reference)** or **[Modules](Modules)** |
| Browse detailed docs for one module | **[Module directory](Modules#core-graphics)** |
| Test every module on real hardware | **[Hardware Test Menu](Hardware-Test-Menu)** |
| Build OpenLua from source | **[Building](Building)** |
| Fix a boot or runtime problem | **[Troubleshooting](Troubleshooting)** |
| Understand the internals | **[Architecture](Architecture)** |
| Publish a release | **[Releasing](Releasing)** |
| Contribute code or docs | **[Contributing](Contributing)** |
| Get answers quickly | **[FAQ](FAQ)** |

## Quick start

```bash
git clone https://github.com/epr-ds/openlua.git
cd openlua
bash docker/build.sh
```

The output is `EBOOT.PBP`. Copy it, your `script.lua` and any assets into
`PSP/GAME/OpenLua/`, then launch **OpenLua** from the XMB or PPSSPP.

Or download the latest **versioned release** from
[GitHub Releases](https://github.com/epr-ds/openlua/releases) — the tester ZIP
already contains a working `EBOOT.PBP`, `script.lua` and `assets/`.

## Current status

| Area | State |
|---|---|
| Lua 5.1 host, `color`, `screen`, `draw` | Implemented |
| Images, sprite frames, transforms | Implemented |
| Fonts: PGF decoder, fixed-cell PNG, SFont, `screen.print` | Implemented |
| 3D: `amg`, `cam3d`, `texture3d`, `model3d` | Implemented (static textured models) |
| Splash, OSK, PBP metadata/artwork | Implemented |
| Sound (WAV/VMA/MP3), timers, math helpers | Implemented |
| ECS worlds (`ecs`) | Implemented; generational handles prevent stale entities |
| Storage, archives (ZIP/TAR/GZIP/BZIP2), INI, JSON, savedata, tilemaps | Implemented |
| Battery, power, OS, hardware info/audio | Implemented with documented fallbacks |
| Camera, UMD, USB, serial/IR | Camera and UMD implemented; USB restricted; serial/IR are stubs |
| Networking: WLAN, TCP, HTTP, FTP, adhoc | Documented subsets; no TLS |
| Hardware test menu (`demos/tester.lua`) | Implemented; PPSSPP and a PSP-1000 both report 225 checks, 0 fail |

Verification levels used in this wiki:

- **Host-tested** — deterministic C/Lua tests run on a PC with `bash test/host/run.sh`.
- **PPSSPP-verified** — exercised in the PPSSPP emulator.
- **Hardware-reported** — reported by a user on a physical PSP. Reported, not
  independently reproduced by the maintainer.

> **Real-hardware report:** A **PSP-1001 (Fat)** running **6.61 PRO-C
> (Infinity)** completed the non-interactive START batch with **225 checks,
> 185 pass, 0 fail, 21 info, 19 skip**. The earlier `v0.1.3` live-demo
> Circle/back bug is fixed in `v0.1.4`, but the interactive demo retest is
> still pending. See [Hardware Test Menu](Hardware-Test-Menu#known-issues).

## Important notes

- **PGF fonts decode in-process.** `font.load` uses OpenLua's own software
  decoder and needs no Sony `sceLibFont` or `libfont.prx`. At startup the
  engine looks for `oneFont.pgf` beside the EBOOT and falls back to a
  same-stem `oneFont.png`. If neither exists, set a font explicitly before
  calling `screen.print`.
- **No TLS.** HTTP and FTP are plaintext, synchronous subsets.
- **No destructive defaults.** `os.exit`, `os.restart`,
  `power.suspend/off/lock`, flash writes and the FTP server only run on an
  explicit user action in the tester; they are never called automatically.
- **OneLua compatibility, clean-room.** No OneLua source was used. The
  implemented surface and known deviations are in
  [`docs/API.md`](https://github.com/epr-ds/openlua/blob/main/docs/API.md);
  the upstream API index is
  [OneLua's documentation](http://onelua.x10.mx/psp/docs/en/index.html).

## Repository links

- **Code:** <https://github.com/epr-ds/openlua>
- **Releases:** <https://github.com/epr-ds/openlua/releases>
- **Issues:** <https://github.com/epr-ds/openlua/issues>
- **Project board:** <https://github.com/users/epr-ds/projects/4>
- **In-repo docs:** [`docs/`](https://github.com/epr-ds/openlua/tree/main/docs)

OpenLua is released under the MIT license.
