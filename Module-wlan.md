# `wlan`

[← Modules](Modules) · [API Reference](API-Reference)

Infrastructure WiFi: initialise the shared network stack, connect a saved
profile, and read link state and signal strength. `wlan` handles the PSP's
`sceNet`/`sceNetApctl` layer; `socket` and `http` build on it.

| | | |
|---|---|---|
| **Status** | Implemented on PSP; host reports not connected |
| **Global** | `wlan` |
| **Source** | `engine/sys/wlan.c`, `engine/net/net.c` |
| **Verification** | PPSSPP registration/not-connected; no real WiFi or PSP hardware |
| **Related** | [`socket`](Module-socket), [`http`](Module-http), [`adhoc`](Module-adhoc) |

## Quick start

```lua
if wlan.init() then
    if wlan.connect(1) == 1 then
        print("IP: " .. tostring(wlan.getip()))
        print("profile: " .. wlan.over())
        print("signal: " .. wlan.strength())
    end
end

-- later
wlan.disconnect()
wlan.term()
```

The argument to `wlan.connect` is a saved network profile number, not an SSID.
Profiles are created with the PSP's system network settings; this module only
uses them.

## Lifecycle

### `wlan.init()`

Acquires the shared network stack.

**Returns:** `true` on success, `false` when networking is unavailable.

### `wlan.term()`

Releases this module's reference to the shared stack. Other modules that still
hold a reference keep it alive.

**Returns:** nothing.

### `wlan.connect([profile])`

Connects a saved profile and waits up to **30 seconds** for the link.

- `profile` defaults to `1`.
- If already connected, returns `1` immediately.
- On host builds, or without WiFi hardware, returns `0`.

**Returns:** `1` on success, `0` otherwise.

### `wlan.disconnect()`

Disconnects and releases this module's reference.

**Returns:** nothing.

## State queries

### `wlan.isconnected()`

**Returns:** `true` when the association is up.

### `wlan.status()`

**Returns:** the `sceNetApctl` state number — `4` means connected — or `-13`
when the stack cannot be initialised.

```lua
local state = wlan.status()
if state == 4 then
    -- connected
end
```

### `wlan.getip()`

**Returns:** the dotted IPv4 address when connected, otherwise `nil`. Host
builds always return `nil`, so scripts follow the same not-connected path as a
PSP with no profile.

### `wlan.strength()`

**Returns:** the firmware signal strength value, or `0` when unavailable.

### `wlan.over()`

**Returns:** the active profile name, or `""` when there is none.

## Unsupported OneLua calls

### `wlan.getconfigs()`

PSPSDK has no user-mode API that enumerates saved network profiles; the system
dialog owns that list.

**Returns:** an empty table.

### `wlan.scan()`

Infrastructure scanning is performed inside the network dialog, not exposed to
user mode.

**Returns:** an empty table.

### `wlan.autoconnect(mode [, arg])`

Validates its integer arguments and returns without starting a background loop.

**Returns:** nothing. Connection state is unchanged.

### `wlan.autostatus()`

**Returns:** `false`; no auto-connect thread exists.

## Notes and limits

- The system network-configuration dialog and profile add/copy/delete/backup/
  restore operations are intentionally **not registered**.
- `wlan.connect` blocks for up to 30 seconds while polling for the link. Do not
  call it mid-frame without warning the player.
- `wlan.term` and `wlan.disconnect` release only this module's reference. A
  `socket` or `http` operation may keep the stack alive.
- Connection state comes from `sceNetApctl`; `isconnected` requires an
  association, not just an IP address.
- Host builds initialise a loopback-capable stack but report no WiFi profile,
  so `connect` fails and `getip` is `nil`.
- There is no SSID list, channel control, power-save toggle, DHCP status or
  WPA configuration API.
- Verify network apps on a real PSP with the WLAN switch on; PPSSPP's HLE does
  not model profile association.

## Related

- [`socket`](Module-socket) — TCP client/server over the linked connection.
- [`http`](Module-http) — HTTP requests and downloads.
- [`ftp`](Module-ftp) — read-only FTP server for file transfer.
- [`adhoc`](Module-adhoc) — PSP-to-PSP networking without an access point.
- [API Reference](API-Reference) — conventions and module index.
