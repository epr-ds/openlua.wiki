# `ecs`

[← Modules](Modules) · [API Reference](API-Reference)

A built-in Entity Component System. `ecs.world()` (or `ecs.new()`) creates an
independent world; entities are userdata handles and components are ordinary
Lua values. Slots carry a generation, so a destroyed entity's handle stays dead
even when the slot is reused.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `ecs` |
| **Source** | `engine/ecs/ecs.c` |
| **Verification** | Host-tested; generational-handle behaviour covered by the host suite |
| **Related** | [`math`](Module-math), [`timers`](Module-timers) |

## Quick start

```lua
local w = ecs.world()
local player = w:spawn()

w:set(player, "position", { x = 0, y = 0 })
w:set(player, "velocity", { x = 60, y = 0 })

w:system("move", { "position", "velocity" }, function(e, dt)
    local p, v = w:get(e, "position"), w:get(e, "velocity")
    p.x = p.x + v.x * dt
    p.y = p.y + v.y * dt
end)

w:update(1 / 60)

for e in w:query("position", "velocity") do
    local p = w:get(e, "position")
    draw.fillrect(p.x, p.y, 8, 8, color.white)
end
```

## Creating a world

### `ecs.world()` / `ecs.new()`

Creates an independent world. Both names return the same kind of userdata.
Worlds do not share entities, components or systems.

**Returns:** a world handle with methods below.

## Entity methods

### `w:spawn()` / `w:create()`

Creates a live entity and returns its handle. Handles are userdata with
`__tostring` and `__eq`.

**Returns:** an entity handle.

```lua
local e = w:spawn()
print(e)                 -- safe even after destruction
```

### `w:destroy(e)`

Destroys the entity and drops its components in one step. The slot's generation
is bumped so old handles remain dead.

**Returns:** `true` on success; `false` if the handle was already dead or
belongs to another world.

### `w:alive(e)`

**Returns:** `true` while the handle still names a live entity in this world.

### `w:count()`

**Returns:** the number of live entities.

### `w:clear()`

Destroys every entity and component, keeps registered systems, and bumps every
slot generation.

**Returns:** the number of entities destroyed.

## Component methods

Components are keyed by string name and can be any Lua value except `nil`.
`false` is a present value; `nil` means absent.

### `w:set(e, name, value)`

Stores a component. Passing `nil` removes the component.

```lua
w:set(e, "health", 100)
w:set(e, "frozen", false)    -- present, and w:has() returns true
w:set(e, "health", nil)      -- removed
```

**Returns:** `true` on success; `false` for a stale or foreign handle.

### `w:get(e, name)`

**Returns:** the component value, or `nil` when absent or the handle is dead.

### `w:has(e, name)`

**Returns:** `true` when the component is present, including when its value is
`false`.

### `w:remove(e, name)`

**Returns:** `true` only if the component existed and was removed.

## Queries

### `w:query(...)`

Returns an iterator over live entities that have every named component, in slot
order. With no names it visits every live entity.

```lua
for e in w:query("position", "velocity") do
    -- only entities with both components
end

for e in w:query() do
    -- every live entity
end
```

The iterator closure keeps its world alive. Destroying the current entity
during iteration is safe, and slots reused behind the iterator cursor are not
visited twice. A later query does see a reused slot.

**Returns:** an iterator function.

## Systems

### `w:system([name], filter, fn)`

Registers a system and returns its `{ name, filter, enabled }` table. The filter
table is copied, so later changes to the caller's table do not affect the
system.

```lua
local move = w:system("move", { "position", "velocity" }, function(e, dt)
    -- ...
end)
move.enabled = false          -- skip without removing
```

The system name is optional; when omitted, the implementation supplies one.
Filters list required component names. Systems run in registration order.

**Returns:** the system table.

### `w:remove_system(name)`

Removes a system by name. Safe to call during `update`: the system is skipped
immediately and the registration array is compacted at the next update.

**Returns:** `true` if a system with that name was found.

### `w:update(dt, ...)`

Runs enabled systems in registration order as `fn(entity, dt, ...)`. Extra
arguments are forwarded to every callback.

```lua
w:update(1 / 60, input)
```

A system can destroy the entity it is visiting; later systems in the same
update then skip it. Errors raised by a callback propagate out of `w:update`,
leaving the world usable.

**Returns:** the total number of callbacks run.

## Handles and generations

Each slot records a generation that is bumped on `destroy` and on `clear`. A
handle records the generation it was created with, so:

- a handle kept after destruction stays dead even if the slot is reused;
- a handle from another world is rejected the same way;
- a handle never dereferences a freed world — if the world is garbage-collected
  first, the handle is simply dead, and `tostring(e)` still works.

Components live in one table per slot, keyed by name, so reusing a slot never
inherits components from the previous entity. Table values keep their identity:

```lua
local shared = { hp = 10 }
w:set(e, "stats", shared)
assert(w:get(e, "stats") == shared)
```

Values are released when the entity is destroyed or the world is cleared. A
component lookup is two table operations (slot table, then name).

## Notes and limits

- A world is userdata with `__gc`; once it is collected, its entities are dead
  and cannot resurrect it.
- `w:query` iterators are snapshot-free: they walk live slots and check
  components as they go. Do not rely on a fixed list if systems spawn entities
  during iteration.
- Component names are strings. Numeric or table keys are not supported.
- `w:system` copies the filter, but not the callback or its upvalues.
- `w:clear` keeps systems, including disabled ones and their names.
- `w:update` is synchronous; there is no job system or parallel scheduler.
- Entity equality is world- and generation-aware, so `==` distinguishes a live
  handle from an old handle that happens to name the same slot.

## Related

- [`math`](Module-math) — clamping and integer helpers for systems.
- [`timers`](Module-timers) — frame delta timing.
- [API Reference](API-Reference) — conventions and module index.
