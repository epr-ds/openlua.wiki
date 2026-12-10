# `model3d`

[← Modules](Modules) · [API Reference](API-Reference)

Wavefront OBJ/MTL models for OpenLua's 3D subset. The parser triangulates
polygons as fans and batches faces per material; the GE renderer draws them
with depth testing.

| | |
|---|---|
| **Status** | Implemented (subset) |
| **Global** | `model3d` |
| **Source** | `engine/3d/model3d.c`, `engine/3d/obj.c` |
| **Verification** | Host-tested; PPSSPP-verified; PSP-1000 batch covers the API, no visual 3D capture |
| **Related** | [`amg`](Module-amg), [`cam3d`](Module-cam3d), [`texture3d`](Module-texture3d) |

## Quick start

```lua
local camera = cam3d.new()
local model = model3d.load("assets/3d/cube.obj")
assert(model)

cam3d.position(camera, { 0, 1.5, 5 })
cam3d.eye(camera, { 0, 0, 0 })
cam3d.set(camera)

local angle = 0

while true do
    screen.clear(color.new(8, 10, 24))
    amg.begin()

    angle += 1
    model3d.rotation(model, 0, { 0, angle, 0 })
    model3d.render(model, __ALL)

    amg.mode2d(1)
    screen.print(8, 8, "objects: " .. model3d.countobj(model))
    amg.update()
end
```

## Function reference

### `model3d.load(path [, css])`

Parses a Wavefront OBJ and its `mtllib` MTL file.

Supported data:

- positions and `vt` texture coordinates;
- `o`/`g` object grouping (a single implicit object is created when absent);
- `usemtl`, `Kd`, `d` and `map_Kd` materials;
- polygon faces, triangulated as fans.

`map_Kd` is resolved relative to the MTL file and loaded as a
[`texture3d`](Module-texture3d) texture. The optional `css` animation argument
is accepted but ignored; OBJ/MTL animation is not implemented.

**Returns:** a 1-based model handle. Raises on a missing/invalid file, a parse
error or when model slots are full.

### `model3d.countobj(model)`

**Returns:** the number of objects (`o`/`g` groups) in the model. A file with
no grouping has one implicit object.

### `model3d.render(model, draw_type [, object])`

Submits the model's geometry with depth testing.

| Argument | Meaning |
|---|---|
| `draw_type` | `__FRONT` (0), `__TRANS` (1) or `__ALL` (2); default `__ALL` |
| `object` | Optional 0-based object selector |

Object selection:

- `object >= 0` renders only that object; an index beyond the model raises.
- `object < 0` skips that object: `-1` skips object 0, `-2` skips object 1, and
  so on.
- Omitting `object` renders all objects. Passing an explicit `nil` third
  argument raises instead; leave the argument out.

All three `draw_type` values currently draw identically: every batch uses one
depth-tested pass. There is no separate transparent pass or back-face sorting.

**Returns:** nothing.

### `model3d.rotation(model, object, {x, y, z})`

Sets object rotation in degrees. Rotation is applied X, then Y, then Z before
scaling.

**Returns:** nothing.

### `model3d.getrotation(model, object)`

**Returns:** a table `{ x, y, z }`.

### `model3d.position(model, object, {x, y, z})`

Sets the object's world position in world units.

**Returns:** nothing.

### `model3d.getposition(model, object)`

**Returns:** a table `{ x, y, z }`.

### `model3d.scaling(model, object, {x, y, z})`

Sets the object's scale. The default is `1, 1, 1`.

**Returns:** nothing.

### `model3d.getscaling(model, object)`

**Returns:** a table `{ x, y, z }`.

### `model3d.free(model)`

Frees the parsed geometry, batches and material references.

**Returns:** nothing. Freeing an invalid handle raises through the handle
validator.

## Object ids

Object ids are **0-based** and follow the OBJ `o`/`g` order. The implicit object
in an ungrouped file is id `0`.

```lua
for i = 0, model3d.countobj(model) - 1 do
    model3d.rotation(model, i, { 0, i * 15, 0 })
end
```

## Materials and textures

- `mtllib` loads the MTL relative to the OBJ file.
- `map_Kd` loads the diffuse texture relative to the MTL file.
- Faces with the same material are batched together.
- `texture3d.setcustom(model, object, slot, tex)` overrides the whole object's
  texture; `slot` is accepted but ignored.
- `texture3d.filter(model [, object], filter)` selects near/linear filtering.

## Vector tables

Position, rotation and scaling accept either form:

```lua
model3d.position(model, 0, { 0, 1, 0 })
model3d.position(model, 0, { x = 0, y = 1, z = 0 })
```

Missing components default to `0` for position/rotation and `1` for scaling.

## Limitations

| Area | Status |
|---|---|
| Lighting and materials/lights | Not registered |
| Animation (`css`), skinning, morph targets | Argument accepted, ignored |
| Transparent face sorting | Not implemented; one depth-tested pass |
| `__FRONT`/`__TRANS` distinctions | Accepted; drawn the same as `__ALL` |
| OBJ normals, multiple UV sets, smoothing groups | Normals/smoothing unused |
| VRAM placement | Accepted; textures stay in RAM |
| Texture coordinate scrolling | `texture3d.trans` stored but not applied |
| Real PSP hardware | PSP-1000 batch covers the API; no visual 3D capture |

## Notes and limits

- `model3d.load` raises on failure rather than returning `nil`.
- The `css` argument is for OneLua source compatibility only.
- Nearly all model work happens at load time; rendering walks prepared batches.
- `model3d.free` does not free textures loaded from `map_Kd`; use
  `texture3d.free`/`texture3d.finish` for those.
- Call `amg.begin()` before rendering and `amg.update()` to present. Switch to
  2D with `amg.mode2d(1)` before HUD drawing.
- The renderer is a static-model subset: no skeletal animation, no lighting,
  no shadows and no per-face transparency sorting.

## Related

- [`amg`](Module-amg) — scene begin/update and fog.
- [`cam3d`](Module-cam3d) — camera setup.
- [`texture3d`](Module-texture3d) — textures and material overrides.
- [API Reference](API-Reference) — conventions and module index.
