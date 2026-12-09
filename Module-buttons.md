# `buttons`

[← Modules](Modules) · [API Reference](API-Reference)

Read the PSP controller once per frame. `buttons.read()` fills the global
`buttons` table with OneLua-style booleans and sub-tables, and still returns the
raw controller values for code written against older OpenLua builds.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `buttons` |
| **Source** | `engine/input/buttons.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`timers`](Module-timers), [`screen`](Module-screen) |

## Quick start

```lua
while true do
    buttons.read()

    if buttons.cross then
        fire()
    end
    if buttons.held.left then
        move_left()
    end
    if buttons.released.start then
        pause()
    end

    local lx, ly = buttons.analogx, buttons.analogy
    screen.flip()
end
```

Call `buttons.read()` once per frame, before testing the fields. The booleans
are edge-triggered: `buttons.cross` is true only on the frame Cross goes down,
not while it is held. Use `buttons.held.cross` for the held state.

## Function reference

### `buttons.read()`

Polls the pad once and updates the global `buttons` table.

**Returns:** the legacy three-value form:

```lua
local mask, lx, ly = buttons.read()
```

| Value | Meaning |
|---|---|
| `mask` | Raw `sceCtrl` button bitmask |
| `lx` | Raw left-stick X, `0..255` (`128` centre) |
| `ly` | Raw left-stick Y, `0..255` (`128` centre) |

The same values are available in the OneLua-style fields below, where the
analog values are signed.

### `buttons.interval([delay, interval])`

Enables d-pad and shoulder autorepeat. `delay` is the number of frames before
the first repeat; `interval` is the number of frames between repeats. With no
arguments, autorepeat is disabled.

```lua
buttons.interval(20, 5)   -- 20-frame delay, then repeat every 5 frames
buttons.interval()        -- off
```

Autorepeat affects the D-pad and L/R triggers; repeated pulses appear in the
same edge fields as a fresh press. Negative values clamp to zero. If
`interval` is omitted it defaults to `0`, which enables the initial press but
no repeats.

**Returns:** nothing.

### `buttons.analogtodpad([deadzone])`

Merges analog-stick movement into the D-pad state. `deadzone` is `0..127`;
`0` (the default) disables the conversion. Larger values require more stick
travel before a direction is reported.

```lua
buttons.analogtodpad(32)
```

**Returns:** nothing.

### `buttons.waitforkey([mask])`

Blocks until a button is pressed, sleeping in 1 ms slices.

- With a `mask`, returns when any masked button is down. This form returns no
  values.
- Without a mask, waits for any button and returns the pressed bitmask.

```lua
buttons.waitforkey(__START)               -- wait for Start
local hit = buttons.waitforkey()          -- wait for any, return mask
```

**Returns:** nothing with a mask; the hit bitmask without one.

### `buttons.homepopup(mode)`

Accepted for OneLua source compatibility. The user-mode build does not control
the HOME popup; the argument is ignored.

**Returns:** nothing.

### `buttons.assign()`

Reports the controller's accept-button assignment.

**Returns:** `1`, reporting Cross as the accept button.

## `buttons` table fields

After `buttons.read()`:

| Field | Type | Meaning |
|---|---|---|
| `select`, `start` | boolean | Pressed this frame |
| `up`, `down`, `left`, `right` | boolean | Pressed this frame |
| `l`, `r` | boolean | Pressed this frame |
| `L`, `R` | boolean | Legacy aliases for `l`/`r` |
| `triangle`, `circle`, `cross`, `square` | boolean | Pressed this frame |
| `note` | boolean | Pressed this frame |
| `hold` | boolean | HOLD switch is active (held state, not an edge) |
| `analogx`, `analogy` | number | Signed stick position, `-128..127` |
| `held` | table | Boolean fields for buttons currently held |
| `released` | table | Boolean fields for buttons released this frame |

```lua
if buttons.held.circle and buttons.released.cross then
    -- circle is down while cross was just released
end
```

`held` and `released` use the same lowercase field names plus the uppercase
`L`/`R` aliases. They are rebuilt on every `read()`.

## Button constants

The bitmask constants are global:

| Constant | Button |
|---|---|
| `__SELECT` | Select |
| `__START` | Start |
| `__UP`, `__DOWN`, `__LEFT`, `__RIGHT` | D-pad |
| `__L`, `__R` | Shoulder triggers |
| `__TRIANGLE`, `__CIRCLE`, `__CROSS`, `__SQUARE` | Face buttons |
| `__NOTE` | Note |
| `__HOLD` | Hold switch |

Use them with the raw mask or `waitforkey`:

```lua
local mask = buttons.read()
if mask & __CIRCLE ~= 0 then
    confirm()
end
buttons.waitforkey(__CROSS)
```

> There is no `buttons.pressed(mask)` helper in this build. Use the boolean
> fields, `buttons.held`, or test the raw mask returned by `read()`.

## Notes and limits

- `buttons.read()` uses `sceCtrlPeekBufferPositive`; it reads the latest pad
  state without consuming a buffered sample.
- Call it exactly once per frame. Calling it twice in one frame makes the
  second call see no new edges, so presses can be missed by the first caller.
- Analog-to-D-pad conversion is applied before edge detection, so generated
  D-pad directions also produce press/release edges.
- `buttons.hold` is the state of the HOLD switch, not a one-frame edge. It is
  refreshed on each read.
- The global table starts with every field `false`, `analogx`/`analogy` at `0`
  and empty `held`/`released` tables, so reads before the first poll are safe.
- `buttons.assign()` always returns `1`; there is no runtime button-assignment
  query in the public PSPSDK surface.

## Related

- [`timers`](Module-timers) — frame timing and input repeat helpers.
- [`screen`](Module-screen) — present the frame after polling.
- [`osk`](Module-osk) — system keyboard input.
- [API Reference](API-Reference) — conventions and module index.
