# `json`

[← Modules](Modules) · [API Reference](API-Reference)

JSON encoding, decoding and small file helpers. Objects decode to string-keyed
tables; arrays decode to sequence tables. `null` decodes to `nil`.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `json` |
| **Source** | `engine/data/json.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`files`](Module-files), [`ini`](Module-ini), [`data`](Module-data) |

## Quick start

```lua
local value = json.decode('{"name":"OpenLua","version":1}')
print(value.name, value.version)

local text = json.encode({ name = "OpenLua", tags = { "psp", "lua" } })
json.save("config.json", { volume = 70, fullscreen = true })
local loaded = json.load("config.json")
```

## Function reference

### `json.decode(text)`

Parses a JSON document.

**Returns:** the decoded Lua value. Raises a `json.*` error for malformed input,
trailing data, excessive nesting or unsupported constructs.

```lua
local v = json.decode('{"ok":true,"items":[1,2,3],"none":null}')
-- v.ok == true, v.items[1..3] == 1..3, v.none == nil
```

### `json.encode(value)`

Serialises a Lua value to JSON text.

**Returns:** a JSON string. Raises for unsupported Lua values.

```lua
local text = json.encode({
    title = "OpenLua",
    version = 1,
    tags = { "psp", "lua" },
})
```

### `json.load(path)`

Reads and decodes a JSON file.

**Returns:** the decoded value. Raises when the file is missing, unreadable or
malformed. Reads at most **256 KB**.

### `json.save(path, value)`

Encodes and writes a JSON file through a temp file and atomic move (with a
backup fallback).

**Returns:** `true` on success. Raises on failure. Parent directories must
already exist.

## Type mapping

| JSON | Lua |
|---|---|
| object | table with string keys |
| array | sequence table (`1..n`) |
| string | string |
| number | number |
| `true` / `false` | boolean |
| `null` | `nil` (the member is absent) |
| empty object/array | `{}` (decodes to an empty table) |

### Null members

Because `null` becomes `nil`, a null object member is absent from the decoded
table. Use `t[k] == nil` to detect both "missing" and "null"; the two are not
distinguishable after decoding.

### Duplicate keys

Duplicate object keys use the last value. Object key order is not preserved.

## Encoding rules

- Whole numbers are written without a decimal point.
- Other numbers are written with enough precision for a round trip.
- Empty tables encode as `{}`.
- Sparse arrays, mixed array/object keys, non-string object keys, NaN and
  infinity raise an error.
- Strings are escaped, including `\uXXXX`; raw UTF-8 bytes pass through
  unchanged on decode.
- Surrogate pairs are combined on decode.

```lua
json.encode({ 1, 2, 3 })          --> [1,2,3]
json.encode({ a = 1 })            --> {"a":1}
json.encode({})                   --> {}
json.encode({ [1] = 1, x = 2 })    -- error: mixed keys
```

## Decoding rules

- Objects, arrays, strings, numbers, booleans and `null` are supported.
- Nested structures are decoded recursively.
- All JSON escapes are supported, including `\uXXXX` and surrogate pairs.
- Raw UTF-8 bytes pass through unchanged.
- Trailing data after the top-level value is an error.
- Excessive nesting is rejected rather than risking the stack.
- Malformed input raises a `json.*` error; it does not return `nil`.

## Notes and limits

- `json.load` caps input at 256 KB. Larger files must be split or read with
  another API.
- `json.save` does not create parent directories. Call
  `files.mkdir(files.nofile(path))` first if needed.
- A top-level `nil` encodes as `null`. Inside a table, assigning `nil` removes
  the key, so an explicit null member cannot be produced; omit the key instead.
- Function, thread and userdata values are unsupported and raise.
- Numeric table keys other than a complete `1..n` sequence are treated as an
  object, which then fails because keys are not strings. Use string keys for
  objects and a dense array for lists.
- Object key order is arbitrary; do not depend on it for stable file diffs.
- JSON numbers are Lua doubles; very large integers lose precision beyond
  `2^53`.

## Related

- [`files`](Module-files) — directory creation and file moves.
- [`ini`](Module-ini) — simple key/value configuration.
- [`data`](Module-data) — save payloads.
- [API Reference](API-Reference) — conventions and module index.
