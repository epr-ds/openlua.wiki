# `timers`

[← Modules](Modules) · [API Reference](API-Reference)

Millisecond stopwatch objects. A timer starts as soon as it is created and can
be restarted, read, or frozen. `timers` is the original OpenLua table; the
OneLua `timer` table exposes the same operations as module functions.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `timers`, `timer` |
| **Source** | `engine/util/timers.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`buttons`](Module-buttons), [`os`](Module-os) |

## Quick start

```lua
local clock = timers.new()       -- starts immediately, 0 ms offset

while true do
    local elapsed = clock:time() / 1000
    clock:reset()                -- restart the frame timer

    if elapsed > 3 then
        -- a blocked frame (load, video, network) took over three seconds
    end

    screen.flip()
end
```

The methods return integer milliseconds. `time`/`gettime` keep advancing;
`stoptime` freezes the value and returns the same result on repeated calls:

```lua
local benchmark = timers.new()
-- ... work ...
local ms = benchmark:stoptime()  -- freezes now; repeat calls return the same value
```

## Creating timers

### `timers.new([offsetMs])` / `timer.new([offsetMs])`

Creates a timer and starts it immediately. `offsetMs` is an optional initial
elapsed value; it defaults to `0` and negative values clamp to `0`.

```lua
local t = timers.new(1000)   -- already reports 1000 ms and keeps counting
```

**Returns:** a timer userdata with a `__gc` metamethod.

## Object methods

### `t:start()`

Restarts the timer from its base offset. The base is the value passed to
`timers.new` or the last `reset`, not the current elapsed value.

**Returns:** the new elapsed value (`offsetMs`).

### `t:time()` / `t:gettime()`

Returns the elapsed time in milliseconds. While running, the value is computed
from the monotonic start point and the base offset; it never decreases.

**Returns:** integer milliseconds.

### `t:stoptime()`

Freezes the timer at its current elapsed value and returns it. Calling
`stoptime` again returns the same frozen value. `start`/`reset` restart the
timer.

**Returns:** integer milliseconds.

### `t:reset([offsetMs])`

Restarts the timer with a new base offset. The offset defaults to `0`; negative
values clamp to `0`.

```lua
t:reset(500)     -- restart, already 500 ms elapsed
```

**Returns:** the new elapsed value.

### `t:startreset([offsetMs])`

Alias for `reset`.

## Module-function form

OneLua's `timer` table is registered with the same functions. Every call takes
the timer as its first argument:

```lua
local clock = timer.new()
timer.start(clock)
local elapsed = timer.time(clock)
local frozen  = timer.stoptime(clock)
timer.reset(clock, 0)
timer.startreset(clock, 250)
```

The two tables are equivalent:

| Object form | Module form |
|---|---|
| `t:start()` | `timer.start(t)` |
| `t:time()` | `timer.time(t)` |
| `t:gettime()` | `timer.gettime(t)` |
| `t:stoptime()` | `timer.stoptime(t)` |
| `t:reset(ms)` | `timer.reset(t, ms)` |
| `t:startreset(ms)` | `timer.startreset(t, ms)` |

`timers` keeps only `timers.new`; the object methods live on the timer
userdata's metatable. There is no `timers.start(t)` module function — use the
method or the `timer` table.

## Timing model

- The clock uses `gettimeofday`, so it is wall-clock based, not CPU-cycle
  based. A suspend/resume or a long blocking call is reflected in elapsed time.
- `time` is monotonic per timer: the stored elapsed value only increases while
  running, even if the host clock jumps backwards.
- `start`/`reset` set the base offset and a fresh start point. They do not add
  to the previous elapsed value.
- `stoptime` is idempotent until the timer is restarted.
- Timers are userdata; dropping the last reference frees them with `__gc`.

## Notes and limits

- Resolution is milliseconds. Sub-millisecond timing is not exposed.
- `timers.new` starts the timer; there is no "created but stopped" state.
- Passing a non-timer to a method raises a Lua error.
- `timer.new` and `timers.new` create equivalent objects; a timer created by
  one table works with the other's functions.
- The module does not sleep or yield. For a frame delay use `os.delay(ms)` or
  `screen.flip()`.

## Related

- [`os`](Module-os) — `os.delay` and wall-clock helpers.
- [`buttons`](Module-buttons) — autorepeat intervals measured in frames.
- [API Reference](API-Reference) — conventions and module index.
