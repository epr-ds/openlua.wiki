# `hw`

[← Modules](Modules) · [API Reference](API-Reference)

Hardware identity and audio settings. Calls that need kernel-only IDStorage or
syscon access keep their OneLua signatures but return documented fallbacks; the
EBOOT never imports a kernel driver.

| | |
|---|---|
| **Status** | Implemented (subset) |
| **Global** | `hw` |
| **Source** | `engine/sys/hardware.c` |
| **Verification** | Host-tested; PPSSPP-verified where HLE exists |
| **Related** | [`os`](Module-os), [`power`](Module-power), [`sound`](Module-sound) |

## Quick start

```lua
local model = hw.getmodel()        -- "Emulator", "Go" or "UNK"
local fw    = hw.firmware()        -- e.g. "6.60"
local level = hw.volume()          -- 1..30
local muted = hw.mute() == 1
local phones = hw.headphone() == 1
```

## Identity

### `hw.getmodel()`

**Returns:** `"Emulator"` when the system nickname is PPSSPP's default,
`"Go"` when `ef0:/` reports non-zero capacity, otherwise `"UNK"`.

A zero-capacity `ef0:` stub (PPSSPP, or a non-Go model whose CFW exposes one) is
not treated as a Go. `getmodel` cannot reliably distinguish Fat/Slim/3000.

### `hw.firmware()`

**Returns:** the firmware version from `sceKernelDevkitVersion()`, for example
`"6.60"`, or `"UNK"` when unavailable.

### Kernel-only identity fields

These keep OneLua signatures and return safe fallbacks:

| Function | Returns | Reason |
|---|---|---|
| `hw.region()` | `"--"` on PSP; `"America"` on host | IDStorage is kernel-only; the host build returns a fixed placeholder |
| `hw.baryon()` | `"UNK"` | Syscon is kernel-only |
| `hw.tachyon()` | `"UNK"` | Syscon is kernel-only |
| `hw.pommel()` | `0` | Syscon is kernel-only |
| `hw.fuseid()` | `"UNK"` | Fuse data is kernel-only |
| `hw.fusecfg()` | `"UNK"` | Fuse data is kernel-only |
| `hw.kirk()` | `"UNK"` | Kirk data is kernel-only |
| `hw.spock()` | `"UNK"` | Spock data is kernel-only |
| `hw.nandseed()` | `"UNK"` | IDStorage is kernel-only |
| `hw.ofwinitial()` | `"UNK"` | Factory firmware is in IDStorage |
| `hw.board()` | `"UNK"` | Motherboard data is kernel-only |
| `hw.gen()` | `"UNK"` | Motherboard generation is kernel-only |
| `hw.pandora()` | `false` | Pandora detection needs syscon |
| `hw.nand()` | `"UNK"` | NAND size needs kernel/IDStorage |

## Volume and mute

### `hw.volume()`

**Returns:** the current `/CONFIG/SYSTEM/SOUND/main_volume` value (normally
`1..30`).

### `hw.volume(level)`

Clamps `level` to `1..30`, writes `main_volume`, and returns the clamped level.

```lua
local applied = hw.volume(24)
```

### `hw.mute()`

**Returns:** `1` when `/CONFIG/SYSTEM/SOUND/mute` is set, otherwise `0`.

### `hw.mute(mode)`

Clamps `mode` to `0`/`1` and writes `mute`.

**Returns:** `nil`.

Volume and mute use the firmware sound registry through `libpspreg`. On a real
PSP the registry write is attempted and persisted when the category is
available. PPSSPP 1.20.4 does not expose the `/CONFIG/SYSTEM/SOUND` category,
so OpenLua keeps a session-local `27`/`0` fallback there; writes update that
session value but do not change PPSSPP's mixer.

Volume changes are registry settings, **not** per-channel `sound.vol()` mixer
levels.

## Audio route and headphone

### `hw.headphone()`

**Returns:** `1` when the headphone is connected, otherwise `0`, from
`sceHprmIsHeadphoneExist()`.

### `hw.audioout()`

**Returns:** the current `sceAudioRoutingGetMode()` value: `0` headphones, `1`
speakers, or `-1` on error.

### `hw.audioout(mode)`

Selects `0` headphones or `1` speakers.

**Returns:** `0` on success, a negative value on error.

PPSSPP 1.20.4's `sceAudioRoutingGetMode` HLE always reports `0`, even though
the default route is speakers; `hw.audioout(mode)` still selects and restores
the route. The PSP value is passed through directly.

## LEDs

### `hw.led(led, state)`

Requests an LED state.

**Returns:** `0` on success, a negative value on error. PSP builds return `-1`
because `sceSysconCtrlLED` is kernel-only; host mocks accept LED indices
`0..3`.

LED indices follow OneLua:

| Index | LED |
|---|---|
| `0` | Memory Stick |
| `1` | WLAN |
| `2` | Power |
| `3` | Bluetooth |

No LED call crashes or changes hardware from the user-mode build.

## Notes and limits

- Identity calls that need kernel access return `"UNK"`, `"--"`, `0` or
  `false`; they never import a kernel driver or issue syscon commands.
- `hw.getmodel()` cannot distinguish Fat/Slim/3000. Use the tester's declared
  profile when the exact model matters.
- `hw.volume`/`hw.mute` are firmware registry settings. They do not change the
  mixer level of an individual `sound` handle.
- PPSSPP's registry and audio-route HLE are incomplete; the documented fallbacks
  keep scripts deterministic there.
- `hw.led` is present for source compatibility but has no effect on real
  hardware from user mode.
- There is no battery, power-switch or firmware-update API here; those live in
  [`batt`](Module-batt) and [`power`](Module-power).

## Related

- [`os`](Module-os) — clocks, memory and system strings.
- [`power`](Module-power) — AC state and suspend.
- [`sound`](Module-sound) — per-sound mixer volume.
- [Hardware Test Menu](Hardware-Test-Menu) — model/volume/route tests.
