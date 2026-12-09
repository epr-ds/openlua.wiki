# `sio`

[← Modules](Modules) · [API Reference](API-Reference)

OneLua-compatible serial (SIO) surface. The public PSPSDK has no user-mode SIO
or UART system call, so this build registers the documented signatures but
stays inactive: every call reports “nothing attached” instead of pretending to
talk to hardware.

| | | |
|---|---|---|
| **Status** | Compatibility stub (inactive) |
| **Global** | `sio` |
| **Source** | `engine/sys/sio.c` |
| **Verification** | Host-tested; PPSSPP shows SIO unavailable |
| **Related** | [`ir`](Module-ir), [`usb`](Module-usb) |

## Quick start

```lua
if sio.init() == 1 then
    sio.baud(115200)
    sio.print("hello")
    local byte = sio.read()
else
    print("SIO unavailable")
end

sio.term()
```

`sio.init()` always returns `0` here, so the fallback branch is the one that
runs. The point of the module is that a script written for OneLua can probe it
and degrade cleanly instead of failing to load.

## Function reference

### `sio.init()`

**Returns:** `0`. The user-mode build cannot open the serial port.

### `sio.baud(baud)`

Accepts and validates the baud rate. No hardware is configured.

**Returns:** nothing.

### `sio.available()`

**Returns:** `0`; no bytes can be waiting.

### `sio.read()`

**Returns:** `-1`; the documented “empty” value.

### `sio.write(data)`

Clamps `data` to `0..255` for validation, then discards it.

**Returns:** nothing.

### `sio.print(msg)`

Validates and discards the string.

**Returns:** nothing.

### `sio.putstring(data, len)`

Validates the string and truncates `len` to its length; the bytes are
discarded.

**Returns:** nothing.

### `sio.term()`

**Returns:** `1`, matching the OneLua “closed successfully” value.

## Why it stays inactive

- PSPSDK exposes no user-mode SIO/UART call.
- The extra `pspuart` library performs kernel-only register and interrupt
  access, so a user-mode EBOOT cannot import it.
- The module is kept so ported scripts can feature-detect SIO and fall back to
  another transport (typically [`socket`](Module-socket) over WLAN).

## Notes and limits

- `sio.init()` returning `0` is the documented feature probe; do not treat it
  as an error.
- Argument types are still validated: passing a non-string to `sio.print` or a
  non-number to `sio.baud` raises a Lua error.
- Sending is always a no-op, even after `sio.term()` or without `sio.init()`.
- There is no baud query, flow-control setting, parity/stop-bit option or
  receive buffer.
- Host tests and the peripherals demo exercise the inactive contract; no UART
  hardware was available for verification.

## Related

- [`ir`](Module-ir) — the other inactive serial-style peripheral.
- [`socket`](Module-socket) — TCP transport that does work.
- [`usb`](Module-usb) — USB mass storage.
- [Hardware Test Menu](Hardware-Test-Menu) — peripheral status tests.
