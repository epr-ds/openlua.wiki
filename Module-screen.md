# `screen`

[← Modules](Modules) · [API Reference](API-Reference)

Owns the frame presentation path and the default text settings. `screen.clear`
selects the colour used by the next frame, `screen.flip` presents it, and the
`screen.print` family draws with the current default font or an explicit
handle.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `screen` |
| **Source** | `engine/core/main.c`, `engine/font/font_lua.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`color`](Module-color), [`font`](Module-font), [`sfont`](Module-sfont), [`draw`](Module-draw), [`amg`](Module-amg) |

## Quick start

```lua
while true do
    screen.clear(color.new(12, 16, 28))
    screen.print(16, 16, "Hello PSP", 1.0, color.white)
    screen.print(240, 120, "Centred", 0.7, color.white, color.black, __ACENTER)
    screen.flip()
end
```

Screen size is **480 x 272**. Coordinates are pixels from the top-left corner;
`y` grows downward.

## Frame functions

### `screen.clear(color)`

Stores the ABGR colour used to clear the next presented frame. It does **not**
draw a rectangle immediately and does not clear a buffer that is already being
built. Call it once per frame before drawing.

**Returns:** nothing.

### `screen.flip()`

Presents the frame. On the PSP, audio runs on its own output thread; on host
builds, `screen.flip` also pumps the software mixer. `screen.flip` is also the
frame clock for scripts that do not otherwise sleep.

**Returns:** nothing.

> In a 3D frame, call `amg.update()` instead of `screen.flip()`. Do not call
> both for the same frame.

## Default font and tint

### `screen.font([handle])`

Get or set the default font handle used by `screen.print`, `screen.textwidth`,
`screen.textheight` and `draw.print`.

```lua
local old = screen.font()       -- current handle, or 0 when unset
screen.font(myFont)             -- select an already-loaded handle
```

Passing no argument returns the current default handle (the integer `0` when
none is set). Passing a handle selects it.
This is the same setting as `font.setdefault`, exposed on `screen` for OneLua
compatibility.

### `screen.setcolor([abgr])`

Get or set the default text tint. With no argument it returns the current tint;
with an ABGR value it stores that tint for later `screen.print` calls that do
not pass an explicit colour.

```lua
screen.setcolor(color.new(255, 220, 160))
screen.print(8, 8, "warm text")
screen.setcolor(color.white)
```

## Printing text

`screen.print` accepts three call shapes. All return the final cursor X, an
integer, so text can be chained or measured without a separate call.

### `screen.print(x, y, text [, handle [, tint]])`

The legacy OpenLua form. `handle` is an optional loaded font; `tint` is an
optional ABGR colour.

```lua
screen.print(20, 20, "Hello PSP")
screen.print(20, 40, "Tinted", myFont, color.yellow)
```

### `screen.print(x, y, text [, size [, color [, shadow [, align]]]])`

The OneLua text-first form, using the default font.

```lua
screen.print(240, 120, "Centred", 0.7, color.white, color.black, __ACENTER)
```

### `screen.print(font, x, y, text [, size [, color [, shadow [, align]]]])`

The OneLua font-first form, using an explicit handle.

```lua
screen.print(myFont, 8, 220, "font-first", 1.0, color.white)
```

| Argument | Meaning |
|---|---|
| `size` | Scale factor; `1.0` is the font's native cell height. Default `1.0`. |
| `color` | ABGR text tint. Defaults to the value set by `screen.setcolor`. |
| `shadow` | ABGR shadow colour, or `0`/omitted for no shadow. |
| `align` | `__ALEFT`, `__ACENTER`, `__ARIGHT` or `__AFULL`. Default left. |

- **Shadow:** PGF fonts draw their own baked shadow glyphs in a first pass; PNG
  and SFont fonts draw an offset copy. A zero or omitted shadow draws nothing.
  A fully transparent shadow leaves no visible pixels. `__SLEFT`, `__SRIGHT`,
  `__STHROUGH` and `__SSEESAW` are registered for source compatibility but each
  call draws one shadow pass.
- **Alignment:** centre and right alignment are applied per line using the
  unfloored advance width. `__AFULL` uses the full-width layout.
- **Newlines and tabs:** `\n` advances by one line height; a tab advances by
  four space advances.
- **Default font:** at startup OpenLua loads `oneFont.pgf` beside the EBOOT
  (or its baked `oneFont.png` fallback). Loading another font with `font.load`,
  `font.new` or `sfont.load` does not replace the default; call
  `font.setdefault` or `screen.font` explicitly. Without any default,
  `screen.print` raises an error unless a handle is passed.

> **Fourth-argument ambiguity.** The legacy `(x, y, text, handle [, tint])` and
> OneLua `(x, y, text, size ...)` forms overlap. If the fourth argument is an
> integer that matches a loaded font handle, it is treated as a legacy handle.
> OneLua code should pass a fractional size (for example `0.5`) or use the
> font-first form when this matters.

## Measuring text

### `screen.textwidth(text [, handle])`

Legacy form: measure `text` in pixels with the given handle, or the default
font when `handle` is omitted.

### `screen.textwidth(text [, size])`

OneLua form: measure with the default font at `size`.

### `screen.textwidth(font, text [, size])`

OneLua form with an explicit font and optional scale.

**Returns:** integer width in pixels.

The numeric second argument is checked against the live font-handle table: a
real handle means the legacy form, any other number is treated as a scale. This
mirrors the disambiguation used by `screen.print`.

### `screen.textheight([font [, size]])`

Returns the line height computed by the font loader — the value OneLua reports.
For PGF fonts this is the loader's finalised line height, not the visible ink
span. Examples: `oneFont.pgf` reports `20`, `halo5-ltn0` reports `16` and
`halo-ltn0` reports `13`.

### `screen.textheight(size)`

Uses the default font. The `size` value is accepted but **ignored**, matching
OneLua. A bare number is treated as a size only when it is not a live font
handle.

## Constants

| Constant | Used by |
|---|---|
| `__ALEFT`, `__ACENTER`, `__ARIGHT`, `__AFULL` | `screen.print` alignment |
| `__SLEFT`, `__SRIGHT`, `__STHROUGH`, `__SSEESAW` | Source-compatible shadow styles; one shadow pass is drawn |
| `color.*` | Clear colour and text tints |

See [`color`](Module-color) for the ABGR layout and named colours.

## Notes and limits

- The screen is fixed at 480x272; there is no resolution switch.
- `screen.clear` sets the colour used on the *next* flip. It does not clear a
  surface or the current draw buffer.
- `screen.flip` is the only 2D present call. A 3D frame uses `amg.update`.
- `screen.textheight(size)` ignores the size, as OneLua does. Do not use it to
  predict scaled text bounds.
- `screen.print` writes through the GE and is subject to the current 2D state.
  After `amg.begin`, call `amg.mode2d(1)` before printing HUD text.
- Loading a font does not select it. The startup default is only replaced by
  `font.setdefault`/`screen.font`.

## Related

- [`font`](Module-font) — PGF and fixed-cell font loading, drawing and metrics.
- [`sfont`](Module-sfont) — classic variable-width SFont sheets.
- [`draw`](Module-draw) — shapes and `draw.print`.
- [`color`](Module-color) — ABGR colours and named constants.
- [API Reference](API-Reference) — conventions and the full module index.
