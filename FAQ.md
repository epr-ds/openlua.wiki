# FAQ

### What is OpenLua?

A clean-room, OneLua-API-compatible Lua 5.1 engine for the PlayStation
Portable, built with PSPSDK. It runs a single `script.lua` and exposes
game-oriented modules for graphics, fonts, 3D, audio, input, storage, savedata,
networking, camera, UMD and system telemetry.

### Is this the same as OneLua?

No. OpenLua targets the OneLua **API** but is an independent, clean-room
implementation. No OneLua source was used. See
[Compatibility & Status](Compatibility-and-Status#onelua-compatibility).

### Which PSP models are supported?

PSP-1000, PSP-2000/3000, PSP-E1000 and PSP Go, with a CFW/HEN that can launch
homebrew. See [Compatibility & Status](Compatibility-and-Status).

### Does it work on real hardware?

Yes. A **PSP-1001 (Fat)** with **6.61 PRO-C (Infinity)** completed the
non-interactive START batch with **225 checks, 185 pass, 0 fail**. The `v0.1.3`
live-demo Circle/O bug is fixed in `v0.1.4` and verified in PPSSPP, but the
interactive hardware retest is still pending. See
[Hardware Test Menu → Known issues](Hardware-Test-Menu#known-issues). Other
models are expected to work but are not yet verified on physical hardware.

### Why did my older build fail with 8002013C?

Earlier builds statically imported `sceLibFont`, which is a per-game user
module on real firmware, not a flash0 kernel module. `v0.1.3` removed that
import, and PGF fonts now use OpenLua's built-in software decoder. See
[Troubleshooting → 8002013C](Troubleshooting#8002013c-library-not-found).

### Why does `font.load("flash0:/font/ltn0.pgf")` return nil?

OpenLua's PGF decoder supports revision-2 containers; revision-3, truncated
files and files without a usable character map return `nil`. When the `.pgf`
cannot be decoded, `font.load` looks for a same-stem `.png` atlas beside it.
Use `font.new("assets/font.png", 8, 16)` or `sfont.load(...)` for a portable
font, or bundle a supported PGF. See
[Troubleshooting → PGF](Troubleshooting#pgf-font-will-not-load).

### Which font should I use?

Any of the three works:

- `font.load(path)` for a revision-2 PGF (decoded in-process), or a
  same-stem `.png` atlas fallback;
- `font.new(path, cellW, cellH)` for a fixed-cell PNG;
- `sfont.load(path)` for a classic variable-width sheet.

At startup OpenLua also loads `oneFont.pgf` (or `oneFont.png`) beside the
EBOOT as the default. If neither exists and no font is set, `screen.print`
raises until you call `font.setdefault`/`screen.font`.

### Do I need a special Lua version?

No. Lua 5.1.5 is vendored and built in. Write `script.lua` with Lua 5.1 syntax.

### How do I install it?

Download `openlua-tester-<version>.zip` from
[Releases](https://github.com/epr-ds/openlua/releases), extract `PSP/` to the
root of your Memory Stick (`ms0:`) or PSP Go storage (`ef0:`), and launch
**OpenLua**. See [Installation](Installation).

### Where do I put my script and assets?

`EBOOT.PBP` runs `script.lua` from its own folder. Paths are relative to that
folder, so keep `assets/` next to `EBOOT.PBP` and use paths like
`assets/font.png`.

### Does it support HTTPS?

No. PSPSDK has no TLS client; `http://` and `ftp://` only. HTTP is a synchronous
plaintext HTTP/1.x subset with a 16 MB body cap and four redirects. Do not send
credentials over untrusted networks.

### Can scripts restart or power off the PSP?

The API has `os.restart()`, `power.suspend()` and `power.off()`, but the tester
**never calls them automatically**. They only run on an explicit key press, and
`power.off()` is a standby request rather than a guaranteed shutdown. See
[Hardware Test Menu](Hardware-Test-Menu#interactive-actions).

### Why is the FTP server read-only?

It is intentionally anonymous and read-only, with path-traversal protection. It
has no authentication, so run it only on a trusted LAN and stop it with
`ftp.term()`.

### Can I use USB storage and the camera at the same time?

No. They share the USB port. Call `cam.term()` before `usb.mstick()`, or
`usb.stop()` before `cam.init()`.

### Why are `sio` and `ir` inactive?

Raw UART and IR byte streams need a kernel-mode driver. The modules keep their
signatures but return documented safe values in the user-mode build.

### How do I run the tests?

```bash
bash test/host/run.sh
bash tools/check_repo_hygiene.sh
```

For the on-device menu, see [Hardware Test Menu](Hardware-Test-Menu).

### How do I build it?

```bash
bash docker/build.sh
```

Docker is recommended; a local PSPSDK works too. See [Building](Building).

### How do releases work?

Every push to `main` runs the host tests and PSP build, then publishes a
versioned GitHub Release with a tester ZIP, a standalone EBOOT, a boot probe and
checksums. See [Releasing](Releasing).

### Where do I report a bug?

Open an [issue](https://github.com/epr-ds/openlua/issues) with your PSP
model/firmware or PPSSPP version, a minimal script, and `openlua.log`. See
[Contributing](Contributing#reporting-bugs).

### Is OpenLua affiliated with Sony?

No. OpenLua is an independent homebrew project and is not affiliated with or
endorsed by Sony. The PSP is a trademark of Sony Computer Entertainment.
