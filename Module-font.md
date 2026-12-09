# `font`

[← Modules](Modules) · [API Reference](API-Reference)

Load and draw fonts. OpenLua provides two loaders under one handle table:

- **PGF** — OneLua system fonts decoded in-process by OpenLua's own software
  decoder. No Sony `sceLibFont` or `libfont.prx` is required.
- **Fixed-cell PNG** — a sheet of `cellW` x `cellH` cells starting at ASCII
  space (`0x20`), kept for existing OpenLua projects.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `font` |
| **Source** | `engine/font/font_lua.c`, `engine/font/pgf*.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`sfont`](Module-sfont), [`screen`](Module-screen), [`draw`](Module-draw) |

## Quick start

```lua
local f = font.load("oneFont.pgf")
if not f then
    f = font.new("assets/font.png", 8, 16)
end

font.setdefault(f)
screen.print(16, 16, "PGF or fixed-cell", 1.0, color.white)

local w = font.textwidth(f, "measured")
local cw, ch = font.cell(f)
```

The font handle is a 1-based integer. All three loaders (`font.load` PGF,
`font.new` and `sfont.load`) share one handle table and drawing path.

## PGF fonts

### `font.load(path)`

Decodes a revision-2 PGF container and rasterises printable ASCII
(`0x20..0x7E`) once into a cached RGBA atlas.

```lua
local f = font.load("flash0:/font/ltn0.pgf")
```

**Returns:** a handle, or `nil` when neither the PGF nor its fallback atlas can
be loaded. A failed load does not raise.

- The decoder supports revision 2 PGF files with one-byte-per-pixel 4-bit glyph
  bitmaps, the usual metric/index tables and the printable ASCII character map.
- Revision 3 or truncated files are rejected.
- When a `.pgf` cannot be decoded, OpenLua looks for a sibling `.png` with the
  same stem (`assets/font/halo5-ltn0.pgf` → `assets/font/halo5-ltn0.png`) and
  loads it through the SFont path. This keeps older games with baked atlases
  working.
- No PGF file is bundled with OpenLua. The startup default is looked up beside
  the EBOOT (see [Default font](#default-font)).

### `font.setdefault(handle)`

Selects an already-loaded font for `screen.print`, `screen.textwidth`,
`screen.textheight` and `draw.print`.

**Returns:** nothing. An invalid or unused handle is ignored.

### `font.setdefault(path)`

Loads a PGF and selects it on success.

**Returns:** nothing, even when the load fails. Use `font.load` first if you
need to detect failure.

### `font.setdefault()`

OpenLua extension: returns the current default handle, or `nil` when no default
is set. In OneLua the no-argument form refers to its built-in default font.

## Fixed-cell PNG fonts

### `font.new(path, cellW, cellH)`

Loads a PNG sheet with `cellW` x `cellH` cells. Glyphs start at space (`0x20`)
in ASCII order.

```lua
local small = font.new("assets/font.png", 8, 16)
```

**Returns:** a handle or `nil` on failure. The sheet width must contain the
expected cells; a malformed sheet returns `nil`.

### `font.load(path, cellW, cellH)`

Legacy alias for `font.new`. The one-argument form is always PGF; it does not
auto-detect a PNG by extension.

## Drawing and measuring

### `font.nchars(handle)`

Returns the number of cached glyphs. A PGF font reports `95` for printable
ASCII. A fixed-cell sheet reports the number of cells it provides.

### `font.cell(handle)`

Returns two integers: the cell width (widest advance) and the line height in
pixels.

```lua
local cw, ch = font.cell(f)
```

For PGF fonts these are the loader's metrics, not an ink bounding box.

### `font.draw(handle, x, y, code [, tint])`

Draws one ASCII code at `(x, y)`. Unsupported codes are skipped. `tint` is an
ABGR colour and defaults to opaque white.

**Returns:** nothing.

### `font.print(handle, x, y, text [, tint])`

Draws a string and returns the final cursor X.

```lua
local endX = font.print(f, 16, 32, "score: 1200", color.yellow)
```

Newlines advance by one line height; tabs advance by four space advances. PGF
advances and bearings come from the font metrics, so text is proportionally
spaced.

**Returns:** the final cursor X as an integer.

### `font.textwidth(handle, text)` / `font.textwidth(text, handle)`

Measures a string in pixels. Both argument orders are accepted.

**Returns:** integer width. A sheet with proportional advances reports the sum
of glyph advances plus spacing.

### `font.free(handle)`

Releases the font's atlas and library handles. If the handle was the default,
the default becomes unset. Freeing an invalid handle is a no-op.

**Returns:** nothing.

## Default font

At startup OpenLua looks for `oneFont.pgf` in the working directory (the EBOOT
directory) and loads it as the default. If PGF decoding fails, the sibling
`oneFont.png` atlas baked from the same font is accepted instead. If neither
file is present — host tests, or an app that ships its own fonts — the default
stays unset until `font.setdefault(handle)` or `screen.font(handle)` is called.

Loading a font with `font.load`, `font.new` or `sfont.load` **never** changes
the default implicitly.

OneLua's runtime exits at startup when `oneFont.pgf` is missing; OpenLua keeps
running and leaves the default unset. `screen.print` without an explicit handle
then raises a Lua error until a font is supplied.

## Metric notes

`screen.textheight(font)` reports the line height computed by the PGF loader's
finalize simulation — the same integer OneLua stores in its font struct — and
ignores the requested text size. It is not the visible ink span:

| Font | Reported line height |
|---|---|
| `oneFont.pgf` | 20 |
| `halo5-ltn0` | 16 |
| `halo-ltn0` | 13 |

The vertical text anchor is `0.7 * maxAscender`, OneLua's default-size
baseline, so glyphs land at the same rows as OneLua for the same `x`/`y`
regardless of the requested scale.

PGF shadow maps are decoded too. `screen.print` draws the baked shadow bitmaps
in a first pass with the font's `shadowScale`, matching intraFont. PNG/SFont
fonts keep the 1-pixel (scaled) offset-copy shadow instead.

## Atlas packing

PNG and SFont sheets are repacked into a texture atlas no wider than 512 pixels
(the PSP GE texture limit) on first draw. PGF is rasterised into the same kind
of atlas when loaded. This is internal: handles, glyph counts and advances do
not change.

Asset examples in this repository:

| File | Kind |
|---|---|
| `assets/font.png` | Fixed 8x16 cells |
| `assets/sfont.png` | Classic SFont separators |
| `oneFont.pgf` | OneLua-style startup default, placed beside the EBOOT |
| `oneFont.png` | Baked fallback for the same font |

Regenerate the PNG sheets with `python3 tools/gen_font.py`. PGF fonts come from
the PSP firmware.

## Notes and limits

- A PGF load that fails returns `nil`; other font errors (wrong argument types)
  raise.
- `font.load(path, cellW, cellH)` is the legacy fixed-cell loader. New code
  should use `font.new` for PNG sheets and the one-argument `font.load` for PGF.
- Only printable ASCII (`0x20..0x7E`) is cached. Bytes outside that range are
  skipped by `font.draw` and pass through the string path without a glyph.
- `font.free` invalidates the handle. Freeing a handle still used by
  `screen.print` leaves the default unset, so the next print with no explicit
  handle raises.
- `font.cell` returns the widest advance, not a per-character width. Use
  `font.textwidth` for layout.
- The software PGF decoder handles revision 2 only. Convert or rebake older
  fonts, or ship a same-stem PNG atlas.

## Related

- [`sfont`](Module-sfont) — classic variable-width SFont loading.
- [`screen`](Module-screen) — printing, alignment, shadows and default tint.
- [`draw`](Module-draw) — `draw.print` with the current default font.
- [API Reference](API-Reference) — conventions and module index.
