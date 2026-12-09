# `bluetooth`

[← Modules](Modules) · [API Reference](API-Reference)

Compatibility stub for scripts that probe for Bluetooth. The PSP has no
built-in Bluetooth radio and PSPSDK exposes no Bluetooth stack, so every call
returns `false` without changing system state.

| | | |
|---|---|---|
| **Status** | Compatibility stub (inactive) |
| **Global** | `bluetooth` |
| **Source** | `engine/sys/bluetooth.c` |
| **Verification** | Host-tested; PPSSPP reports NO |
| **Related** | [`wlan`](Module-wlan), [`adhoc`](Module-adhoc) |

## Quick start

```lua
if bluetooth.available() then
    bluetooth.init()
    -- ...
    bluetooth.term()
else
    print("No Bluetooth on this hardware")
end
```

`available()` is always `false` here, so the else branch runs.

## Function reference

### `bluetooth.init()`

**Returns:** `false`.

### `bluetooth.term()`

**Returns:** `false`.

### `bluetooth.state()`

**Returns:** `false`; the stack is never active.

### `bluetooth.available()`

**Returns:** `false`; no Bluetooth radio exists on PSP hardware.

## Notes and limits

- There is no pairing, discovery, HID, audio or data-transfer API.
- The calls are inert even if another module has initialised the network
  stack. They do not touch WLAN or adhoc state.
- Argument validation is not a concern: the functions take no arguments.
- The network demo includes this module and shows `NO` for every probe.
- If you need wireless data transfer, use [`wlan`](Module-wlan) with
  [`socket`](Module-socket), [`http`](Module-http) or [`adhoc`](Module-adhoc).

## Related

- [`wlan`](Module-wlan) — infrastructure WiFi.
- [`adhoc`](Module-adhoc) — PSP-to-PSP wireless.
- [`socket`](Module-socket) — TCP transport.
- [Hardware Test Menu](Hardware-Test-Menu) — peripheral status tests.
