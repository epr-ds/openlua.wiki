# `adhoc`

[← Modules](Modules) · [API Reference](API-Reference)

PSP-to-PSP adhoc networking through `sceNetAdhoc`/`sceNetAdhocctl`. `init`
joins a named group and `scan` lists peers in it. The matching-request and PDP
data APIs keep their OneLua signatures but are inactive in this build.

| | | |
|---|---|---|
| **Status** | Partial (group/peer list; data APIs inactive) |
| **Global** | `adhoc` |
| **Source** | `engine/sys/adhoc.c`, `engine/net/net.c` |
| **Verification** | PPSSPP registration/unavailable; no real adhoc hardware |
| **Related** | [`wlan`](Module-wlan), [`socket`](Module-socket), [`bluetooth`](Module-bluetooth) |

## Quick start

```lua
if adhoc.init("MYGAME") == 1 then
    print("joined, MAC " .. adhoc.getmac())

    for i, peer in ipairs(adhoc.scan()) do
        print(i, peer.name, peer.mac, peer.state)
    end

    print("peers: " .. adhoc.gettotal())
end

adhoc.term()
```

The optional game id is normalised to uppercase letters, digits, `_` and `-`;
at most 8 characters are used. The default is `OPENLUA`.

## Function reference

### `adhoc.init([gameid])`

- Requires the WLAN switch to be on.
- Initialises `sceNetAdhoc` and `sceNetAdhocctl`.
- Joins the group and waits up to **5 seconds** for the control state to report
  connected.
- Returns early with `1` if already joined.

**Returns:** `1` on success, `0` when the WLAN switch is off, the hardware or
stack is unavailable, or the group join times out.

### `adhoc.term()`

Leaves the group, tears down `sceNetAdhocctl`/`sceNetAdhoc` and releases the
network reference.

**Returns:** nothing. Safe to call when not initialised.

### `adhoc.getmac()`

**Returns:** the local WLAN MAC as `AA:BB:CC:DD:EE:FF`, or `""` when not
joined or unavailable. Host builds return `""`.

### `adhoc.scan()`

Reads the current peer list.

**Returns:** an array of tables:

| Field | Meaning |
|---|---|
| `name` | Peer nickname |
| `mac` | `AA:BB:CC:DD:EE:FF` |
| `state` | Always `1` (`__JOINED`) for returned peers |

Returns an empty table when not joined, on the host, or when the peer list
cannot be read.

### `adhoc.gettotal()`

**Returns:** the number of peers in the current list, or `0`.

### Inactive compatibility calls

| Call | Returns |
|---|---|
| `adhoc.sendrequest(mode [, arg])` | `false` |
| `adhoc.getrequest()` | empty table |
| `adhoc.accept(id)` | nothing |
| `adhoc.reject(id)` | nothing |
| `adhoc.send(id, data [, mode])` | `0` |
| `adhoc.recv(id [, max])` | `nil` |

Arguments are still validated. These calls do not send or receive data.

## Group names

The game id is sanitised:

- lower-case letters become uppercase;
- other characters are dropped;
- if nothing remains, `OPENLUA` is used;
- at most 8 characters are kept.

```lua
adhoc.init("my-game-1")     -- joins "MY-GAME-"
```

All PSPs must use the same normalised id to see each other.

## Notes and limits

- The WLAN switch must be on; with it off, `init` returns `0` immediately.
- `init` blocks for up to 5 seconds while the group join completes.
- The peer list is a point-in-time snapshot; poll `scan` each frame or on a
  timer.
- The matching-request and PDP data APIs are registered for compatibility but
  do not transfer data in this build. Use [`socket`](Module-socket) for TCP
  over infrastructure WLAN, or plan a dedicated PDP implementation.
- No encryption, authentication, host migration or channel control is exposed.
- Adhoc and infrastructure WLAN share the network stack; avoid mixing
  [`wlan.connect`](Module-wlan) and `adhoc.init` in the same session.
- Adhoc was not verified on real hardware. PPSSPP reports it unavailable
  because the emulator's WLAN switch is off, which also exercises the
  documented absence path.
- There is no `adhoc.state()` function in this build; use `getmac`/`scan` or
  track the result of `init`.

## Related

- [`wlan`](Module-wlan) — infrastructure WiFi.
- [`socket`](Module-socket) — TCP data transport.
- [`bluetooth`](Module-bluetooth) — inert wireless stub.
- [Hardware Test Menu](Hardware-Test-Menu) — WLAN/adhoc status tests.
- [API Reference](API-Reference) — conventions and module index.
