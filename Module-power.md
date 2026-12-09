# `power`

[← Modules](Modules) · [API Reference](API-Reference)

Power-management calls. `plugged`, `lock`, `unlock` and `tick` are safe in a
frame loop; `suspend` and `off` change the console's power state.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `power` |
| **Source** | `engine/sys/power.c` |
| **Verification** | Host-tested with stubs; PPSSPP-verified where HLE exists |
| **Related** | [`batt`](Module-batt), [`os`](Module-os), [`hw`](Module-hw) |

## Quick start

```lua
if power.plugged() then
    screen.print(8, 8, "AC connected")
else
    screen.print(8, 8, string.format("%d%%", batt.lifepercent()))
end

power.tick()        -- keep the idle timer alive in a long frame
```

## Function reference

### `power.plugged()`

**Returns:** `true` when the AC adapter or charger is connected
(`scePowerIsPowerOnline()`).

### `power.suspend()`

Requests suspend. The call may not return until the console resumes.

**Returns:** `nil`.

### `power.lock()`

Locks the power switch.

**Returns:** `true` when the switch was locked (`scePowerLock(0)`).

### `power.unlock()`

Unlocks the power switch.

**Returns:** `true` when the switch was unlocked (`scePowerUnlock(0)`).

### `power.tick()`

Resets the idle timer with `scePowerTick(PSP_POWER_TICK_ALL)`.

**Returns:** `nil`.

### `power.off()`

Requests standby through `scePowerRequestStandby()`, the closest safe
user-mode operation.

**Returns:** `nil`.

## Behaviour and caveats

- **Idle timer:** `power.tick()` is **not** called automatically by
  `screen.flip()`. Long-running scripts that must stay awake should call it
  periodically.
- **No software power-off:** the public PSPSDK has no user-mode software
  power-off function. `power.off()` requests standby, not a guaranteed full
  shutdown. Use the PSP's hardware power switch for a true power-off.
- **Blocking:** `power.suspend()` and `power.off()` may block until the console
  wakes. Do not call them from a render pass or with unsaved state.
- **Locking:** `power.lock()`/`power.unlock()` control the power switch; they
  do not disable the battery or charging.
- **Emulator:** PPSSPP 1.20.4 reports AC status and accepts `tick()`, but its
  HLE does not implement `scePowerLock`/`scePowerUnlock`; the tester labels
  those failures `HLE N/A`. PPSSPP does not model real suspend or standby.

## Safe use

```lua
-- Every frame
if power.plugged() then
    power.tick()
end

-- Explicit user action only
if menu.confirm_suspend then
    power.suspend()
end
```

The host build substitutes inert power stubs, and the `power.lua` demo never
calls `suspend()` or `off()`.

## Notes and limits

- These calls affect the whole console, not just the app. Save state before
  suspending or requesting standby.
- There is no battery-charge control, CPU/bus clock API (use [`os`](Module-os))
  or shutdown-with-confirmation dialog.
- `power.plugged()` reflects AC/charger presence, not whether the battery is
  charging; use `batt.charging()` for that.
- Return values are booleans for lock/unlock and `nil` for actions. Scripts
  that need to confirm a state change should query it afterwards.
- Calling `power.off()` in PPSSPP does not emulate a real standby transition.

## Related

- [`batt`](Module-batt) — battery telemetry and charging state.
- [`os`](Module-os) — CPU/bus clocks and system information.
- [`hw`](Module-hw) — firmware and audio settings.
- [Hardware Test Menu](Hardware-Test-Menu) — manual power tests.
