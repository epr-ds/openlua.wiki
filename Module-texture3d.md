# `texture3d`

[← Modules](Modules) · [API Reference](API-Reference)

Textures for OpenLua's 3D subset. A `texture3d` value owns a decoded ABGR
surface and can be used as a model material or drawn as a 2D sprite after
`amg.mode2d(1)`.

| | |
|---|---|
| **Status** | Implemented (subset) |
| **Global** | `texture3d` |
| **Source** | `engine/3d/texture3d.c` |
| **Verification** | Host-tested; PPSSPP-verified; PSP-1000 batch covers the API |
| **Related** | [`model3d`](Module-model3d), [`amg`](Module-amg), [`image`](Module-image) |

## Quick start

```lua
local tex = texture3d.load("assets/3d/checker.png")

texture3d.filter(model, __LINEAR)
texture3d.setcustom(model, 0, 0, tex)
texture3d.quality(tex, __8888)

amg.begin()
model3d.render(model, __ALL)
amg.update()
```

## Function reference

### `texture3d.load(path [, location])`

Loads a PNG into an ABGR surface. Each side must be **512 pixels or less**;
power-of-two dimensions are not required. `location` is `__RAM` (`0`, default)
or `__VRAM` (`1`) and is recorded for OneLua parity. Both requests upload from
the same RAM surface.

**Returns:** a 1-based texture handle. Raises on a missing/undecodable file or
an oversized image.

```lua
local tex = texture3d.load("assets/3d/grass.png", __RAM)
```

### `texture3d.new(width, height [, location])`

Creates a blank texture with the given dimensions, both `1..512`. The surface
starts transparent.

**Returns:** a texture handle. Raises for an invalid size or when texture slots
are full.

### `texture3d.setcustom(model, object, slot, texture)`

Replaces the material texture for a model object. `slot` is accepted but
currently ignored: the override applies to the whole object. `object` is
0-based.

**Returns:** nothing. Raises for an invalid model, object or texture.

### `texture3d.filter(model [, object], filter)`

Sets the texture filter for a model object, or for every object when `object`
is omitted. `filter` is `__NEAR` (`0`) or `__LINEAR` (`1`); values are clamped.

```lua
texture3d.filter(model, __NEAR)       -- all objects
texture3d.filter(model, 0, __LINEAR)  -- object 0 only
```

**Returns:** nothing. Raises for an invalid model or object.

### `texture3d.quality(texture, quality)`

Stores a quality value (`__8888`, `__4444`, `__5551`, `__5650`) for OneLua
source compatibility. Pixels remain ABGR 8888 in this build.

**Returns:** nothing.

### `texture3d.position(texture, x, y)`

Sets the 2D draw position used by `texture3d.draw`.

**Returns:** nothing.

### `texture3d.scaling(texture, sx, sy)`

Sets the 2D draw scale used by `texture3d.draw`. The defaults are `1, 1`.

**Returns:** nothing.

### `texture3d.trans(texture, u, v)`

Stores a texture-coordinate translation for OneLua parity. It is **not applied**
by `texture3d.draw` in this build.

**Returns:** nothing.

### `texture3d.setframes(texture, frames)`

Sets the number of horizontal frame rows in the texture. `frames` is clamped to
`1..64`; if the current frame is now out of range it resets to `0`.

**Returns:** nothing.

### `texture3d.frame(texture, index)`

Selects the current frame row, clamped to `0..frames-1`.

**Returns:** nothing.

### `texture3d.draw(texture)`

Draws the current frame as a normal 2D sprite using `position`, `scaling` and
the current frame row. Call it after `amg.mode2d(1)`; it is subject to the usual
2D state.

Frame rows divide the texture height equally:

```
frame 0: y = 0
frame 1: y = h / frames
...
```

**Returns:** nothing. Raises for an invalid texture or missing surface.

### `texture3d.free(texture)`

Frees the surface and the handle slot. Freeing an invalid handle is a no-op.

**Returns:** nothing.

### `texture3d.finish()`

Frees every live 3D texture. Useful for teardown or a full 3D scene reset.

**Returns:** nothing.

## Usage with models

```lua
local model = model3d.load("assets/3d/crate.obj")
local crate = texture3d.load("assets/3d/crate.png")

texture3d.setcustom(model, 0, 0, crate)   -- object 0, slot ignored
texture3d.filter(model, __LINEAR)

amg.begin()
model3d.render(model, __ALL)
amg.update()
```

`model3d.load` also loads `map_Kd` textures from the MTL file. `setcustom`
overrides the material texture for the selected object.

## Texture limits

- Maximum size is **512 x 512** per side, the PSP GE texture limit used by the
  other image modules.
- Non-power-of-two sizes are accepted.
- Pixels are stored and uploaded as ABGR 8888. `quality` does not repack to
  4444/5551/5650.
- `location = __VRAM` is recorded but does not change placement in this build;
  both locations use the RAM surface.
- The texture slot table has a fixed capacity; `texture3d.new`/`load` raise when
  it is full.

## Notes and limits

- `texture3d.load` raises on failure; unlike `font.load`, it does not return
  `nil`.
- `trans` is stored but not applied. There is no UV scrolling, wrapping mode or
  animation timing API.
- `setcustom` ignores the slot argument; it replaces the whole object's
  material texture.
- `texture3d.draw` is a 2D operation, not a model draw. For 3D, assign the
  texture to a model and render the model.
- `texture3d.finish` invalidates every handle, including textures still held by
  models. Reassign or reload before rendering again.
- The 3D subset was checked visually in PPSSPP; the PSP-1000 batch covers the
  API, but no visual 3D capture is recorded.

## Related

- [`model3d`](Module-model3d) — OBJ/MTL models and material batches.
- [`amg`](Module-amg) — scene state and the 2D/3D switch.
- [`image`](Module-image) — general 2D surfaces and transforms.
- [API Reference](API-Reference) — conventions and module index.
