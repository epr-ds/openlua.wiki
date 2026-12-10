# `game`

[← Modules](Modules) · [API Reference](API-Reference)

Read-only PBP metadata and artwork. `game` parses `PARAM.SFO` and extracts
ICON0/PIC0/PIC1 as ordinary image handles. It does not modify, pack or launch
applications.

| | |
|---|---|
| **Status** | Implemented (read-only) |
| **Global** | `game` |
| **Source** | `engine/sys/game.c`, `engine/data/pbp.c` |
| **Verification** | Host-tested; PPSSPP-verified; PSP-1000 batch covers the API, no artwork capture |
| **Related** | [`image`](Module-image), [`umd`](Module-umd), [`osk`](Module-osk) |

## Quick start

```lua
local info = game.info("EBOOT.PBP")
if info then
    print(info.TITLE, info.TITLE_ID)
end

local icon = game.geticon0("EBOOT.PBP")
if icon then
    image.blit(icon, 16, 16)
end
```

## Function reference

### `game.info(path)`

Parses a PBP file and returns its `PARAM.SFO` fields.

**Returns:** a table containing every valid entry, or `nil` when the file is
missing, unreadable, not a PBP, truncated or the SFO exceeds 128 KB.

- Integer entries (`0x0404`) become Lua numbers.
- UTF-8 strings (`0x0004`/`0x0204`) become Lua strings.
- Common keys: `TITLE`, `TITLE_ID`, `CATEGORY`, `APP_VER`,
  `PARENTAL_LEVEL`, `BOOTABLE`.

### `game.geticon0(path)`

Extracts and decodes ICON0.

**Returns:** a normal [`image`](Module-image) handle, or `nil` when the section
is missing or undecodable. The image is capped at 4 MB.

### `game.getpic0(path)`

Extracts and decodes PIC0.

**Returns:** an image handle, or `nil`.

### `game.getpic1(path)`

Extracts and decodes PIC1.

**Returns:** an image handle, or `nil`.

Each call creates an independent image handle. The normal garbage collector
frees it; `image.blit`, `image.scale`, `image.getw` and the other image
functions work unchanged.

## Failure behaviour

Missing, unreadable or non-PBP files, truncated headers, out-of-range sections,
an oversized SFO (128 KB cap) or image (4 MB cap) and undecodable images return
`nil` instead of raising, so a bad path cannot break a menu script.

Invalid Lua argument types still raise an error. Paths are resolved like any
other relative file path, from the script's working directory.

## Supported content

| Area | Support |
|---|---|
| PBP container | Read-only |
| `PARAM.SFO` metadata | Yes, all valid entries |
| ICON0 / PIC0 / PIC1 | Extracted and decoded |
| ISO / CSO images | Not parsed |
| Pack/add/remove/unpack/launch | Not registered |

## Notes and limits

- Only PBP files are parsed. Extract an ISO/CSO with another tool if you need
  its contents.
- The destructive OneLua operations `game.pack`, `game.add`, `game.remove`,
  `game.unpack` and `game.launch` are intentionally **not registered**.
- `game.info` returns every valid SFO entry; do not assume a fixed schema
  beyond the common keys listed above.
- Image extraction is independent per call; calling `geticon0` twice creates
  two handles.
- There is no cache. Parsing a large PBP repeatedly costs the same each time.
- The host suite covers the parser with `test/host/test_pbp.c` and the Lua
  surface with `test/host/test_game.lua` using `assets/sample.pbp`.
- PPSSPP verification covers extracted images and the rendered table; the
  PSP-1000 batch covers the API, but no artwork capture is recorded.

## Related

- [`image`](Module-image) — draw and transform extracted artwork.
- [`umd`](Module-umd) — disc metadata through the same SFO parser.
- [`files`](Module-files) — locate PBP files.
- [Hardware Test Menu](Hardware-Test-Menu) — PBP info/artwork test.
