# `data` / `savedata`

[← Modules](Modules) · [API Reference](API-Reference)

Save and load small text payloads under the PSP's standard
`PSP/SAVEDATA/<GAMEID>/` layout. `savedata` is an alias for `data`; both names
refer to the same table. There is no VSH save dialog in this build — saves are
plain files.

| | |
|---|---|
| **Status** | Implemented (no VSH dialog) |
| **Global** | `data`, `savedata` |
| **Source** | `engine/sys/savedata.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`files`](Module-files), [`json`](Module-json), [`ini`](Module-ini) |

## Quick start

```lua
local ok = data.save("level=3\nscore=1200", "OpenLua Demo", "OPENLUA1",
                     "Slot save", "Progress", 0)

local payload = data.load("OPENLUA1", 0)
if payload then
    print(payload)
end

data.delete("OPENLUA1")
```

## Function reference

### `data.save(payload, title, gameid, subtitle, description, mode)`

Writes a save slot.

| Argument | Meaning | Limits |
|---|---|---|
| `payload` | Text to store | At most 256 bytes; longer input is truncated |
| `title` | Save title | At most 128 bytes |
| `gameid` | Directory name | 1..13 chars from `A-Z`, `a-z`, `0-9`, `-`, `_` |
| `subtitle` | Optional subtitle | At most 128 bytes |
| `description` | Optional description | At most 1024 bytes |
| `mode` | `0` for slot semantics, `1` for autosave | Default `0` |

**Returns:** `true` on success, `false` for an invalid game id, overlong
metadata, or a filesystem failure.

Slot behaviour:

- `mode = 0`: writes to the first free `SLOT1..SLOT5`.
- `mode = 1`: writes to `AUTOSAVE`.

Metadata (`title`, `subtitle`, `description`) is written to a `META` file in
the game directory. `data.load` returns only the payload; metadata is not
exposed by a reader in this build.

### `data.load(gameid, mode)`

Reads a save.

| `mode` | Behaviour |
|---|---|
| `0` or omitted | Highest-numbered populated `SLOT1..SLOT5`, then `AUTOSAVE` |
| `1` | `AUTOSAVE` only |

**Returns:** the payload string, or `nil` when no save exists or the game id is
invalid.

### `data.delete(gameid)`

Removes the game directory from every writable root.

**Returns:** `true` when at least one directory was deleted, otherwise
`false`. An invalid game id returns `false`.

## Storage layout

On PSP:

```
ms0:/PSP/SAVEDATA/<GAMEID>/META
ms0:/PSP/SAVEDATA/<GAMEID>/AUTOSAVE
ms0:/PSP/SAVEDATA/<GAMEID>/SLOT1
...
ms0:/PSP/SAVEDATA/<GAMEID>/SLOT5
```

- New saves go to the first writable root: `ms0:/` (M2) then `ef0:/` (PSP Go
  internal storage).
- An existing game stays on its current volume.
- Loads search both volumes and pick the highest-numbered slot.
- Deletes remove the game directory from both volumes.
- On the host, the roots are `.` and `data`, so the same relative layout is
  testable.

Example: `ef0:/PSP/SAVEDATA/OPENLUA1/AUTOSAVE`.

## Game IDs

A game id is 1..13 characters from:

```
A-Z  a-z  0-9  -  _
```

Path separators and traversal sequences are rejected, so a game id cannot
escape `PSP/SAVEDATA`. Invalid ids make `save`/`delete` return `false` and
`load` return `nil`; they do not raise.

## Notes and limits

- **Payload cap:** 256 bytes. This is a small text save, not a general file
  API. Use `files`/`json` for larger data.
- **Metadata:** title/subtitle/description are stored in `META` but no
  metadata-reading function is registered.
- **No VSH dialog:** the PSP's system save dialog is not implemented. Saves are
  plain files under `PSP/SAVEDATA`, visible to the VSH and other tools.
- **Mode values:** only `0` and `1` have documented meaning. Mode `0` uses
  `SLOT1..SLOT5`; mode `1` uses `AUTOSAVE`.
- **Overwrite:** a slot write replaces the existing slot file.
- **Errors:** `save`/`delete` report booleans; `load` returns `nil`. Invalid
  argument types still raise through Lua's checked arguments.
- **Volumes:** if no writable root exists, `save` returns `false`. A removed
  memory stick can invalidate the cached root; the next save retries.
- `savedata` is the same table, not a copy. Changes through either name are
  visible through the other.

## Related

- [`files`](Module-files) — larger files, archives and directory management.
- [`json`](Module-json) — structured payloads.
- [`ini`](Module-ini) — configuration files.
- [API Reference](API-Reference) — conventions and module index.
