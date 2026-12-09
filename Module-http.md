# `http`

[← Modules](Modules) · [API Reference](API-Reference)

Synchronous HTTP/1.x client. `http.request` returns a response table;
`getfile`/`postfile` download a successful response body straight to disk.
`https://` is rejected because PSPSDK has no TLS client.

| | | |
|---|---|---|
| **Status** | Implemented (HTTP only) |
| **Global** | `http` |
| **Source** | `engine/sys/http.c` |
| **Verification** | Loopback host tests; PPSSPP refusal path; no real LAN |
| **Related** | [`socket`](Module-socket), [`wlan`](Module-wlan), [`files`](Module-files) |

## Quick start

```lua
-- Small API response
local resp, err = http.request("GET", "http://example.com/api/status")
if resp and resp.status == 200 then
    print(resp.body)
end

-- Download a file
if http.getfile("http://example.com/data.json", "data.json") then
    local value = json.load("data.json")
end

-- POST a form body
local body = "name=Enrique&score=1200"
http.postfile("http://example.com/submit", "reply.txt", body)
```

## Function reference

### `http.request(method, url [, body])`

Performs one HTTP request and returns the complete response.

- `method` is sent as given: `GET`, `POST`, `PUT`, etc.
- A non-`nil`, non-empty `body` adds
  `Content-Type: application/x-www-form-urlencoded` and `Content-Length`. An
  empty string is treated as no body: neither header is sent.
- Only `http://` URLs are accepted.

**Returns:** a response table, or `nil, "request failed"`.

| Field | Type | Meaning |
|---|---|---|
| `status` | number | HTTP status code |
| `reason` | string | Reason phrase |
| `url` | string | Original URL |
| `body` | string | Response body |
| `length` | number | Body length in bytes |
| `headers` | table | Name-to-value response headers |

```lua
local resp = http.request("POST", "http://example.com/echo", "x=1")
print(resp.status, resp.headers["Content-Type"], resp.length)
```

### `http.getfile(url, path [, background])`

Requests `url` with `GET` and, on a **2xx** response, writes the body to
`path`. An existing file is overwritten.

OneLua's third argument (background download) is validated but the request
still runs synchronously.

**Returns:** `true` on success, `false` otherwise.

### `http.postfile(url, path, body [, length])`

Same as `getfile`, but with `POST` and the given body. `length` defaults to the
whole body and is clamped to it.

**Returns:** `true` on success, `false` otherwise.

### `http.term()`

Clears the in-memory cookie jar and per-session state.

**Returns:** nothing.

## Redirects and cookies

- Follows up to **4** redirects for `301`, `302`, `303`, `307` and `308`.
- Keeps up to **8** `Set-Cookie` values in memory and sends them on subsequent
  requests until `http.term()`.
- Cookies are not persisted to disk and have no path/domain/expiry handling.

## Limits

| Item | Limit |
|---|---|
| URL length | 2048 bytes |
| Response headers | 16 KB |
| Response body | 16 MB |
| Connect timeout | 15 seconds |
| Redirects | 4 |
| Stored cookies | 8 |
| Schemes | `http://` only |

Requests are synchronous and block the Lua thread. There is no progress
callback or streaming API; the whole body is buffered before it is returned or
written.

## Notes and limits

- `https://` fails: PSPSDK has no TLS client, and there is no certificate
  validation.
- There is no proxy, authentication header helper, multipart upload, gzip
  decoding or background thread.
- `getfile`/`postfile` write only 2xx bodies. A 3xx final response or a 4xx/5xx
  error leaves the destination untouched and returns `false`.
- `http.getfile` can write any path the application can write. Validate
  untrusted URLs and paths.
- Traffic is plaintext. Do not send credentials over untrusted networks.
- The cookie jar is global to the module, not per-host.
- A request that exceeds the body limit fails rather than truncating.
- Host tests use loopback; PPSSPP verification covers the refused-request path
  only. Real-world requests need a connected PSP.

## Related

- [`socket`](Module-socket) — raw TCP when you need a custom protocol.
- [`wlan`](Module-wlan) — connect a WiFi profile first.
- [`json`](Module-json) — parse a downloaded JSON body.
- [`files`](Module-files) — move or archive downloaded files.
- [API Reference](API-Reference) — conventions and module index.
