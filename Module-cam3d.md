# `cam3d`

[← Modules](Modules) · [API Reference](API-Reference)

Camera handles for OpenLua's 3D subset. A camera stores position, look-at eye,
up vector and scene rotation. `cam3d.set` copies that state into the GE
renderer; editing a camera afterwards does not affect the current frame until
the next `set`.

| | |
|---|---|
| **Status** | Implemented (subset) |
| **Global** | `cam3d` |
| **Source** | `engine/3d/cam3d.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`amg`](Module-amg), [`model3d`](Module-model3d), [`texture3d`](Module-texture3d) |

## Quick start

```lua
local camera = cam3d.new()              -- position (0, 0, 6), eye (0, 0, 0)
cam3d.position(camera, { x = 0, y = 1.5, z = 5 })
cam3d.eye(camera, { 0, 0, 0 })
cam3d.rotation(camera, { 0, 0, 0 })
cam3d.set(camera)

amg.begin()
model3d.render(model, __ALL)
amg.update()
```

## Function reference

### `cam3d.new()`

Creates a camera. The default state is:

| Field | Default |
|---|---|
| Position | `(0, 0, 6)` |
| Eye / look-at | `(0, 0, 0)` |
| Up | `(0, 1, 0)` |
| Rotation | `(0, 0, 0)` |

**Returns:** a 1-based integer camera handle. Up to 16 cameras can exist at
once; creating more raises `camera slots full`.

### `cam3d.position(cam, {x, y, z})`

Sets the camera position in world units.

**Returns:** nothing.

### `cam3d.eye(cam, {x, y, z})`

Sets the look-at target.

**Returns:** nothing.

### `cam3d.up(cam, {x, y, z})`

Sets the up vector. Keep it non-parallel to the view direction to avoid a
degenerate view matrix.

**Returns:** nothing.

### `cam3d.rotation(cam, {x, y, z})`

Sets scene rotation in degrees. Rotation is applied with the camera so a model
can be turned without moving the eye.

**Returns:** nothing.

### `cam3d.set(cam)`

Copies the camera's position, eye, up and rotation into the GE renderer. Call
this after editing and before submitting the frame.

**Returns:** nothing.

### `cam3d.free(cam)`

Releases the camera slot. The handle becomes invalid.

**Returns:** nothing. Freeing an invalid handle raises through the handle
validator.

## Vector forms

Every vector argument accepts either an array or a named-field table:

```lua
cam3d.position(camera, { 0, 1.5, 5 })
cam3d.position(camera, { x = 0, y = 1.5, z = 5 })
```

Missing components default to `0` (and the initial up vector defaults to
`(0, 1, 0)`). Extra fields are ignored.

## Typical frame

```lua
cam3d.position(camera, { 0, 2, 6 })
cam3d.eye(camera, { 0, 0, 0 })
cam3d.set(camera)              -- apply before 3D drawing

amg.begin()
model3d.render(model, __ALL)
amg.mode2d(1)
screen.print(8, 8, "camera")
amg.update()
```

`set` is a copy, not a live binding. If a system changes the camera every
frame, call `set` every frame after the change.

## Notes and limits

- Cameras are plain integer handles, not userdata. There is no automatic
  finalizer; call `cam3d.free`.
- The maximum is 16 live cameras.
- There is no projection matrix, near/far plane, orthographic mode or
  quaternion API. Perspective is controlled by [`amg.perspective`](Module-amg).
- `rotation` rotates the scene around the camera; it is not an orbit control.
- Editing a camera after `set` does not retroactively change already submitted
  geometry.
- Vector components are read with `lua_tonumber`; strings that Lua can coerce
  are accepted, but pass numbers for clarity.
- Freeing the active camera does not reset the GE state; call `cam3d.set` with
  another camera or `amg.finish`.

## Related

- [`amg`](Module-amg) — scene begin/update, perspective and fog.
- [`model3d`](Module-model3d) — models rendered with the camera.
- [`texture3d`](Module-texture3d) — textures used by models.
- [API Reference](API-Reference) — conventions and module index.
