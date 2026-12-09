# `sfont`

[← Modules](Modules) · [API Reference](API-Reference)

The OneLua-compatible variable-width SFont API. A classic SFont sheet marks
glyph boundaries with magenta separator runs on its top row and stores one
glyph per gap, starting at ASCII `!` (`0x21`). Advances come from the clear gap
between separator runs.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `sfont` |
| **Source** | `engine/font/font_lua.c`, `engine/font/font.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`font`](Module-font), [`screen`](Module-screen) |

## Quick start

```lua
local sf = sfont.load("assets/sfont.png")
if sf then
    sfont.print(sf, 16, 16, "variable width")
    local w = sfont.width(sf, "measure me")
    local letters = sfont.letters(sf)
end
```

`sfont` handles live in the same handle table as `font` and are drawn by the
same atlas path. `sfont.print` always draws with a white tint, matching OneLua.

## Sheet formats

`sfont.load` accepts two layouts:

1. **Classic SFont sheet** — the top row contains magenta separator runs. One
   glyph sits in each gap, starting at ASCII `!` (`0x21`); the count is normally
   `94` for `!` through `~`.
2. **Fixed 95-cell ASCII sheet** — no separators, space through `~`
   (`0x20..0x7E`), accepted when the sheet width is divisible by 95.

The loader repacks the sheet into a texture atlas no wider than 512 pixels on
first draw. That is internal and does not change handles, glyph counts or
advances.

## Function reference

### `sfont.load(path)`

Loads a classic SFont sheet or a fixed 95-cell sheet.

**Returns:** a 1-based handle, or `nil` when the sheet cannot be loaded.

```lua
local sf = sfont.load("assets/sfont.png")
assert(sf, "missing sfont sheet")
```

### `sfont.print(handle, x, y, text)`

Draws a string at `(x, y)` with a white tint. There is no tint argument; use
`font.print` with a converted handle if a tint is required.

**Returns:** the final cursor X as an integer.

Newlines advance by one line height; tabs advance by four space advances. The
advance comes from each glyph's clear gap, so text is proportionally spaced.

### `sfont.letters(handle)`

**Returns:** the glyph count — `94` for a classic `!`..`~` sheet, `95` for a
fixed ASCII sheet.

### `sfont.width(handle, text)`

**Returns:** the measured width of `text` in pixels, using the same advances as
`sfont.print`.

```lua
local w = sfont.width(sf, "Centred")
sfont.print(sf, (480 - w) / 2, 120, "Centred")
```

## Notes and limits

- `sfont` has no `free` function. Handles share the font table; releasing one
  requires `font.free(handle)` (the handle is valid in both tables).
- `sfont.print` has no tint, shadow, size or alignment arguments. Use
  `screen.print(handle, x, y, text, ...)` for those features; the shared handle
  works there.
- Classic sheets must use the magenta separator convention. A sheet without
  separators is treated as fixed 95-cell only when its width divides evenly by
  95.
- Only printable ASCII glyphs are addressed. UTF-8 text outside that range is
  not shaped by this loader.
- A malformed sheet returns `nil`; argument type errors raise.

## Related

- [`font`](Module-font) — PGF and fixed-cell fonts, tint and metrics.
- [`screen`](Module-screen) — printing with alignment and shadows.
- [Demos](Demos) — the sfont demo.
- [API Reference](API-Reference) — conventions and module index.
