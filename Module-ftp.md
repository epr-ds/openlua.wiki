# `ftp`

[← Modules](Modules) · [API Reference](API-Reference)

A small anonymous, **read-only** FTP server rooted at the current working
directory. It runs on its own thread, supports passive mode only, and is meant
for pulling files off the Memory Stick from a PC on the same LAN.

| | | |
|---|---|---|
| **Status** | Implemented (read-only) |
| **Global** | `ftp` |
| **Source** | `engine/sys/ftp.c` |
| **Verification** | Host-tested; PPSSPP server not started; no real LAN |
| **Related** | [`wlan`](Module-wlan), [`files`](Module-files), [`socket`](Module-socket) |

## Quick start

```lua
if ftp.init() then
    print("FTP server on port 21, anonymous read-only")
    -- Leave the app running; browse ftp://<psp-ip>/ from a PC.
end

-- Before leaving the app:
ftp.term()
```

## Function reference

### `ftp.init()`

Starts the server rooted at the current working directory.

- Listens on port **21** by default.
- Set the `OPENLUA_FTP_PORT` environment variable before `ftp.init()` to use a
  different port (useful on the host or when port 21 is unavailable).
- Creates a background thread and acquires the network stack.

**Returns:** `true` on success, `false` when the network is unavailable, the
port cannot be listened on, or the thread cannot start. Calling it while the
server is already running returns `true`.

### `ftp.state()`

**Returns:** `true` while the server thread is running.

### `ftp.term()`

Stops the listener, joins/deletes the server thread and releases the network
reference.

**Returns:** `true`. Safe to call when the server is not running.

## Server behaviour

### Commands

| Command | Behaviour |
|---|---|
| `USER`, `PASS` | Accepted; no authentication is performed |
| `SYST`, `FEAT`, `TYPE`, `PWD`, `CWD`, `CDUP` | Supported |
| `PASV`, `EPSV` | Passive data connection |
| `LIST`, `NLST` | Directory listing |
| `SIZE` | File size |
| `RETR` | Download a file |
| `STOR`, `APPE`, `DELE`, `MKD`, `RMD`, `RNFR`, `RNTO`, `SITE` | Rejected with `550 Read-only server` |
| `PORT` | Rejected: `502 Active mode is not supported; use PASV` |
| Anything else | `502 Command not implemented` |

### Path handling

- Paths resolve below the process working directory at the time of each
  request; `ftp.init()` stores `"."`, not an absolute root.
- `..` traversal above the root is refused.
- Each path is limited to 16 components of 128 bytes.
- Directory listings are capped at 64 entries per command.

### Threading

- On PSP the server runs in a `sceKernel` thread; on the host it uses a
  `pthread`.
- Incoming data connections are served one at a time.
- `ftp.term()` closes the listener and waits for the thread to finish.

## Security

There is **no authentication**. While the server runs, any device that can
reach the PSP can read every file below the served directory.

- Start it only on a trusted LAN.
- Do not run it from a directory containing secrets or personal data.
- Always call `ftp.term()` before leaving the app.
- The server is read-only, so remote clients cannot write, delete or rename
  files through it.
- Traffic is plaintext FTP, including any credentials a client sends (they are
  ignored, but not protected).

## Notes and limits

- Passive mode only; active (`PORT`) transfers are not supported.
- Port 21 is privileged on the host; use `OPENLUA_FTP_PORT` there.
- No TLS/FTPS, no user accounts, no upload, no resume and no MLSD/MLST.
- The root follows the process working directory: `ftp.init()` stores `"."`
  and each request resolves it again, so a later `files.cdir()` moves the
  served tree. FTP `CWD`/`CDUP` only change the session's virtual path.
- The server uses the same shared network stack as [`wlan`](Module-wlan) and
  [`socket`](Module-socket). A disconnected WLAN means no client can reach it.
- Host tests exercise the protocol against a loopback client. PPSSPP was not
  used to start the server, so real-device file transfer needs a PSP on a LAN.

## Related

- [`wlan`](Module-wlan) — connect the PSP to the LAN first.
- [`files`](Module-files) — inspect or move the served directory.
- [`socket`](Module-socket) — custom TCP protocols.
- [API Reference](API-Reference) — conventions and module index.
