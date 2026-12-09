# `ir`

[← Modules](Modules) · [API Reference](API-Reference)

OneLua-compatible infrared surface. Raw IR byte streams need a kernel-mode
SIRC/IrDA driver, and only PSP-1000 models have the IR port; PSPSDK's
`sceSircsSend` sends complete remote-control frames, not the byte-stream
interface OneLua exposes. The module is registered but inactive.

| | | |
|---|---|---|
| **Status** | Compatibility stub (inactive) |
| **Global** | `ir` |
| **Source** | `engine/sys/ir.c` |
| **Verification** | Host-tested; PPSSPP shows IR unavailable |
| **Related** | [`sio`](Module-sio), [`bluetooth`](Module-bluetooth) |

## Quick start

```lua
if ir.init() == 1 then
    ir.baud(115200)
    ir.put(0x41)
    local data, len = ir.read()
else
    print("IR unavailable")
end

ir.term()
```

`ir.init()` always returns `0` in this build, so the fallback branch runs. The
module exists so OneLua scripts can probe IR support and degrade cleanly.

## Function reference

### `ir.init()`

**Returns:** `0`. No user-mode raw IR driver is available.

### `ir.baud(baud)`

Validates the baud rate and does nothing else.

**Returns:** nothing.

### `ir.state()`

**Returns:** `false`; the port is never active.

### `ir.get()`

**Returns:** `-1`; the documented “empty” value.

### `ir.put(data)`

Clamps `data` to `0..255` for validation and reports failure.

**Returns:** `0`.

### `ir.read()`

**Returns:** `nil`; no frame can arrive.

### `ir.write(msg)`

Validates the string.

**Returns:** `-1` (no bytes sent).

### `ir.term()`

**Returns:** `1`, matching the OneLua “closed successfully” value.

## Why it stays inactive

- Only PSP-1000 hardware has an IR port; later models do not.
- PSPSDK exposes remote-control frame sending (`sceSircsSend`), not a raw
  byte-stream API.
- A general IR byte stream needs a kernel-mode SIRC/IrDA driver.
- Returning the documented failure values is safer than pretending a send
  succeeded.

## Notes and limits

- `ir.init()` returning `0` is the feature probe; do not treat it as an error.
- Argument types are still validated. Passing a non-string to `ir.write` or a
  non-number to `ir.put`/`ir.baud` raises.
- `ir.put` always reports `0` (failure) and `ir.write` always reports `-1`.
- There is no remote-control (SIRC) API, no carrier detection and no receive
  buffer.
- No IR hardware was available for verification; host tests cover the inactive
  contract.

## Related

- [`sio`](Module-sio) — the serial-port stub.
- [`bluetooth`](Module-bluetooth) — another inert wireless stub.
- [`socket`](Module-socket) — TCP transport that works over WLAN.
- [Hardware Test Menu](Hardware-Test-Menu) — peripheral status tests.
