# API Reference

[← Home](Home) · [Modules](Modules)

This page explains how the OpenLua API is shaped and links every module to its
reference page. The complete, authoritative signature list is
[`docs/API.md`](https://github.com/epr-ds/openlua/blob/main/docs/API.md); if the
two disagree, the repo document and the code win.

## The API in one paragraph

OpenLua embeds Lua 5.1.5 and registers one global table per module (`screen`,
`image`, `buttons`, `sound`, …). A script is a single `script.lua` run from the
app directory. Module functions either read state, change state, or return a
handle to a resource; the frame is presented with `screen.flip()` for 2D or
`amg.update()` for 3D.

## Value conventions

| Convention | Rule |
|---|---|
| **Lua version** | Lua 5.1, plus OneLua compound assignment (`a += b`, `a -= b`, `a *= b`, `a /= b`, `a %= b`, `a ^= b`) and `table.unpack`. |
| **Screen** | 480 × 272. Coordinates are integers in pixels unless a function says otherwise. |
| **Colours** | 32-bit **ABGR** integers, `0xAABBGGRR` (alpha high byte, red low byte). Use `color.new(r, g, b [, a])`. |
| **Alpha** | `0` transparent, `255` opaque. |
| **Handles** | Image, font, sound, map, camera, model and texture handles are 1-based integers unless a page says “userdata”. |
| **Userdata** | `image`, `timers`, `ecs` worlds/entities and `socket` values are userdata with metamethods. |
| **Paths** | Relative to the **working directory** (the folder containing `EBOOT.PBP`), not the script file. `app0:` resolves to that folder on both `ms0:` and `ef0:`. |
| **Numbers** | Lua numbers are doubles. Integer arguments are checked and truncated/clamped where the module documents it. |
| **Strings** | Lua strings are byte strings. UTF-8 passes through unchanged; text rendering covers printable ASCII. |

## Calling forms

Most modules are plain function tables:

```lua
screen.print(20, 20, "Hello")
image.getw(img)
sound.play(handle, 1)
```

Some values also expose methods. The two forms are equivalent:

```lua
image.getw(img)        -- module form
img:getw()             -- method form

timers.new()           -- object form
timer.time(t)          -- companion module-function form
```

The relevant exceptions are documented on each page:

- [`image`](Module-image) accepts module and method forms.
- [`timers`](Module-timers) has object methods and a `timer` function table.
- [`socket`](Module-socket) uses methods on the socket userdata, with module
  forms also accepted.
- [`ecs`](Module-ecs) uses methods on the world userdata.
- [`screen.print`](Module-screen) accepts both the legacy OpenLua argument
  order and the OneLua text-first/font-first forms.

## Return and error conventions

| Situation | Behaviour |
|---|---|
| Success | The documented value or handle. |
| Ordinary failure | Normally raises a Lua error (`luaL_error`). |
| Expected “not found” | Documented exceptions return `nil` (for example `font.load`, `game.info`, `http.request`, `socket.connect`). |
| Feature probe | Modules with inert hardware return `0`, `false`, `""`, `nil` or `"-"`; see the module page. |
| Bad argument type | Raises through Lua's checked-argument helpers. |

Read each module page before relying on a specific failure value. The pages
list which calls return `nil`/`false` and which raise.

## Module directory

### Core graphics

| Module | Page | Summary |
|---|---|---|
| `color` | [Module-color](Module-color) | ABGR colours, named colours, palette compatibility. |
| `screen` | [Module-screen](Module-screen) | Clear, present, default font, text print/measure. |
| `draw` | [Module-draw](Module-draw) | Lines, rectangles, gradient rectangles, circles. |
| `image` | [Module-image](Module-image) | Surfaces, sprite frames, blits, transforms, PNG save. |
| `font` | [Module-font](Module-font) | Software PGF decoder and fixed-cell PNG fonts. |
| `sfont` | [Module-sfont](Module-sfont) | Classic variable-width SFont and 95-cell sheets. |
| `map` | [Module-map](Module-map) | Tile-grid rendering. |

### Input, timing and logic

| Module | Page | Summary |
|---|---|---|
| `buttons` | [Module-buttons](Module-buttons) | Controller state, analog stick, autorepeat, wait-for-key. |
| `timers` | [Module-timers](Module-timers) | Millisecond stopwatch objects. |
| `math` | [Module-math](Module-math) | Standard math plus `minmax` and bitwise helpers. |
| `ecs` | [Module-ecs](Module-ecs) | Entity/component/system worlds with generational handles. |

### Audio, video and start-up

| Module | Page | Summary |
|---|---|---|
| `sound` | [Module-sound](Module-sound) | WAV, VMA/VOX and streamed MP3 on eight channels. |
| `pmf` | [Module-pmf](Module-pmf) | Blocking PSMF/PMF video with ATRAC3+ audio. |
| `splash` | [Module-splash](Module-splash) | Blocking splash screens and slideshows. |

### 3D

| Module | Page | Summary |
|---|---|---|
| `amg` | [Module-amg](Module-amg) | Scene lifetime, 2D/3D switch, perspective, fog. |
| `cam3d` | [Module-cam3d](Module-cam3d) | Camera position, eye, up and rotation. |
| `texture3d` | [Module-texture3d](Module-texture3d) | PNG textures and 2D texture blits. |
| `model3d` | [Module-model3d](Module-model3d) | Wavefront OBJ/MTL models. |

### Storage and data

| Module | Page | Summary |
|---|---|---|
| `files` | [Module-files](Module-files) | Files, directories, listings and archives. |
| `ini` | [Module-ini](Module-ini) | Sectioned INI read/write. |
| `json` | [Module-json](Module-json) | JSON encode/decode and file helpers. |
| `data` / `savedata` | [Module-data](Module-data) | 256-byte save slots under `PSP/SAVEDATA`. |

### System

| Module | Page | Summary |
|---|---|---|
| `batt` | [Module-batt](Module-batt) | Read-only battery telemetry. |
| `power` | [Module-power](Module-power) | AC state, switch lock, idle tick, suspend/standby. |
| `os` | [Module-os](Module-os) | Date, identity, memory, clocks, storage, restart. |
| `hw` | [Module-hw](Module-hw) | Model, firmware, volume/mute, audio route. |
| `osk` | [Module-osk](Module-osk) | Blocking system keyboard. |
| `game` | [Module-game](Module-game) | PBP metadata and artwork. |

### Peripherals

| Module | Page | Summary |
|---|---|---|
| `cam` | [Module-cam](Module-cam) | GO! CAM lifecycle, preview, capture, snapshot. |
| `umd` | [Module-umd](Module-umd) | Read-only UMD probing and mounting. |
| `usb` | [Module-usb](Module-usb) | Memory Stick mass storage. |
| `sio` | [Module-sio](Module-sio) | Inactive serial compatibility surface. |
| `ir` | [Module-ir](Module-ir) | Inactive infrared compatibility surface. |
| `bluetooth` | [Module-bluetooth](Module-bluetooth) | Inactive Bluetooth compatibility surface. |

### Networking

| Module | Page | Summary |
|---|---|---|
| `wlan` | [Module-wlan](Module-wlan) | WiFi stack, profile connect, status, IP. |
| `socket` | [Module-socket](Module-socket) | TCP client/server sockets. |
| `http` | [Module-http](Module-http) | Synchronous HTTP/1.x client. |
| `ftp` | [Module-ftp](Module-ftp) | Anonymous read-only FTP server. |
| `adhoc` | [Module-adhoc](Module-adhoc) | PSP-to-PSP group and peer list. |

## Global constants

| Group | Constants |
|---|---|
| **Buttons** | `__SELECT`, `__START`, `__UP`, `__DOWN`, `__LEFT`, `__RIGHT`, `__L`, `__R`, `__TRIANGLE`, `__CIRCLE`, `__CROSS`, `__SQUARE`, `__NOTE`, `__HOLD` |
| **Text alignment** | `__ALEFT`, `__ACENTER`, `__ARIGHT`, `__AFULL` |
| **Shadow styles** | `__SLEFT`, `__SRIGHT`, `__STHROUGH`, `__SSEESAW` (registered for source compatibility) |
| **Pixel formats** | `__8888`, `__4444`, `__5551`, `__5650` |
| **Storage** | `__RAM`, `__VRAM` |
| **Primitive styles** | `__POINTS`, `__LINES`, `__TRIANGLES` |
| **Draw types** | `__FRONT`, `__TRANS`, `__ALL` |
| **Filtering** | `__NEAR`, `__LINEAR` |
| **Map/fog/lighting compatibility** | `__ENV`, `__COORDS`, `__DIRECTIONAL`, `__POINT`, `__SPOT`, `__BOX`, `__SPHERE`, `__CONE`, `__CYLINDER`, `__CONVEX` |

Constants not tied to a registered function exist for OneLua source
compatibility. Their page group explains which subset actually changes
behaviour.

## Deliberately not registered

| Area | Status |
|---|---|
| VSH save dialog | Not implemented; saves are plain files. |
| WLAN profile dialog, add/copy/delete/backup/restore | Not registered. |
| IRC client | Not implemented. |
| MP4 container | Not implemented (PSMF/PMF works). |
| `game.pack` / `add` / `remove` / `unpack` / `launch` | Not registered. |
| `umd.dumpiso` / `launch` | Not registered. |
| 3D lighting, raytracing, collision, animation | Not registered or accepted-and-ignored. |

## Related

- [Modules](Modules) — grouped index with status and purpose.
- [Compatibility & Status](Compatibility-and-Status) — verification levels.
- [`docs/API.md`](https://github.com/epr-ds/openlua/blob/main/docs/API.md) — authoritative signatures and edge cases.
- [Quick Start](Quick-Start) — a running script.
