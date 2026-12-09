# Modules

[← Home](Home) · [API Reference](API-Reference)

OpenLua exposes one global Lua table per module. Each module below has its own
reference page with the implemented functions, argument ranges, return values,
examples and verification status. This page is the index — pick a module by
area or jump to the full directory.

| | |
|---|---|
| **Lua version** | 5.1.5 (vendored) |
| **Screen** | 480 × 272 |
| **Script** | one `script.lua` in the app directory |
| **Modules** | 39 tables, including aliases |
| **Frame loop** | `buttons.read()` → update → `screen.flip()` (or `amg.update()`) |

## Status legend

| Label | Meaning |
|---|---|
| **Implemented** | Works on PSP and host; covered by tests and PPSSPP where applicable. |
| **Implemented (subset)** | The documented API surface works, with clearly listed omissions. |
| **Restricted** | Works within a documented constraint (read-only, no TLS, inactive hardware, …). |
| **Stub** | Signature-compatible but intentionally inactive; returns documented safe values. |

Every module page repeats its own status and verification level, so the
individual page is the authoritative answer for one module.

## Core graphics

| Module | Status | What it does |
|---|---|---|
| [`color`](Module-color) | Implemented | Build ABGR colours; named colour constants; palette loading. |
| [`screen`](Module-screen) | Implemented | Clear colour, present frames, default text font, print and measure. |
| [`draw`](Module-draw) | Implemented | Lines, rectangles, gradient rectangles and circles. |
| [`image`](Module-image) | Implemented | PNG/JPEG/BMP/GIF surfaces, sprite frames, blits, transforms, PNG save. |
| [`font`](Module-font) | Implemented | PGF system fonts with the built-in decoder, plus fixed-cell PNG sheets. |
| [`sfont`](Module-sfont) | Implemented | Classic variable-width SFont sheets and fixed 95-cell sheets. |
| [`map`](Module-map) | Implemented | Tile-grid rendering from a tileset image. |

Start with [`color`](Module-color) and [`screen`](Module-screen); almost every
other example uses them. [`font`](Module-font) and [`sfont`](Module-sfont)
share the text path with `screen.print`.

## Input, timing and logic

| Module | Status | What it does |
|---|---|---|
| [`buttons`](Module-buttons) | Implemented | Controller edge/held state, analog stick, autorepeat, wait-for-key. |
| [`timers`](Module-timers) | Implemented | Millisecond stopwatch objects (`timers` and `timer` forms). |
| [`math`](Module-math) | Implemented | Standard Lua math plus `minmax` and 32-bit bitwise helpers. |
| [`ecs`](Module-ecs) | Implemented | Entity/component/system worlds with generation-safe handles. |

## Audio, video and start-up

| Module | Status | What it does |
|---|---|---|
| [`sound`](Module-sound) | Implemented | WAV, VMA/VOX and streamed MP3 playback on eight PSP channels. |
| [`pmf`](Module-pmf) | Implemented | Blocking PSMF/PMF video with ATRAC3+ audio. |
| [`splash`](Module-splash) | Implemented | Blocking start-up splash screens and slideshows. |

## 3D

| Module | Status | What it does |
|---|---|---|
| [`amg`](Module-amg) | Implemented (subset) | 3D scene lifetime, 2D/3D switch, perspective, render style and fog. |
| [`cam3d`](Module-cam3d) | Implemented (subset) | Camera position, look-at, up vector and scene rotation. |
| [`texture3d`](Module-texture3d) | Implemented (subset) | PNG textures for models and 2D texture blits. |
| [`model3d`](Module-model3d) | Implemented (subset) | Wavefront OBJ/MTL models with material textures. |

The 3D subset is static models, one depth-tested pass, no lighting, no
animation and no transparent face sorting. See [`amg`](Module-amg) for the
frame pattern.

## Storage and data

| Module | Status | What it does |
|---|---|---|
| [`files`](Module-files) | Implemented | File/directory operations, listing, copy/move/delete, archive scan/extract. |
| [`ini`](Module-ini) | Implemented | Sectioned INI read/write with atomic updates. |
| [`json`](Module-json) | Implemented | JSON encode/decode plus file load/save. |
| [`data`](Module-data) | Implemented | 256-byte save slots under `PSP/SAVEDATA`; `savedata` is the same table. |

## System

| Module | Status | What it does |
|---|---|---|
| [`batt`](Module-batt) | Implemented (read-only) | Battery presence, charge, time, temperature, voltage, capacity. |
| [`power`](Module-power) | Implemented | AC state, switch lock/unlock, idle tick, suspend/standby requests. |
| [`os`](Module-os) | Implemented (subset) | Date, nickname, MAC, language, memory, clocks, storage info, restart. |
| [`hw`](Module-hw) | Implemented (subset) | Model, firmware, volume/mute, headphone, audio route. |
| [`osk`](Module-osk) | Implemented | Blocking PSP system keyboard. |
| [`game`](Module-game) | Implemented (read-only) | PBP `PARAM.SFO` metadata and ICON0/PIC0/PIC1 artwork. |

Kernel-only identity fields (`region`, `baryon`, `tachyon`, fuse IDs, NAND
size, LED control, …) keep their signatures and return documented fallbacks;
the EBOOT never imports a kernel driver.

## Peripherals

| Module | Status | What it does |
|---|---|---|
| [`cam`](Module-cam) | Implemented | GO! CAM USB camera lifecycle, preview, capture and snapshot. |
| [`umd`](Module-umd) | Implemented (read-only) | Mount `disc0:`, presence, type, ID, SFO info, size estimate. |
| [`usb`](Module-usb) | Restricted | Memory Stick mass storage. UMD/flash modes need `_usbdevice.prx`. |
| [`sio`](Module-sio) | Stub | Serial signatures; inactive in the user-mode build. |
| [`ir`](Module-ir) | Stub | Infrared signatures; inactive in the user-mode build. |
| [`bluetooth`](Module-bluetooth) | Stub | All probes return `false`; the PSP has no Bluetooth radio. |

## Networking

| Module | Status | What it does |
|---|---|---|
| [`wlan`](Module-wlan) | Restricted | Connect/disconnect, status, IP and signal. No profile dialog or scan. |
| [`socket`](Module-socket) | Restricted | TCP client/server, blocking accept, 64-handle cap. |
| [`http`](Module-http) | Restricted | Synchronous HTTP/1.x requests and downloads. **No TLS.** |
| [`ftp`](Module-ftp) | Restricted | Anonymous read-only passive FTP server. |
| [`adhoc`](Module-adhoc) | Restricted | Adhoc group join, MAC and peer scan. Matching/PDP calls are inactive. |

`http`, `socket` and `ftp` are plaintext. Do not send credentials over
untrusted networks, and only run trusted scripts.

## Aliases and companion tables

| Name | Relationship |
|---|---|
| `savedata` | Same table as [`data`](Module-data). |
| `timer` | Module-function form of [`timers`](Module-timers): `timer.time(t)`. |
| `sfont` | Separate classic SFont loader, documented with [`font`](Module-font) and on its own page. |
| `amg`, `cam3d`, `texture3d`, `model3d` | Four tables that cooperate in the 3D subset. |

## Deliberately not registered

These OneLua calls are intentionally absent because they are destructive or
need a separate safety review:

- `game.pack`, `game.add`, `game.remove`, `game.unpack`, `game.launch`
- `umd.dumpiso`, `umd.launch`
- WLAN profile add/copy/delete/backup/restore and Sony's network dialog
- The VSH save dialog, the IRC client and MP4 containers
- 3D lighting, raytracing, collision helpers and screenshot APIs

## Source map

| Directory | Responsibility |
|---|---|
| `engine/core` | Boot, Lua registration, `color`, `screen.clear/flip`. |
| `engine/gfx` | Surfaces, GE, primitives, splash. |
| `engine/img` | Image decode, blits, transforms. |
| `engine/font` | Software PGF decoder, PNG/SFont loaders, atlas packer. |
| `engine/snd` | Audio decode, mixing and PSP output. |
| `engine/input` | Controller polling. |
| `engine/util` | Timers and OneLua math helpers. |
| `engine/ecs` | Entity/component/system worlds with generational slots. |
| `engine/fs` | Files, INI, portable VFS, archives. |
| `engine/data` | JSON, PSMF header, PBP/SFO parsing. |
| `engine/net` | Shared network-stack refcount and TCP/DNS helpers. |
| `engine/sys` | Saves, battery, power, OS, hardware, OSK, PBP, networking. |
| `engine/maps` | Tilemaps. |
| `engine/3d` | OBJ/MTL parser, camera/model/texture state. |
| `engine/gfx/gfx3d.c` | GE 3D state and triangle submission. |
| `engine/video` | PMF playback through `sceMpeg`. |

## Related

- [API Reference](API-Reference) — conventions, constants and the module directory.
- [Compatibility & Status](Compatibility-and-Status) — verification level per area.
- [Hardware Test Menu](Hardware-Test-Menu) — exercise every module on a PSP.
- [Demos](Demos) — runnable examples.
