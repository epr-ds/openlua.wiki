# Compatibility & Status

OpenLua is **pre-1.0**: the API exists and is tested, but edge cases can still
change. This page explains what “implemented” means and which parts have been
verified on which target.

## Verification levels

| Level | What it means |
|---|---|
| **Host-tested** | Deterministic C and Lua tests run on a PC with `bash test/host/run.sh`. |
| **PPSSPP-verified** | Exercised in the PPSSPP emulator with a captured result. |
| **Hardware-reported** | Reported by a user on a physical PSP. Reported, not independently reproduced by the maintainer. |

A release means the host suite and the PSP build passed. It does **not** mean
every model or hardware path was exercised.

## PSP model support

The engine targets every PSP model that can launch homebrew:

| Model | Common name | Notes |
|---|---|---|
| PSP-1000 | Fat | 32 MB RAM, no `ef0:` |
| PSP-2000 / PSP-3000 | Slim | 64 MB RAM, no `ef0:` |
| PSP-E1000 | Street | no WLAN, no `ef0:` |
| PSP-N1000 | Go | internal storage `ef0:`, M2 `ms0:` |

`app0:` resolves to the EBOOT directory on both `ms0:` and `ef0:`, so the same
layout works on a Memory Stick and on PSP Go internal storage.

### Hardware actually tested

| Date | Model | Firmware / CFW | Result |
|---|---|---|---|
| 2026-11-10 | PSP-1001 (Fat) | 6.61 PRO-C (Infinity) | Non-interactive START batch: 225 checks, 185 pass, 0 fail, 21 info, 19 skip. The `v0.1.3` live-demo Circle/O bug is fixed in `v0.1.4`; interactive retest pending. |

Other models are expected to work but have not been verified on physical
hardware.

## Module status

Per-module pages live under [Modules](Modules); this table summarises the
verification level by area.

| Area | State | Verified |
|---|---|---|
| Lua 5.1 host | Implemented | Host + PPSSPP |
| `color`, `screen`, `draw` | Implemented | Host + PPSSPP |
| Images, sprite frames, transforms | Implemented | Host + PPSSPP |
| Fixed-cell PNG fonts, SFont, `screen.print` | Implemented | Host + PPSSPP |
| PGF fonts (built-in software decoder) | Implemented | Host + PPSSPP |
| 3D: `amg`, `cam3d`, `texture3d`, `model3d` | Implemented (subset) | Host + PPSSPP |
| Splash, OSK, PBP metadata/artwork | Implemented | Host + PPSSPP |
| Sound (WAV/VMA/MP3), timers, math | Implemented | Host + PPSSPP |
| ECS worlds (`ecs`) | Implemented; generational handles | Host-tested |
| Storage, INI, JSON, savedata, tilemaps | Implemented | Host + PPSSPP |
| Archives (ZIP, TAR, GZIP, BZIP2) | Implemented; RAR/7z/xz detected but unsupported | Host-tested |
| Battery, power, OS, hardware info/audio | Implemented with fallbacks | Host + PPSSPP |
| Camera, UMD, USB, serial/IR | Camera/UMD implemented; USB restricted; serial/IR stubs | Host + PPSSPP |
| Networking (WLAN, TCP, HTTP, FTP, adhoc) | Documented subsets; no TLS | Host + PPSSPP |
| Hardware test menu | Implemented | PPSSPP + PSP-1000 batch: 225 checks, 0 fail |

## Known limitations

- **PGF decoding is a software subset.** OpenLua decodes revision-2 PGF
  containers in-process, with a same-stem `.png` atlas fallback; revision-3 or
  truncated files return `nil`. No Sony `sceLibFont` or `libfont.prx` is used.
- **No TLS.** HTTP and FTP are plaintext. `https://` is rejected.
- **FTP is anonymous and read-only**, with no authentication.
- **`sio` and `ir` are stubs.** Raw UART/IR needs a kernel driver.
- **`usb.umd`/`usb.flash*` are no-ops** in the standard build (`_usbdevice.prx`
  is not imported).
- **No VSH save dialog.** Saves are plain files under `PSP/SAVEDATA`.
- **3D is a subset:** no lighting, animation, transparent face sorting or VRAM
  placement.
- **WLAN profiles and scanning** return empty tables; PSPSDK has no user-mode
  enumeration API.
- **Tester navigation:** `v0.1.3` re-ran page actions every frame, so Circle/O
  appeared to do nothing on the live-demo pages. Fixed in `v0.1.4`; verified in
  PPSSPP, interactive hardware retest pending. See
  [Hardware Test Menu → Known issues](Hardware-Test-Menu#known-issues).

## Needs real hardware

These cannot be proven in PPSSPP:

- `ef0:` internal storage and cross-volume copy/move on the PSP Go.
- Real UMD discs (`gameid`, title, size).
- Battery voltage/capacity and temperature.
- The GO! CAM accessory and real camera frames.
- WLAN profiles, access points, adhoc peers and a real connection.
- Infrared and serial hardware.
- PGF fidelity against a physical unit's own `flash0:` font files. (PPSSPP
  already exercises the decoder with `flash0:/font/ltn0.pgf`.)
- PMF playback and OSK cancel/confirm variants.
- `power.lock`/`unlock` on firmware where PPSSPP lacks HLE.

## OneLua compatibility

OpenLua targets the OneLua API as a **clean-room** implementation: no OneLua
source was used. The implemented surface is documented in
[`docs/API.md`](https://github.com/epr-ds/openlua/blob/main/docs/API.md), and
the upstream API index is
[OneLua's documentation](http://onelua.x10.mx/psp/docs/en/index.html). Where
full parity would need kernel access or an unsafe operation, the call keeps
its signature and returns a documented safe value instead of failing.

Known deviations are listed in
[`docs/API.md` → Known API deviations](https://github.com/epr-ds/openlua/blob/main/docs/API.md#known-api-deviations).

## Roadmap

Remaining work is tracked as GitHub issues and on the
[project board](https://github.com/users/epr-ds/projects/4), not in a separate
roadmap file. Open proposals include new modules such as physics, multiplayer,
CURL/SSL, YAML, GIF and additional video containers. The hardware gaps listed
above are the other main track.

## Related

- [Installation](Installation)
- [Hardware Test Menu](Hardware-Test-Menu)
- [Troubleshooting](Troubleshooting)
