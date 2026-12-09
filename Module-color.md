# `color`

[← Modules](Modules) · [API Reference](API-Reference)

Build the 32-bit colours used by every drawing, image-tint, text and 3D API in
OpenLua. Colours are **ABGR** integers written `0xAABBGGRR`: the alpha byte is
highest and the red byte is lowest. Red, green and blue stay in that byte order
even though the word is called ABGR.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `color` |
| **Source** | `engine/core/color.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`draw`](Module-draw), [`screen`](Module-screen), [`image`](Module-image), [`amg`](Module-amg) |

## Quick start

```lua
local sky   = color.new(28, 40, 72)          -- alpha defaults to 255
local shade = color.new(0, 0, 0, 140)        -- translucent black
local warm  = color.new(255, 210, 160)

screen.clear(sky)
draw.fillrect(16, 16, 200, 32, shade)
screen.print(24, 24, "OpenLua", 1.0, warm)
screen.flip()
```

## Function reference

### `color.new(r, g, b [, a])`

Builds an ABGR colour from four channel values.

| Argument | Type | Meaning |
|---|---|---|
| `r` | number | Red, `0..255` |
| `g` | number | Green, `0..255` |
| `b` | number | Blue, `0..255` |
| `a` | number | Alpha, `0..255`; optional, defaults to `255` (opaque) |

**Returns:** one integer colour word.

Each channel is masked to its low eight bits, so a channel value outside
`0..255` wraps rather than raising. Fractional values are truncated by
`luaL_checkinteger`. Use `color.new` instead of assembling hex words by hand;
the byte order is easy to get backwards.

## Named colours

The table also exposes pre-built colours, all fully opaque except
`transparent`:

| Name | RGBA | Notes |
|---|---|---|
| `color.transparent` | `0, 0, 0, 0` | Fully transparent |
| `color.black` | `0, 0, 0, 255` | |
| `color.white` | `255, 255, 255, 255` | |
| `color.red` | `255, 0, 0, 255` | |
| `color.green` | `0, 255, 0, 255` | |
| `color.blue` | `0, 0, 255, 255` | |
| `color.yellow` | `255, 255, 0, 255` | |
| `color.cyan` | `0, 255, 255, 255` | |
| `color.magenta` | `255, 0, 255, 255` | |
| `color.orange` | `255, 128, 0, 255` | |
| `color.gray` / `color.grey` | `128, 128, 128, 255` | Both spellings |
| `color.lightgray` / `color.lightgrey` | `192, 192, 192, 255` | Both spellings |
| `color.darkgray` / `color.darkgrey` | `64, 64, 64, 255` | Both spellings |

### `color.loadpalette()`

Accepted for OneLua source compatibility and does nothing. OpenLua colours are
already concrete ABGR values, so there is no palette lookup to install.

**Returns:** nothing.

## Alpha and blending

- An alpha of `255` is opaque; `0` is fully transparent.
- `draw.*` primitives and `image.blit` accept alpha in the colour/tint and
  blend translucent pixels over the scene.
- A colour word with a zero alpha byte but non-zero RGB is treated as an
  old-style opaque colour by the primitive renderer. A completely zero word
  (`0`) therefore stays fully transparent.
- The tint alpha of an image multiplies the alpha passed to `image.blit`.
- `screen.clear` and `screen.setcolor` store the whole ABGR word, so the clear
  colour and default text tint can be translucent.

## ABGR by hand

If you do need a literal, the layout is:

```
0xAABBGGRR
  │ │ │ └─ red   (bits 0..7)
  │ │ └─── green (bits 8..15)
  │ └───── blue  (bits 16..23)
  └─────── alpha (bits 24..31)
```

```lua
local red   = 0xFF0000FF        -- opaque red
local green = 0xFF00FF00        -- opaque green
local blue  = 0xFFFF0000        -- opaque blue
assert(red   == color.new(255, 0, 0))
assert(green == color.new(0, 255, 0))
assert(blue  == color.new(0, 0, 255))
```

## Notes and limits

- Colours are plain Lua integers; they are not handles and need no cleanup.
- `color.new` is the only constructor. There is no HSV/HSL helper or palette
  index in this build.
- Named colours are read/write table fields. Reassigning `color.white` changes
  it for every later caller that reads the field; save a local copy if another
  script or module might overwrite it.
- The PSP GE expects the same ABGR order, so a colour can be passed directly to
  `draw.*`, image tints, `screen.setcolor`, `amg.fog` and 3D texture tints.

## Related

- [`screen`](Module-screen) — clear colour and default text tint.
- [`draw`](Module-draw) — primitives that consume colours.
- [`image`](Module-image) — `image.tint` and blit alpha.
- [`amg`](Module-amg) — fog colour.
