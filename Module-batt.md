# `batt`

[← Modules](Modules) · [API Reference](API-Reference)

Read-only battery telemetry. The read-only calls are safe to make every frame;
they do not change clock, charging or power state. The battery module is named
`batt` (not `battery`).

| | |
|---|---|
| **Status** | Implemented (read-only) |
| **Global** | `batt` |
| **Source** | `engine/sys/battery.c` |
| **Verification** | Host-tested with mocked values; PPSSPP-reported telemetry |
| **Related** | [`power`](Module-power), [`os`](Module-os), [`hw`](Module-hw) |

## Quick start

```lua
if batt.exists() then
    local percent = batt.lifepercent()
    local time    = batt.lifetime()
    local volts   = batt.volt()
    local temp    = batt.temp()

    screen.print(8, 8, string.format("%d%%  %s  %sV  %dC",
                                     percent, time, volts, temp))
end
```

## Function reference

### `batt.exists()`

**Returns:** `true` when a battery is present.

### `batt.charging()`

**Returns:** `true` while the battery is charging.

### `batt.low()`

**Returns:** `true` when the firmware reports a low battery.

### `batt.lifepercent()`

**Returns:** remaining charge percentage as a number. A negative value means
the reading is unavailable.

### `batt.lifetimemin()`

**Returns:** estimated remaining time in minutes. Negative when unavailable.

### `batt.lifetime()`

**Returns:** remaining time formatted as `H:MM`, or `"-"` when unavailable.

```lua
local t = batt.lifetime()      -- e.g. "4:35" or "-"
```

### `batt.temp()`

**Returns:** battery temperature in degrees Celsius. Negative when unavailable.

### `batt.volt()`

**Returns:** voltage in volts with two decimals, for example `"4.02"`, or
`"-"`.

### `batt.remaincap()`

**Returns:** remaining capacity in mAh as a decimal string, or `"-"`.

### `batt.fullcap()`

**Returns:** full capacity in mAh as a decimal string, or `"-"`.

### `batt.serial()`

**Returns:** `"-"`. No safe user-mode PSPSDK API exposes the battery serial.

### `batt.mode()`

**Returns:** `"-"`. No safe user-mode PSPSDK API exposes the battery mode.

### `batt.tonormal()`

**Returns:** `0`; mode changes are not implemented.

### `batt.topandora()`

**Returns:** `0`; mode changes are not implemented.

### `batt.toautoboot()`

**Returns:** `0`; mode changes are not implemented.

### `batt.backupbat(path)`

**Returns:** `0`; EEPROM backup is not implemented. The string path is
validated but never opened.

### `batt.restorebat(path)`

**Returns:** `0`; EEPROM restore is not implemented. The string path is
validated but never opened.

## Supported and unsupported calls

The last five calls accept OneLua signatures and always report failure. They
never write to flash, EEPROM or NAND. The public PSPSDK user-mode API has no
battery serial/mode or EEPROM access, so returning a safe failure is preferable
to issuing undocumented syscon commands.

| Area | Support |
|---|---|
| Presence, charging, low flag | Read-only |
| Percentage, remaining minutes, formatted lifetime | Read-only |
| Temperature, voltage | Read-only |
| Remaining/full capacity | Read-only string |
| Serial, mode | `"-"` |
| Normal/Pandora/autoboot mode changes | `0` |
| EEPROM backup/restore | `0` |

## Notes and limits

- Readings can be `-1`/`"-"` when the firmware or emulator does not expose the
  value. Always check before formatting.
- `batt.exists()` is the cheap guard; the remaining calls are still safe when it
  is false, but return unavailable values.
- The module never opens or writes a path. `backupbat`/`restorebat` are inert
  even if the path looks valid.
- Host tests use mocked battery values. The `battery.lua` demo shows what the
  current PPSSPP build reports; real-hardware values need a physical PSP.
- There is no charge counter reset, calibration or battery-history API.

## Related

- [`power`](Module-power) — AC state, suspend/standby and power-switch lock.
- [`os`](Module-os) — system information and clock control.
- [`hw`](Module-hw) — firmware/model identity and audio settings.
- [Hardware Test Menu](Hardware-Test-Menu) — battery readout on a PSP.
