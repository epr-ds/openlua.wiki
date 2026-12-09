# `draw`

[← Modules](Modules) · [API Reference](API-Reference)

Immediate-mode 2D primitives drawn through the PSP GE: lines, outlined and
filled rectangles, batched rectangles, gradient rectangles, circles and text
through the default font. Every function draws into the current frame; call
`screen.flip()` (or `amg.update()` for a 3D frame) to present it.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `draw` |
| **Source** | `engine/gfx/draw.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`screen`](Module-screen), [`color`](Module-color), [`font`](Module-font), [`image`](Module-image) |

## Quick start

```lua
screen.clear(color.new(8, 12, 24))

draw.rect(8, 8, 464, 256, color.white)
draw.fillrect(16, 16, 120, 20, color.new(40, 80, 140))
draw.line(16, 48, 464, 48, color.gray)
draw.circle(400, 200, 40, color.cyan, 48)
draw.gradrect(16, 220, 448, 40, color.red, color.yellow, color.green, color.blue)

screen.flip()
```

All primitives use flat shading and direct GE submission; colours keep their
alpha so translucent shapes blend over what was drawn earlier.

## Function reference

### `draw.line(x1, y1, x2, y2, color)`

Draws a one-pixel line from `(x1, y1)` to `(x2, y2)`.

**Returns:** nothing.

### `draw.rect(x, y, w, h, color)`

Draws an outlined rectangle with its top-left corner at `(x, y)`.

**Returns:** nothing.

### `draw.fillrect(x, y, w, h, color)`

Draws a filled rectangle. Negative or zero sizes draw nothing useful; keep
`w` and `h` positive.

**Returns:** nothing.

### `draw.fillrects(rects [, count])`

Draws many filled rectangles from one flat array. Each rectangle uses five
consecutive entries in `x, y, w, h, color` order:

```lua
local strips = {}
for i = 1, 60 do
    strips[#strips + 1] = 10
    strips[#strips + 1] = 10 + i * 3
    strips[#strips + 1] = 200
    strips[#strips + 1] = 2
    strips[#strips + 1] = color.new(30 + i * 3, 80, 160, 180)
end
draw.fillrects(strips)
```

`count` limits how many rectangles are drawn from the array; it defaults to
`#rects / 5`. Each entry draws exactly like `draw.fillrect`, in array order.
This is the fast path for scanlines, radar strips and tile effects that would
otherwise cross the Lua/C boundary once per rectangle.

**Returns:** nothing.

### `draw.gradrect(x, y, w, h, tl [, tr [, br [, bl]]])`

Draws a filled rectangle with one ABGR colour per corner:

| Argument | Corner | Default |
|---|---|---|
| `tl` | top-left | required |
| `tr` | top-right | `tl` |
| `br` | bottom-right | `tr` |
| `bl` | bottom-left | `tl` |

```lua
-- Vertical fade: red at the top, blue at the bottom
draw.gradrect(0, 0, 480, 272, color.red, color.red, color.blue, color.blue)
```

An all-transparent call draws nothing. Interpolation happens per corner across
the quad, so the result is a smooth four-corner gradient rather than two
independent ramps.

**Returns:** nothing.

### `draw.circle(x, y, radius, color [, sections])`

Draws an outlined circle centred on `(x, y)`. `sections` controls the polygon
approximation and defaults to `30`; larger values are smoother and cost more
vertices.

```lua
draw.circle(240, 136, 80, color.white, 64)
```

**Returns:** nothing.

### `draw.print(x, y, text [, color])`

Draws `text` with the current default font at scale `1.0`. The optional colour
is an ABGR tint and defaults to opaque white. There is no size, shadow or
alignment argument here; use `screen.print` for those.

```lua
local endX = draw.print(16, 250, "draw.print", color.yellow)
```

**Returns:** the final cursor X as an integer, matching `screen.print`.

## Colour and alpha

- Colours are ABGR words built with [`color.new`](Module-color).
- The renderer preserves the alpha byte supplied by the caller, so
  `draw.fillrect(0, 0, 480, 272, color.new(0, 0, 0, 140))` is a dimmer over
  the scene.
- A colour with a zero alpha byte but non-zero RGB is promoted to opaque for
  backward compatibility. A fully zero word stays fully transparent.
- Primitives are drawn in call order with normal alpha blending. There is no
  depth buffer in 2D mode.

## Notes and limits

- `draw` has no filled circle, arc, polygon, rounded rectangle or thick-line
  helper. Compose those from `fillrect`, `line` and `circle`, or draw them into
  an [`image`](Module-image) surface and blit it.
- `draw.text` does not exist; text belongs to `screen.print`, `font.print`,
  `sfont.print` and `draw.print`.
- `draw.fillrects` reads `count` entries, but if `count` is negative or larger
  than the array it draws the whole array (the C side clamps only when
  `0 <= count < entries`). Keep the array length a multiple of five.
- Primitives are subject to the current GE state. After `amg.begin`, switch
  back with `amg.mode2d(1)` before drawing the HUD or menus.
- Nothing here allocates a handle, so there is no cleanup call.

## Related

- [`screen`](Module-screen) — clear, flip and text.
- [`color`](Module-color) — ABGR colours and named constants.
- [`image`](Module-image) — off-screen surfaces and sprites.
- [`font`](Module-font) — text metrics and glyph drawing.
