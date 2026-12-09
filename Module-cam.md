# `cam`

[← Modules](Modules) · [API Reference](API-Reference)

Drive the PSP GO! CAM USB accessory through `sceUsb`/`sceUsbCam`. The camera
and USB mass-storage mode share the USB port and cannot be active at the same
time.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `cam` |
| **Source** | `engine/sys/cam.c` |
| **Verification** | Host-tested; PPSSPP dummy-frame path verified; no real GO! CAM |
| **Related** | [`usb`](Module-usb), [`image`](Module-image), [`screen`](Module-screen) |

## Quick start

```lua
if cam.init() == 1 and cam.begin() == 1 then
    while true do
        cam.render(0, 0)                 -- current frame at native size
        screen.flip()
    end
end

cam.term()
```

## Lifecycle

### `cam.init()`

Loads and starts the USB camera driver.

**Returns:** `1` on success, `0` when the camera is missing/unsupported.

### `cam.begin()`

Configures 480x272 video. Call it after `cam.init()`.

**Returns:** `1` on success, `0` on failure.

### `cam.term()`

Stops video and unloads the driver. Idempotent.

**Returns:** `1` on success, `0` on failure.

### `cam.state()`

**Returns:** `true` when the driver is loaded.

### `cam.available()`

**Returns:** `true` when a camera is connected.

## Preview and capture

### `cam.render(x, y)`

Draws the current JPEG frame at `(x, y)`.

### `cam.render(x, y, w, h)`

Draws the current frame scaled into `w` x `h`.

Each render call reads one camera frame and decodes it in memory.

**Returns:** nothing. A no-op when the camera is inactive.

### `cam.toimage()`

Reads the current frame and returns it as an ordinary
[`image`](Module-image) handle.

**Returns:** an image handle, or `nil` when no frame is available. The handle
supports `image.blit`, `image.scale`, `image.getw` and normal garbage
collection.

### `cam.shot(path)`

Decodes the current frame and writes a PNG snapshot.

**Returns:** `1` on success, `0` on failure.

## Controls

### Getters and setters

| Function | Range / returns | Notes |
|---|---|---|
| `cam.direction()` | `1` lens towards user, `0` otherwise | Getter only |
| `cam.brightness([value])` | `0..255`, or `-1` | Setter clamps |
| `cam.contrast([value])` | `0..255`, or `-1` | Setter clamps |
| `cam.sharpness([value])` | `0..255`, or `-1` | Setter clamps |
| `cam.saturation([value])` | `0..255`, or `-1` | Setter clamps |
| `cam.zoom([value])` | `1..5`, or `-1` | Setter clamps |
| `cam.evlevel([value])` | `1..17`, or `-1` | Setter clamps |
| `cam.effect([value])` | `1..7`, or `-1` | Setter clamps |
| `cam.autoreverse([mode])` | `1`/`0` | `1` enables, `0` disables |
| `cam.mirror([value])` | `1`/`0`, or `-1` | `1` enables |

Setters clamp their values and do nothing without an active camera. Getter
calls return `-1` when unavailable; `direction` and `autoreverse` return `0`.

Effect values follow OneLua's 1-based enum:

| Value | Effect |
|---|---|
| `1` | Normal |
| `2` | Negative |
| `3` | Black and white |
| `4` | Sepia |
| `5` | Blue |
| `6` | Red |
| `7` | Green |

Zoom `1..5` maps to the driver's 1x..5x range. EV `1..17` maps to
`+2.0..-2.0` with `8` as `0.0`.

## Absent hardware

All calls are safe when the camera is missing or unsupported:

- `init`/`begin` return `0`;
- `state`/`available` return `false`;
- control getters return `-1` (or `0` for `direction`/`autoreverse`);
- `render` is a no-op;
- `shot` returns `0`; `toimage` returns `nil`;
- `term` is idempotent.

Setters clamp and do nothing without an active camera. Most still type-check
their argument, but `cam.autoreverse(mode)` ignores the value entirely when no
camera is active, so even a non-number is accepted there.

## USB conflict

The camera and [`usb`](Module-usb) mass storage share the USB port:

```lua
cam.term()       -- before usb.mstick()
usb.stop()       -- before cam.init()
```

Do not have both active at once.

## Verification

- Host tests cover the absent-hardware contract, argument handling and the
  OneLua/PSPSDK value converters (`test/host/test_cam.c` and
  `test/host/test_cam.lua`).
- PPSSPP supplies a dummy camera frame, so the active
  init/begin/render/toimage/shot path is PPSSPP-verified.
- PPSSPP's `sceUsbCam` control getters are not implemented (reported as `n/a`);
  the setters still run on real hardware.
- No real GO! CAM accessory or PSP hardware was available for verification.

## Notes and limits

- `cam.render` and `cam.toimage` read one frame per call; calling both in one
  frame can advance the camera twice.
- There is no video recording, audio capture, resolution list or frame-rate
  control.
- `cam.shot` writes a PNG; it does not create a `game` or `image` handle.
- The 480x272 mode is fixed by this API; other camera modes are not exposed.
- `cam.direction()` is a getter; the lens direction is not switchable through
  this API.
- Control values are passed through the OneLua mapping; PPSSPP may report
  unavailable values without raising.

## Related

- [`usb`](Module-usb) — mass storage, mutually exclusive with the camera.
- [`image`](Module-image) — draw and save camera frames.
- [`screen`](Module-screen) — present the preview.
- [Hardware Test Menu](Hardware-Test-Menu) — camera test.
