# `socket`

[← Modules](Modules) · [API Reference](API-Reference)

TCP client and server sockets as Lua userdata. `socket.connect` and
`socket.server` return a handle; `:send`, `:recv`, `:accept` and `:close` are
methods on that handle, and module-call forms work too.

| | | |
|---|---|---|
| **Status** | Implemented (TCP only) |
| **Global** | `socket` |
| **Source** | `engine/sys/socket.c`, `engine/net/net.c` |
| **Verification** | Loopback host tests; PPSSPP refusal path; no real LAN |
| **Related** | [`wlan`](Module-wlan), [`http`](Module-http), [`ftp`](Module-ftp) |

## Quick start

### Client

```lua
local sock, err = socket.connect("example.com", 80)
if sock then
    sock:send("GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
    local data, len = sock:recv(4096)
    if data then
        print(len, data:sub(1, 40))
    end
    sock:close()
end
```

### Server

```lua
local server, err = socket.server(8080)
if server then
    local peer = server:accept()      -- blocks until a client arrives
    if peer then
        peer:send("hello\n")
        peer:close()
    end
    server:close()
end
```

## Function reference

### `socket.connect(host [, port])`

Opens a TCP connection. `port` defaults to `80` and must be `1..65535`.

**Returns:** a socket userdata, or `nil, "connection failed"` (or
`nil, "network unavailable"`). The connect timeout is 10 seconds.

### `socket.server([port])`

Listens for incoming TCP connections. `port` defaults to `80`; `0` asks the
system for an ephemeral port.

**Returns:** a listening socket, or `nil, "could not listen"` /
`nil, "network unavailable"`.

### `sock:accept()`

Waits for a peer on a listening socket. Blocking: it returns when a client
arrives or `socket.term()` closes the listener.

**Returns:** a connected socket, or `nil, "accept failed"`.

### `sock:send(data [, length])`

Sends `data`, or its first `length` bytes. Sends all requested bytes or reports
failure; this is not a partial-write API.

**Returns:** the number of bytes sent, or `-1`.

### `sock:recv([max])`

Reads up to `max` bytes. `max` defaults to `1024` and is capped at **1 MiB**
(`1048576`).

**Returns:** `data, length` on success. A closed peer (EOF) returns `"", 0`;
a read error returns `nil, 0`.

### `sock:close()`

Closes the socket and releases its network reference. A second `close()` raises
`socket is closed`; guard cleanup if the same handle can be closed twice.

**Returns:** nothing.

### `socket.term()`

Closes every tracked live socket and releases their references.

**Returns:** nothing.

### Module-call forms

The functions are also registered on the `socket` table and accept the handle
as the first argument:

```lua
socket.send(sock, "ping")
local data, len = socket.recv(sock, 256)
socket.close(sock)
```

## Socket lifecycle

- Sockets are userdata with `__gc` and `__tostring`; a forgotten handle is
  closed when collected.
- Up to **64** live sockets are tracked for `socket.term()`. Sockets created
  beyond that still work, but `term()` does not close them; their `__gc`
  finalizer eventually does.
- Each socket holds a reference to the shared network stack; closing it
  releases that reference.
- A closed handle raises `socket is closed` if used again.
- `socket.term()` is the deterministic shutdown path; call it before leaving
  the app.

## Limits

| Limit | Value |
|---|---|
| Transport | TCP only (no UDP) |
| Tracked sockets | 64 (closed by `socket.term()`) |
| Connect timeout | 10 s |
| Default receive size | 1024 bytes |
| Maximum receive size | 1 MiB |
| `accept` wait | Until a peer or `socket.term()` |
| Ports | `connect`: `1..65535`; `server`: `0..65535`; out-of-range raises |

## Notes and limits

- There is no non-blocking mode, select/poll, TLS, proxy or DNS diagnostics
  API. Hostnames are resolved by the network backend.
- `send` reports the full requested length or `-1`; there is no partial-send
  return to retry.
- `recv` returns `"", 0` when the peer closes the connection; `nil, 0` means a
  read error.
- `accept` is blocking and has no timeout argument. Close the listener (via
  `socket.term()` from another path) to break out.
- `https://` is not supported at this layer; see [`http`](Module-http) for the
  same limitation.
- This is a general TCP primitive: only run trusted scripts, because a script
  can connect to any reachable host and port.
- Network availability depends on [`wlan`](Module-wlan) being connected; the
  module acquires the stack itself, but an unassociated PSP cannot reach the
  internet.
- Host tests use loopback; PPSSPP verification covers the refused-connection
  path only. Real LAN behavior needs a PSP.

## Related

- [`wlan`](Module-wlan) — connect a WiFi profile first.
- [`http`](Module-http) — HTTP requests without hand-writing the protocol.
- [`ftp`](Module-ftp) — serve files over TCP.
- [API Reference](API-Reference) — conventions and module index.
