# `splash`

[← Modules](Modules) · [API Reference](API-Reference)

Blocking start-up splash screens and slideshows. Use these before the main
loop; they present their own frames and restore the 2D state when they return.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `splash` |
| **Source** | `engine/gfx/splash.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`image`](Module-image), [`screen`](Module-screen), [`amg`](Module-amg) |

## Quick start

```lua
splash.show()                                  -- assets/splash.png
splash.show({ "assets/logo.png", "assets/studio.png" })
splash.old()                                   -- assets/splash_old.png
splash.oldschool()                             -- assets/splash_oldschool.png
```

## Function reference

### `splash.show([path|table])`

Shows the default `assets/splash.png`, one PNG path, or a table of PNG paths.

**Returns:** nothing.

### `splash.old([path|table])`

Same renderer and timing as `show`, with the default
`assets/splash_old.png`.

**Returns:** nothing.

### `splash.oldschool()`

Shows the original OpenLua tribute screen, defaulting to
`assets/splash_oldschool.png`. This is an original design, not the historical
OldSchool Library artwork.

**Returns:** nothing.

## Behaviour

- **Slideshow:** every path is shown for about two seconds. A fresh Cross,
  Circle or Start press advances to the next image.
- **Layout:** images are centred on black and downscaled (never upscaled) to
  fit 480x272 while preserving their aspect ratio.
- **Size limit:** each side must be 512 pixels or less, the GE texture limit
  used by the other image modules.
- **Failure handling:** missing, unreadable and oversized images are skipped
  rather than raising.
- **Fallback:** if none of the requested images load, a built-in geometric
  fallback is drawn, so a bad asset path never leaves the screen blank or
  breaks the GE.
- **Tables:** limited to 32 entries. Argument type errors, non-string table
  entries, too many entries and overlong paths raise a `splash` error.
- **Timing:** fixed at about 2 seconds per image, with a 250 ms fade-in and a
  300 ms fade-out.
- **Skip:** a fresh Cross/Circle/Start press advances one image at a time.

## Display and state restoration

The calls are blocking and intended for start-up, before the main loop. They:

- pump audio;
- call `gfx3d_finish` to restore the 2D GE state before drawing;
- restore the previous clear colour afterwards.

Normal `screen.*` and `draw.*` calls therefore work immediately after a splash.
If the caller wants 3D again, call `amg.begin()` as usual.

## Host builds

On the host, images are decoded and validated but no window or timing loop
runs. `test/host/test_splash.lua` covers the paths and fallback logic. PPSSPP
verification covers the actual rendering.

## Notes and limits

- There is no per-image duration argument; timing is fixed.
- `splash.show()` and `splash.old()` share one renderer and differ only in
  their default asset path.
- The fallback is drawn only when nothing loads. A single valid image in a
  table is enough to suppress it.
- Paths are resolved from the script's working directory, like other file
  APIs.
- Do not call splash functions during a 3D render pass or after `amg.begin`
  without finishing the scene; they force the 2D state.

## Related

- [`image`](Module-image) — surfaces and sprite loading.
- [`screen`](Module-screen) — clear, print and flip.
- [`amg`](Module-amg) — re-entering 3D after a splash.
- [Demos](Demos) — splash demo.
