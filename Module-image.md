# `image`

[← Modules](Modules) · [API Reference](API-Reference)

Load, create and draw bitmap surfaces. An `image` value is a garbage-collected
surface with its own transform state (flip, rotation, scale, pivot, tint and
z-index) that is applied to later blits. Module-call and method-call forms are
equivalent:

```lua
image.getw(img)     -- module form
img:getw()          -- method form
```

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `image` |
| **Source** | `engine/img/image.c`, `engine/gfx/gfx.c` |
| **Verification** | Host-tested; PPSSPP-verified; PSP-1000 batch covers the API, visual transform check pending |
| **Related** | [`screen`](Module-screen), [`draw`](Module-draw), [`color`](Module-color), [`map`](Module-map) |

## Quick start

```lua
local hero = image.load("assets/hero.png")
local sheet = image.load("assets/walk.png", 32, 48)

image.blit(hero, 100, 80)
image.blitsprite(sheet, 140, 80, 0)

image.scale(hero, 2.0)
image.rotate(hero, 15)
image.tint(hero, color.new(255, 180, 180))
image.blit(hero, 240, 136)
image.reset(hero)
```

## Loading and creating

### `image.load(path [, mask])`

Decodes a PNG, JPEG, BMP or GIF into a surface. `mask` is an optional ABGR/RGB
colour; every source pixel whose RGB matches it becomes transparent (alpha
zero). Use it for legacy sprite sheets with a magenta or solid-colour
background.

**Returns:** an image handle. Raises a Lua error if the file cannot be decoded.

### `image.load(path, frameW, frameH [, mask])`

Decodes the image and splits it into a `frameW` x `frameH` sprite grid. Frames
are numbered from `0` in left-to-right, top-to-bottom order. Sheet columns are
`img.w / frameW`; rows follow from the surface height.

```lua
local sheet = image.load("assets/char.png", 24, 32)
image.blitsprite(sheet, x, y, frame)
```

**Returns:** an image handle. Raises if the file cannot be decoded. The frame
arguments are type-checked, but zero or negative values are silently ignored
and leave the surface as a single frame.

### `image.loadv(path [, ...])`

Alias for `image.load`; accepts the same arguments.

### `image.new(w, h [, color])`

Creates a blank surface, optionally filled with an ABGR colour. The default
fill is transparent (`0`).

```lua
local canvas = image.new(160, 90, color.new(20, 30, 50))
```

**Returns:** an image handle. Raises if the size is invalid.

### `image.copy(img)`

Clones the surface and its pixels. The clone starts with the source's current
transform state copied as stored on the surface.

**Returns:** a new image handle.

### `image.save(img, path)`

Writes the surface as a PNG.

**Returns:** `true` on success; raises if the file cannot be written.

## Drawing

### `image.blit(img, x, y [, alpha])`

Draws the whole surface (or its first frame for a sheet) at `(x, y)`.
`alpha` is `0..255` and defaults to `255`; it multiplies the surface tint
alpha.

### `image.blit(img, x, y, sx, sy, w, h [, alpha])`

Draws a source rectangle from the surface. Source coordinates are pixels from
the surface origin. A flipped surface mirrors the selected cell in place.

### `image.blitsprite(img, x, y, frame [, alpha])`

Draws one frame of a sheet loaded with `frameW`/`frameH`. `frame` is 0-based.
For a surface without a frame size, frame `0` draws the whole surface.

### `image.clear(img, color)`

Fills the entire surface with an ABGR colour, replacing every pixel including
alpha.

### `image.pixel(img, x, y)`

Reads a pixel and returns its ABGR value.

### `image.pixel(img, x, y, color)`

Writes a pixel. Returns nothing. Out-of-range coordinates are ignored by the
surface layer rather than raising.

## Transform state

Transforms are stored on the surface and apply to every later blit until reset.
Scale, rotation, flip, pivot and tint compose into one quad.

| Function | Description |
|---|---|
| `image.fliph(img [, set])` | Set horizontal flip; omit `set` to toggle. `image.flipx` is an alias. |
| `image.flipv(img [, set])` | Set vertical flip; omit `set` to toggle. `image.flipy` is an alias. |
| `image.rotate(img, degrees)` | Set rotation in degrees. |
| `image.scale(img, uniform)` | Set the same scale on both axes. |
| `image.scale(img, sx, sy)` | Set per-axis scale. |
| `image.resize(img, w, h)` | OneLua form: request a target draw size. Implemented as `w / img.w` and `h / img.h` scale factors. |
| `image.pivot(img [, x, y])` | Set the rotation pivot. With no coordinates, reset to the current frame centre. |
| `image.zindex(img [, z])` | Get/set the depth value passed to the GE. |
| `image.tint(img [, abgr])` | Get/set colour modulation. `0xFFFFFFFF` means no tint; tint alpha multiplies blit alpha. |
| `image.center(img [, ox, oy])` | Set a draw offset. With no coordinates, offsets by negative half the surface size. |
| `image.reset(img)` | Reset flips, angle and centre offset. |

### Flip behaviour

The explicit `set` argument is an OpenLua extension. OneLua's
`image.fliph(img)` takes no argument and always toggles, which is still the
default here. Because the flag is state on the handle, set it immediately
before each draw when the same handle is used for both facings:

```lua
image.fliph(sheet, 0)
image.blit(sheet, x, y, sx, sy, w, h)   -- right-facing cell
image.fliph(sheet, 1)
image.blit(sheet, x, y, sx, sy, w, h)   -- same cell, mirrored
```

Flips also apply to sub-rectangle blits, so a sheet only needs its right-facing
frames; the opposite facing can be derived at draw time. This is the
recommended replacement for baking a second `_left` sheet.

### Reset semantics

`image.reset` clears flips, angle and centre offset only. It does **not** reset
scale, tint, pivot or z-index. Reset those explicitly if a sprite should return
to its native size and colour:

```lua
image.reset(img)
image.scale(img, 1, 1)
image.tint(img, 0xFFFFFFFF)
image.pivot(img)                 -- back to frame centre
image.zindex(img, 0)
```

## Size queries

| Function | Returns |
|---|---|
| `image.getw(img)` | Logical surface width |
| `image.geth(img)` | Logical surface height |
| `image.getrealw(img)` | Power-of-two padded texture width |
| `image.getrealh(img)` | Power-of-two padded texture height |

The logical size is what the source image contains; the real size is the
allocated texture size. Use `getw`/`geth` for layout and `getrealw`/`getrealh`
when reasoning about texture memory or UV bounds.

## Sprite sheets

A sheet is a normal surface plus `frameW`/`frameH` metadata. Frame numbering is:

```
frame 0  frame 1  frame 2  ...
frame N  frame N+1 ...
```

where `N = img.w / frameW`. `image.blitsprite` computes the source cell from
the frame index and draws it with the current transform state. A frame index
beyond the sheet wraps because the C side uses modulo columns and rows; keep
indices in range to avoid accidental repeats.

## Notes and limits

- Image values are userdata with a `__gc` metamethod. Dropping the last Lua
  reference frees the surface; there is no explicit `image.free`.
- `image.load` raises on a missing or undecodable file. `font.load` and the
  read-only PBP helpers are the documented `nil`-on-failure exceptions.
- Surfaces are repacked/uploaded as GE textures as needed. Sheets and large
  images are subject to the PSP texture limit; the SFont/image atlas path keeps
  widths at or below 512 pixels.
- `image.scale` and `image.resize` do not resample the stored pixels; they
  change the scale factors used at draw time. `image.copy` copies the stored
  pixels.
- Transforms are per surface, not per draw call. Reset or overwrite them before
  drawing a different logical sprite from the same handle.
- Transform composition is covered by `test/host/test_transform.c` and PPSSPP;
  the PSP-1000 batch exercises the API, but a dedicated visual transform check
  is still pending.
- `image.save` writes a PNG using the surface's current pixels, not the
  transformed appearance on screen.

## Related

- [`screen`](Module-screen) — frame clear/present.
- [`draw`](Module-draw) — primitives for effects that do not need a surface.
- [`color`](Module-color) — tints and mask values.
- [`map`](Module-map) — tilemaps that draw from a tileset image.
- [`cam`](Module-cam) and [`game`](Module-game) — create ordinary image handles.
