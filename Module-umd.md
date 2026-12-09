# `umd`

[← Modules](Modules) · [API Reference](API-Reference)

Read-only UMD probing and mounting. `umd.init` activates `disc0:` and waits for
the drive; the other calls expose presence, type, disc id, `PARAM.SFO` metadata
and a size estimate.

| | |
|---|---|
| **Status** | Implemented (read-only) |
| **Global** | `umd` |
| **Source** | `engine/sys/umd.c` |
| **Verification** | Host-tested; PPSSPP-verified for present/init/type; real disc metadata pending |
| **Related** | [`game`](Module-game), [`usb`](Module-usb), [`files`](Module-files) |

## Quick start

```lua
if umd.init() then
    local info = umd.info()
    if info then
        print(info.TITLE, umd.gameid(), umd.type())
    end
    print(umd.size() .. " GB")
end

umd.term()
```

## Function reference

### `umd.init()`

Checks for a disc, activates `disc0:` and waits up to five seconds for the
drive to become ready.

**Returns:** `true` on success, `false` when there is no disc or the mount
fails.

### `umd.present()`

**Returns:** `true` when a disc is in the drive.

### `umd.type()`

**Returns:** `"GAME"`, `"VIDEO"`, `"AUDIO"` or `"-"`.

### `umd.gameid()`

**Returns:** the `DISC_ID` string from `disc0:/PSP_GAME/PARAM.SFO`, or `""`
when unavailable (video/audio disc or unreadable filesystem).

### `umd.info()`

Parses `disc0:/PSP_GAME/PARAM.SFO` through the same bounds-checked parser as
[`game.info`](Module-game).

**Returns:** a table of SFO fields, or `nil` when unavailable.

### `umd.size()`

Walks the mounted ISO9660 view and returns gigabytes with four decimals, for
example `"1.2345"`.

**Returns:** a string. Without a disc it is `"0.0000"`.

The value is an estimate of the visible files, not the raw disc capacity:
hidden sectors and anything beyond the walk budget are not counted.

### `umd.term()`

Unmounts `disc0:`. Idempotent.

**Returns:** nothing.

## Absent hardware

Absent hardware never raises:

| Call | Result |
|---|---|
| `umd.init()` | `false` |
| `umd.present()` | `false` |
| `umd.type()` | `"-"` |
| `umd.gameid()` | `""` |
| `umd.info()` | `nil` |
| `umd.size()` | `"0.0000"` |
| `umd.term()` | No-op |

Argument errors still raise.

## Deliberately not registered

OneLua's `umd.dumpiso` and `umd.launch` are **not registered**: they write a
disc image or hand control to another application and need a separate safety
review.

## Notes and limits

- `umd.init` waits up to five seconds for the drive. A missing or unreadable
  disc returns `false` rather than blocking forever.
- `umd.gameid`/`umd.info` read the game SFO. Video and audio discs do not have
  that layout and return `""`/`nil`.
- `umd.size` is an estimate of the mounted filesystem tree. It is not the
  physical disc capacity and may omit hidden data.
- There is no sector-level read, ISO dump, launch or region-free API.
- `umd.term` only unmounts; it does not eject the disc.
- Real UMD metadata needs physical hardware. PPSSPP verification covered
  present/init/type and the safe-absence path.
- The PSP Go has no UMD drive; all calls follow the absent-hardware path there.

## Related

- [`game`](Module-game) — PBP metadata and artwork.
- [`files`](Module-files) — read/write files under `disc0:` once mounted.
- [`usb`](Module-usb) — expose storage over USB.
- [Hardware Test Menu](Hardware-Test-Menu) — UMD test.
