# `math`

[← Modules](Modules) · [API Reference](API-Reference)

OneLua's integer helpers layered onto Lua 5.1's standard `math` table. OpenLua
extends the existing table rather than replacing it, so `math.floor`,
`math.sqrt`, `math.pi`, `math.sin` and the rest of the standard library keep
working.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `math` |
| **Source** | `engine/util/olmath.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`color`](Module-color), [`ecs`](Module-ecs) |

## Quick start

```lua
local speed = math.minmax(input, 0, 30)
local flags = math.bitor(__CROSS, __START)
local bits  = math.bitand(flags, 0xFF)
local mask  = math.bitnot(0x0F)
```

## Function reference

### `math.minmax(x, min, max)`

Clamps `x` into the inclusive range `[min, max]`.

```lua
math.minmax(45, 0, 30)     --> 30
math.minmax(-5, 0, 10)     --> 0
math.minmax(12, 0, 30)     --> 12
```

The comparison uses Lua numbers, so fractional values work. If `min` is
greater than `max`, the two comparisons are applied in order and the result
follows the implementation (`x < min` first, then `x > max`). Pass a valid
range.

**Returns:** a number.

### `math.bitnot(bit)`

Bitwise NOT of a 32-bit integer.

```lua
math.bitnot(0x0F)          --> -16
math.bitnot(0)             --> -1
```

**Returns:** a signed 32-bit Lua number. The high bit is represented as a
negative value.

### `math.bitand(a, b)`

Bitwise AND of two 32-bit integers.

```lua
math.bitand(0xAA, 0xCC)    --> 136
```

**Returns:** a signed 32-bit Lua number.

### `math.bitor(a, b)`

Bitwise OR of two 32-bit integers.

```lua
math.bitor(0xAA, 0xCC)     --> 238
```

**Returns:** a signed 32-bit Lua number.

## Operand rules

Bitwise operands must be integral values in the range `[-2^31, 2^32-1]`.
Fractional values and values outside that range raise a `math` error:

```lua
math.bitand(1.5, 2)        -- error: bitwise operand must be a 32-bit integer
math.bitand(2^40, 1)       -- error
```

Results are signed 32-bit integers. Use this when a result crosses `0x7FFFFFFF`:

```lua
local r = math.bitor(0x7FFFFFFF, 1)   -- -2147483648 (0x80000000)
```

If you need an unsigned display, add `2^32`:

```lua
local u = r < 0 and (r + 4294967296) or r
print(string.format("0x%08X", u))
```

## Standard library

Everything from Lua 5.1 remains available, including:

- `math.abs`, `math.ceil`, `math.floor`, `math.max`, `math.min`, `math.mod`
- `math.sqrt`, `math.pow`, `math.exp`, `math.log`, `math.log10`
- `math.sin`, `math.cos`, `math.tan`, `math.asin`, `math.acos`, `math.atan`,
  `math.atan2`, `math.deg`, `math.rad`
- `math.fmod`, `math.modf`, `math.random`, `math.randomseed`
- constants `math.pi` and `math.huge`

OpenLua's vendored Lua also accepts OneLua compound assignment (`+=`, `-=`,
`*=`, `/=`, `%=`, `^=`) and provides `table.unpack` as an alias for `unpack`.
Those are language-level extensions, not part of the `math` table.

## Notes and limits

- There is no `math.clamp`; use `math.minmax`.
- Bitwise helpers take exactly two operands (`bitnot` takes one). To combine
  several flags, nest calls or build the value with arithmetic.
- Operand validation is strict: passing a string that looks numeric still goes
  through `luaL_checknumber` and may be accepted by Lua's coercion, but
  fractional results raise. Prefer integer variables.
- The standard Lua 5.1 `math.random` generator is not cryptographic. Do not use
  it for secrets.
- `math.minmax` does not validate `min <= max`; results with an inverted range
  are defined by the two sequential comparisons, not by a clamp.

## Related

- [`ecs`](Module-ecs) — component maths and frame updates.
- [`color`](Module-color) — channel values and ABGR words.
- [API Reference](API-Reference) — conventions and module index.
