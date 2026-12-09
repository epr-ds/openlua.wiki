# `ini`

[← Modules](Modules) · [API Reference](API-Reference)

Read and write small text INI files with `[section]` headers and
`key = value` lines. Writes are section-aware and use a temp file with an
atomic move plus a backup fallback.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `ini` |
| **Source** | `engine/fs/ini.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`files`](Module-files), [`json`](Module-json), [`data`](Module-data) |

## Quick start

```lua
local volume = ini.read("config.ini", "audio", "volume", "80")
local name   = ini.read("config.ini", "player")       -- sectionless key

ini.write("config.ini", "audio", "volume", "70")
ini.write("config.ini", "player", "name", "Enrique")
```

## File shape

```ini
name = Enrique

[audio]
volume = 70
muted = 0

[graphics]
scale = 2
```

- Lines starting with `[` and ending with `]` open a section.
- `key = value` lines store a string value.
- Sectionless keys live before the first header.
- Whitespace around keys and values is trimmed.
- Comments and blank lines are preserved by the writer where possible.

## Function reference

### `ini.read(path, key [, default])`

Reads a sectionless key.

```lua
local name = ini.read("config.ini", "name", "Player")
```

**Returns:** the value string, or `default` when the key is missing or the
file cannot be read. If `default` is omitted it is `""`.

### `ini.read(path, section, key [, default])`

Reads a key inside a section.

```lua
local volume = ini.read("config.ini", "audio", "volume", "80")
```

**Returns:** the value string, or `default` when the section/key is missing or
the file cannot be read.

> There is no three-argument sectionless-with-default form. A call with three
> arguments is interpreted as `path, section, key`. Use the four-argument form
> to supply a default for a sectioned key.

### `ini.write(path, key, value)`

Writes a sectionless key. The key stays before the first section header.

**Returns:** nothing. Raises when the file cannot be updated.

### `ini.write(path, section, key, value)`

Writes a key inside a section, creating the section if needed.

**Returns:** nothing. Raises when the file cannot be updated.

## Update behaviour

- Writes update an existing key in place where possible.
- A missing section is appended.
- Sectionless keys remain before the first header.
- Updates go through a temp file and an atomic move, with a backup fallback, so
  an interrupted write does not leave a half-written file.
- Values are stored as strings; convert numbers yourself with `tonumber`.

## Notes and limits

- Values are not escaped. A value containing a newline can break the file
  format; keep values single-line.
- `ini.read` returns the value as written, without type conversion.
- Missing files are not errors for `ini.read`; the default is returned.
- `ini.write` raises on failure; it does not return a boolean.
- There is no section enumeration, key enumeration or delete operation.
- The parser is intentionally small: it targets OpenLua's configuration files,
  not the full INI dialect (no quoted values, multiline values or include
  directives).
- Path resolution follows the normal working-directory rules.

## Related

- [`files`](Module-files) — existence checks, moves and directory listing.
- [`json`](Module-json) — nested structured data.
- [`data`](Module-data) — save slots.
- [API Reference](API-Reference) — conventions and module index.
