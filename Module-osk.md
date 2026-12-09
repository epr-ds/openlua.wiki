# `osk`

[← Modules](Modules) · [API Reference](API-Reference)

Open the PSP system keyboard (OSK) and block until the user confirms or
cancels. The dialog is presented through the normal GE/display path.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `osk` |
| **Source** | `engine/sys/osk.c` |
| **Verification** | Host-tested; PPSSPP-verified for confirm/edit; cancel is PSP-only |
| **Related** | [`screen`](Module-screen), [`amg`](Module-amg), [`game`](Module-game) |

## Quick start

```lua
local name = osk.init("Player name", "Enrique")

if name then
    print("Hello, " .. name)
else
    print("Cancelled")
end
```

## Function reference

### `osk.init(desc, text [, type [, textmax [, lines [, mode]]]])`

Opens the system keyboard.

| Argument | Meaning | Default | Range |
|---|---|---|---|
| `desc` | Description shown by the dialog | required | string |
| `text` | Initial UTF-8 text | required | string |
| `type` | `1` normal keyboard, `2` numeric keypad | `1` | non-`2` values use normal |
| `textmax` | Maximum characters | `128` | clamped to `1..512` |
| `lines` | Visible input lines | `1` | clamped to `1..8` |
| `mode` | Keyboard language | `-1` (firmware) | `-1..10`; other values reset to `-1` |

**Returns:** the edited string on confirm, including `""` for an empty field;
`nil` on cancel or when the dialog cannot start/update.

```lua
local text = osk.init("Search", "", 1, 64, 1, 1)   -- English, 64 chars
```

## Language modes

`mode` uses the OneLua language list:

| Mode | Language |
|---|---|
| `0` | Japanese |
| `1` | English |
| `2` | Spanish |
| `3` | German |
| `4` | Italian |
| `5` | Dutch |
| `6` | Portuguese |
| `7` | Russian |
| `8` | Korean |
| `9` | Traditional Chinese |
| `10` | Simplified Chinese |
| `-1` | Firmware language |

PSPSDK has no Chinese enum, so modes `9` and `10` fall back to the firmware
default; other out-of-range values also use the firmware default.

## Keyboard types

- **Normal (`type = 1`)** uses `PSP_UTILITY_OSK_INPUTTYPE_ALL`.
- **Numeric (`type = 2`)** uses `PSP_UTILITY_OSK_INPUTTYPE_LATIN_DIGIT`.
- Any other `type` value behaves like normal.

## Display and state restoration

Before returning, the module:

- restores the previous clear colour;
- finishes any 3D scene;
- clears both display buffers;
- leaves the documented 2D GE state.

A normal `screen.*`/`draw.*` loop can resume immediately after `osk.init`.

> The call must not be made from inside a render pass. If `amg.begin()` is
> active, call `amg.mode2d(1)` or `amg.finish()` first. The module restores the
> 2D state before showing the dialog.

## Host and emulator behaviour

- On the host there is no dialog: `osk.init` validates and echoes the
  (truncated) text, and `osk._last()` exposes the resolved fields for tests.
  The host hook is not part of the public PSP API.
- PPSSPP verification covers the actual open, edit and confirm path.
- PPSSPP 1.20.4's utility HLE always reports
  `PSP_UTILITY_OSK_RESULT_CHANGED` and has no cancel button, so the `nil`
  (cancel) branch is covered by host tests and the PSP implementation only.

## Notes and limits

- Invalid argument types raise an `osk` error.
- `textmax` and `lines` are clamped, not rejected. A value of `0` becomes `1`; a
  huge value is capped.
- The initial text is UTF-8; the module does not transcode it.
- There is no non-blocking variant, no custom on-screen keyboard and no
  password/masking flag.
- The dialog uses the system keyboard, so its appearance and language support
  depend on firmware.
- Cancelling returns `nil`; confirming an empty field returns `""`. Test with
  `if text == nil` rather than `if not text` if an empty confirm must be
  handled differently.
- On a real PSP the dialog blocks the Lua thread; audio and other modules only
  progress through system callbacks.

## Related

- [`screen`](Module-screen) — 2D frame state.
- [`amg`](Module-amg) — finish the 3D scene before opening the keyboard.
- [`game`](Module-game) — read PBP metadata after user input.
- [Hardware Test Menu](Hardware-Test-Menu) — OSK test entry.
