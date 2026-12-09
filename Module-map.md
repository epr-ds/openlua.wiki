# `map`

[← Modules](Modules) · [API Reference](API-Reference)

Tile-grid rendering. A map owns a reference to a tileset image and a 2D array
of 1-based tile indices. Tile `0` is empty; any other value selects a cell in
the tileset.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `map` |
| **Source** | `engine/maps/maps.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`image`](Module-image), [`draw`](Module-draw), [`screen`](Module-screen) |

## Quick start

```lua
local tileset = image.load("assets/tiles.png")

local tiles = {
    { 1, 2, 1, 2 },
    { 2, 0, 0, 1 },
    { 1, 1, 2, 2 },
}

local m = map.new(tileset, tiles, 16, 16)
map.blit(m, 32, 32)
map.set(m, 1, 1, 2)
local tile = map.get(m, 1, 1)

screen.flip()
map.free(m)
```

## Function reference

### `map.new(tileset, mapData, tileW, tileH)`

Creates a map from an image handle and a row-major table of tile indices.

| Argument | Meaning |
|---|---|
| `tileset` | Loaded [`image`](Module-image) handle |
| `mapData` | Array of rows; each row is an array of 1-based tile indices |
| `tileW`, `tileH` | Tile cell size in pixels |

- `tileW` and `tileH` must each be `8`, `16`, `32`, `64`, `128`, `256` or
  `512`.
- Both must divide the tileset dimensions evenly.
- The column count comes from the first row. Later rows must contain at least
  that many cells; extra cells are ignored. Cells must be numeric (numeric
  strings are accepted); fractional values truncate and negative values clamp
  to `0` (empty).
- Tile index `0` is empty. Index `1` is the first cell of the tileset
  (top-left), continuing left-to-right, top-to-bottom.
- The map anchors the tileset image in the Lua registry, so dropping the Lua
  reference after `map.new` is safe. Call `map.free` when done.

**Returns:** a 1-based integer map handle. Raises on invalid sizes, a
non-divisible tileset or malformed rows.

### `map.blit(m, x, y [, alpha])`

Draws the map with its top-left corner at `(x, y)`. `alpha` is `0..255` and
defaults to `255`; it multiplies each tile's tint.

Only rows and columns that overlap the 480x272 screen are visited, and a map
entirely off screen is skipped. Partially visible tiles are clipped by the GE.

**Returns:** nothing.

### `map.sizex(m)` / `map.sizey(m)`

**Returns:** the map size in pixels (`cols * tileW`, `rows * tileH`).

### `map.cols(m)` / `map.rows(m)`

**Returns:** the map size in tiles.

### `map.set(m, tx, ty, value)`

Writes one tile index. `tx` and `ty` are 1-based. Out-of-range coordinates
raise.

**Returns:** nothing.

### `map.get(m, tx, ty)`

**Returns:** the tile index at `(tx, ty)`, or `nil` for an out-of-range cell.

### `map.free(m)`

Releases the tile data and the tileset reference. The handle becomes invalid;
freeing an already-freed handle is a no-op.

**Returns:** nothing.

## Tile indices

A tileset is subdivided into cells of `tileW` x `tileH`. Index `1` is the
top-left cell:

```
tileset columns = tileset.w / tileW

+----+----+----+----+
| 1  | 2  | 3  | 4  |
+----+----+----+----+
| 5  | 6  | 7  | 8  |
+----+----+----+----+
```

An index beyond the tileset is skipped at draw time rather than raising. Tile
`0` and negative values are empty.

## Notes and limits

- Map handles are plain integers with **no automatic finalizer**. Call
  `map.free` when the map is no longer needed (#26).
- The tileset is anchored by the map, but `map.free` releases that reference.
  Do not call `image.free` (there is no such function) or otherwise rely on the
  Lua variable after freeing the map.
- Tile sizes are restricted to powers of two from 8 to 512 so the GE texture
  path can handle them.
- There is no layer, animation, object, collision or camera API. For layered
  maps, draw multiple maps back to front; for scrolling, offset the `x`/`y`
  arguments.
- `map.blit` does not change image transform state; it submits tiles directly.
- Only the first row's width is used. Rows are not checked for extra cells, and
  changing a row table after creation does not resize the map.

## Related

- [`image`](Module-image) — tilesets and sprite sheets.
- [`draw`](Module-draw) — overlays and debug grids.
- [`screen`](Module-screen) — frame present.
- [API Reference](API-Reference) — conventions and module index.
