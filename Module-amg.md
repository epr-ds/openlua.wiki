# `amg`

[← Modules](Modules) · [API Reference](API-Reference)

Scene control for OpenLua's 3D subset. `amg` owns the 2D/3D state switch,
perspective, render style and fog. Models are drawn with `model3d`; `amg`
decides when a frame is 3D and when the HUD can use 2D calls again.

| | |
|---|---|
| **Status** | Implemented (subset) |
| **Global** | `amg` |
| **Source** | `engine/3d/amg.c`, `engine/gfx/gfx3d.c` |
| **Verification** | Host-tested; PPSSPP-verified; PSP-1000 batch covers the API, no visual 3D capture |
| **Related** | [`cam3d`](Module-cam3d), [`model3d`](Module-model3d), [`texture3d`](Module-texture3d), [`screen`](Module-screen) |

## Quick start

```lua
local camera = cam3d.new()
cam3d.position(camera, { 0, 1.5, 5 })
cam3d.eye(camera, { 0, 0, 0 })
cam3d.set(camera)

local model = model3d.load("assets/cube.obj")

while true do
    screen.clear(color.new(8, 10, 24))
    amg.begin()
    model3d.render(model, __ALL)
    amg.mode2d(1)                 -- required before screen.print/draw/image
    screen.print(8, 8, "HUD")
    amg.update()                  -- present the 3D frame
end
```

## Function reference

### `amg.init()`

Marks the 3D subsystem as initialised and applies the stored perspective,
render style and fog. `amg.begin()` calls this automatically if needed, so
explicit `init` is optional.

**Returns:** nothing.

### `amg.begin()`

Starts a 3D scene: enables depth testing, clamps depth to the far plane, clears
the depth buffer and applies the current camera. Call it once per 3D frame
before submitting models.

`amg.begin` does not clear the colour buffer. Use `screen.clear(color)` to
choose the frame's background colour; the flip consumes it.

**Returns:** nothing.

### `amg.mode2d(state)`

Switches rendering state.

| `state` | Effect |
|---|---|
| `0` or `false` | Back to 3D state |
| `1` or `true` | Disable depth, restore 2D state |

Call `amg.mode2d(1)` before `screen.print`, `draw.*`, `image.*` or
`splash.*` in a 3D frame. Call `amg.mode2d(0)` before submitting more 3D
geometry.

**Returns:** nothing.

### `amg.update()`

Presents the 3D frame on PSP. This is the 3D equivalent of `screen.flip()`;
**do not call both** for the same frame. The PSP pass pumps audio (a no-op
there because audio runs on its own output thread) and presents the GE scene.
Host builds do not implement 3D presentation, so `amg.update()` returns
immediately.

**Returns:** nothing.

### `amg.finish()`

Leaves 3D mode and restores the 2D defaults. Call it when a scene ends or
before a blocking 2D operation such as `osk.init` or `splash.show`.

**Returns:** nothing.

### `amg.perspective(fov)`

Sets the field of view in degrees. Valid range is `10..170`; values outside it
raise an error.

```lua
amg.perspective(60)
```

**Returns:** nothing.

### `amg.renderstyle(style)`

Selects the primitive style used by the renderer:

| Constant | Value | Meaning |
|---|---|---|
| `__POINTS` | 0 | Points |
| `__LINES` | 1 | Lines |
| `__TRIANGLES` | 2 | Triangles (default) |

Values are clamped to `0..2`.

**Returns:** nothing.

### `amg.fog(near, far, color)`

Enables linear fog. `near` and `far` are world distances; `far` must be greater
than `near`. `color` is an ABGR colour.

```lua
amg.fog(8, 60, color.new(8, 10, 24))
```

### `amg.fog()`

Disables fog.

**Returns:** nothing.

### `amg.quality(q)`

Stores a quality value for OneLua source compatibility. It has no visual effect
in this build.

**Returns:** nothing.

## Global constants

The 3D constants are registered as globals:

| Constant | Value | Constant | Value |
|---|---|---|---|
| `__8888` | 0 | `__NEAR` | 0 |
| `__4444` | 1 | `__LINEAR` | 1 |
| `__5551` | 2 | `__ENV` | 0 |
| `__5650` | 3 | `__COORDS` | 1 |
| `__RAM` | 0 | `__DIRECTIONAL` | 0 |
| `__VRAM` | 1 | `__POINT` | 1 |
| `__POINTS` | 0 | `__SPOT` | 2 |
| `__LINES` | 1 | `__BOX` | 0 |
| `__TRIANGLES` | 2 | `__SPHERE` | 1 |
| `__FRONT` | 0 | `__CONE` | 2 |
| `__TRANS` | 1 | `__CYLINDER` | 3 |
| `__ALL` | 2 | `__CONVEX` | 4 |

Texture-mode, light-type and collision-shape constants exist for source
compatibility, but the corresponding lighting and collision functions are not
registered. There are no raytracing or screenshot constants in this module.

## Frame pattern

```lua
screen.clear(color.new(8, 10, 24))  -- background for the next flip
amg.begin()                         -- depth on, camera applied
model3d.render(model, __ALL)
amg.mode2d(1)                       -- HUD can use 2D calls
screen.print(8, 8, "HUD")
amg.update()                        -- present once
```

Do not call `amg.begin` twice without an `amg.update`/`amg.finish`, and do not
call `screen.flip` in the same frame as `amg.update`.

## Notes and limits

- This is a deliberately small subset. Lighting, materials, raytracing,
  collision, culling helpers and screenshots are not registered.
- `amg.quality` is stored only; it does not change texture format or render
  quality.
- Fog is linear and applies to triangles submitted after it is enabled.
- The renderer uses one depth-tested pass. There is no separate transparent
  pass or back-face sorting; see [`model3d`](Module-model3d).
- `amg.mode2d(1)` must be called before any 2D HUD drawing, and
  `amg.mode2d(0)` before resuming 3D geometry in the same frame.
- `amg.finish()` is the clean exit; splash and OSK restore 2D state themselves,
  but calling `finish` first makes the intent explicit.
- The subset was checked with a textured rotating cube and a 2D sfont
  regression in PPSSPP; the PSP-1000 batch covers the API, but no visual 3D
  capture is recorded.

## Related

- [`cam3d`](Module-cam3d) — camera handles and `set`.
- [`model3d`](Module-model3d) — OBJ/MTL models.
- [`texture3d`](Module-texture3d) — 3D textures and 2D texture blits.
- [`screen`](Module-screen) — 2D present and text.
- [API Reference](API-Reference) — conventions and module index.
