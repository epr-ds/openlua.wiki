# `usb`

[← Modules](Modules) · [API Reference](API-Reference)

Expose the PSP's Memory Stick over USB mass storage. Only the Memory Stick mode
is built into the standard EBOOT; UMD and flash modes need Sony's optional
`_usbdevice.prx` and are safe no-ops.

| | |
|---|---|
| **Status** | Restricted |
| **Global** | `usb` |
| **Source** | `engine/sys/usb.c` |
| **Verification** | Host-tested; PPSSPP-verified for state flags |
| **Related** | [`cam`](Module-cam), [`files`](Module-files), [`umd`](Module-umd) |

## Quick start

```lua
usb.mstick()

if usb.isactive() then
    print("USB mode active; connect the PSP to a PC")
end

-- Later, before switching to the camera:
usb.stop()
```

## Function reference

### Modes

| Function | Behaviour |
|---|---|
| `usb.mstick()` | Expose the Memory Stick |
| `usb.umd()` | No-op in the standard build |
| `usb.flash0()` | No-op in the standard build |
| `usb.flash1()` | No-op in the standard build |
| `usb.flash2()` | No-op in the standard build |
| `usb.flash3()` | No-op in the standard build |

All modes return nothing.

### `usb.stop()`

Stops the connection.

**Returns:** nothing.

### `usb.isconnected()`

**Returns:** `true` when a PC has taken the USB connection.

### `usb.isactive()`

**Returns:** `true` when a mode was activated.

`isactive` reports whether activation was attempted successfully, even without
a USB cable. `isconnected` reports whether the PC has actually established the
link.

## Why UMD and flash modes are no-ops

`mstick` uses the standard `USBBusDriver` + `USBStor_Driver` pair and is the
only mode built in.

The `umd`/`flash*` modes need Sony's optional `pspUsbDevice` library
(`_usbdevice.prx`), which is not loaded on a normal CFW boot. Statically
importing it makes the EBOOT fail to load with `8002013C`
(`SCE_KERNEL_ERROR_LIBRARY_NOTFOUND`), so the standard build omits it and those
calls are safe no-ops: nothing is exposed and `isactive` stays `false`.

They are not "read-only fallbacks"; the Memory Stick is simply the only
available target.

## USB and the camera

USB storage and the GO! CAM camera share the USB port and cannot be active at
the same time:

```lua
cam.term()        -- before usb.mstick()
usb.stop()        -- before cam.init()
```

## Notes and limits

- There is no USB serial, HID, audio or custom endpoint API.
- `usb.stop` does not eject or unmount the Memory Stick; it stops the USB
  connection.
- The standard build never exposes flash, so there is no path to USB flash
  writes through this API.
- Host builds keep every mode inactive and return `false` for the queries.
- PPSSPP 1.20.4 implements the `sceUsb` state flags, so `usb.mstick`,
  `isactive` and `isconnected` are PPSSPP-verified. It does not implement
  `_usbdevice`, matching the standard build's behaviour.
- Real UMD/flash USB modes need a CFW setup that loads `_usbdevice.prx` and a
  separate build; this API does not attempt that.

## Related

- [`cam`](Module-cam) — USB camera, mutually exclusive with storage.
- [`files`](Module-files) — manage the exposed storage tree.
- [`umd`](Module-umd) — disc probing.
- [Hardware Test Menu](Hardware-Test-Menu) — USB mode test.
