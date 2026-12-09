# `os`

[← Modules](Modules) · [API Reference](API-Reference)

OneLua's PSP system surface layered onto Lua 5.1's standard `os` table.
`os.time`, `os.date` and `os.exit` remain the stock Lua functions; the entries
below add PSP information, clocks and a few compatibility stubs.

| | |
|---|---|
| **Status** | Implemented (subset) |
| **Global** | `os` |
| **Source** | `engine/sys/os.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`hw`](Module-hw), [`batt`](Module-batt), [`power`](Module-power), [`files`](Module-files) |

## Quick start

```lua
print(os.getdate())
print(os.nick(), os.mac(), os.language())

local fs = os.infoms0()
if fs then
    print(string.format("%.1f / %.1f MB used",
                        fs.used / (1024 * 1024), fs.max / (1024 * 1024)))
end

if os.cpu() > 222 then
    os.cpu(222)
end
```

## Time and identity

### `os.delay(ms)`

Sleeps for `ms` milliseconds. Non-positive values return immediately.

**Returns:** nothing.

### `os.getdate()`

**Returns:** local time as `DD/MM/YYYY @ HH:MM:SS` from
`sceRtcGetCurrentClockLocalTime()`.

### `os.nick()`

**Returns:** the PSP nickname through `sceUtilityGetSystemParamString()`, or
`""` when unavailable. Host builds return `"OpenLua"`.

### `os.mac()`

**Returns:** the WLAN MAC as uppercase `XX:XX:XX:XX:XX:XX`, or all-zero when
unavailable. Host builds return a fixed synthetic MAC.

### `os.language()`

**Returns:** the uppercase system language name, or `"UNKNOWN"`. Host builds
return `"ENGLISH"`.

### `os.password()`

**Returns:** `""`. PSPSDK has no public user-mode parental-password API.

## Memory and clocks

### `os.ram()`

**Returns:** free program memory in bytes — system free plus the unused part of
the newlib heap reservation.

### `os.totalram()`

**Returns:** total program memory cached when the module registered — system
free plus the full heap reservation. This is not physical installed RAM.

### `os.cpu()`

**Returns:** current CPU clock in MHz. OpenLua boots at 333 MHz by default.

### `os.cpu(mhz)`

Requests a CPU clock in the `1..333` range. Invalid values are a no-op. This
changes the CPU clock only, not the bus clock.

**Returns:** nothing.

```lua
os.cpu(222)     -- lower power draw
```

### `os.bus()`

**Returns:** current bus clock in MHz. The boot default is 166 MHz.

## Storage information

### `os.infoms0()`

**Returns:** a table `{ max, free, used }` in bytes for `ms0:/`, or `nil` when
the device or capacity is unavailable.

### `os.infoef0()`

**Returns:** the same fields for `ef0:/`, or `nil` on non-PSP-Go models and
hosts.

```lua
local fs = os.infoef0()
if fs then
    print(fs.free, fs.used, fs.max)
end
```

Filesystem capacities are reported in bytes. On the host, `os.infoms0()` maps
to the current directory so the table shape is testable, while `os.infoef0()`
returns `nil`. PPSSPP may return an all-zero `statvfs`; OpenLua treats a zero
capacity as unavailable and returns `nil`.

## Firmware and restart

### `os.cfw()`

**Returns:** `"HOST"` in host builds, otherwise `"UNK"`; no reliable public CFW
detector exists.

### `os.versiontxt()`

**Returns:** trimmed `flash0:/etc/version.txt` contents, or `""` when
unreadable. Host builds return `"HOST"`.

### `os.restart()`

Relaunches the current `EBOOT.PBP` through
`sceKernelLoadExec(cwd/EBOOT.PBP)`. A host call is a no-op.

**Returns:** nothing. This is PSP-only and destructive by design.

## Compatibility stubs

### `os.message(msg [, mode])`

Accepted for OneLua compatibility; no dialog is created. Without `mode` it
returns nothing; with a mode it returns `-1`.

### `os.messagebox(title, msg)`

No dialog is created.

**Returns:** `0`.

### `os.initprx(path [, argv])`

No module is loaded.

**Returns:** `0`.

### `os.stopprx(id)`

No module is stopped.

**Returns:** `false`.

### `os.requiere(path)`

No module is loaded.

**Returns:** `0`.

Dialog and PRX calls are intentionally scoped out of this pass. They accept the
OneLua argument shapes and return the documented failure/no-selection values
without opening a utility dialog, loading a PRX or changing module state.

## Standard `os` functions

The standard Lua 5.1 entries remain available:

- `os.time`, `os.date`, `os.difftime`
- `os.clock`, `os.getenv`, `os.setlocale`
- `os.remove`, `os.rename`, `os.tmpname`
- `os.exit`

OpenLua does not override `os.exit`; host tests never call it, and `os.restart`
is the explicit relaunch path.

## Notes and limits

- `os.getdate` returns a formatted string; there is no table-returning variant.
- `os.mac()` requires the WLAN hardware; an unavailable address is all zeros,
  not `nil`.
- `os.ram()`/`os.totalram()` report program-visible memory, not physical RAM.
- `os.cpu(mhz)` does not change the bus clock and may not persist across a
  restart.
- `os.infoms0()`/`os.infoef0()` return `nil` rather than a zero-filled table
  when capacity is unavailable.
- The stubs are deliberate: they never open a dialog, load a PRX or change
  module state.
- `os.restart()` is destructive. It is never called by the host tests or the
  demo, and there is no automatic restart path.

## Related

- [`hw`](Module-hw) — model/firmware identity, volume and audio route.
- [`batt`](Module-batt) — battery telemetry.
- [`power`](Module-power) — AC state and power actions.
- [`files`](Module-files) — filesystem operations.
