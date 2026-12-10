# Installation

OpenLua runs from a folder on a Memory Stick (`ms0:`) or the PSP Go internal
storage (`ef0:`). It does **not** install anything and does **not** write to
flash.

## Requirements

- A PSP with a custom firmware (CFW) or homebrew enabler that can launch
  homebrew from `PSP/GAME`.
- A Memory Stick PRO Duo (or the PSP Go internal storage / M2 card).
- A USB cable or card reader to copy files.
- Optional: [PPSSPP](https://www.ppsspp.org/) for desktop testing.

Tested boot configuration so far:

| Model | Firmware | CFW | Result |
|---|---|---|---|
| PSP-1001 (Fat) | 6.61 | PRO-C (Infinity) | Boots and runs; non-interactive START batch passed (225 checks, 0 fail). `v0.1.4` fixes the `v0.1.3` live-demo navigation bug; interactive retest pending |

Other models and firmwares are expected to work but have not been verified on
physical hardware. See [Compatibility & Status](Compatibility-and-Status).

## Option A — prebuilt release (recommended)

1. Open the [Releases](https://github.com/epr-ds/openlua/releases) page.
2. Download `openlua-tester-<version>.zip`.
3. Extract the `PSP/` folder to the root of the Memory Stick
   (`ms0:/`) or the PSP Go internal storage (`ef0:/`).
4. The result should look like:

```text
ms0:/PSP/GAME/OpenLua/EBOOT.PBP
ms0:/PSP/GAME/OpenLua/script.lua
ms0:/PSP/GAME/OpenLua/assets/
ms0:/PSP/GAME/OpenLuaProbe/EBOOT.PBP    (boot probe, optional)
```

5. On the PSP, open **Game → Memory Stick** and launch **OpenLua**.

Each release also contains:

- `openlua-<version>.EBOOT.PBP` — standalone tester EBOOT;
- `openlua-probe-<version>.EBOOT.PBP` — minimal `8002013C` boot probe;
- `SHA256SUMS.txt` — checksums for every asset.

Verify downloads with:

```bash
sha256sum -c SHA256SUMS.txt
```

## Option B — build it yourself

See **[Building](Building)** for the Docker and local-toolchain instructions.
Then copy `EBOOT.PBP`, your `script.lua` and `assets/` into
`PSP/GAME/OpenLua/`.

## Choosing a script

The engine always runs the file named `script.lua` next to `EBOOT.PBP`.

- To run a demo, copy it as `script.lua`:

  ```bash
  cp demos/smoke.lua /media/PSP/PSP/GAME/OpenLua/script.lua
  ```

- Paths in scripts are relative to the **working directory** (the app folder),
  not to the script file. Keep `assets/` next to `EBOOT.PBP`.

See [Demos](Demos) for the full list.

## If OpenLua does not start

If the XMB reports **`8002013C`**, read
[Troubleshooting → 8002013C](Troubleshooting#8002013c-library-not-found).

Quick check: launch **OpenLuaProbe** (in the same ZIP). It is a minimal EBOOT
that writes `openlua_probe.txt`.

- Probe runs, OpenLua does not → the console can run homebrew; report the probe
  log.
- Probe also fails → the CFW/HEN or the launcher is the problem, not OpenLua.

## Uninstall

Delete `PSP/GAME/OpenLua/` (and `PSP/GAME/OpenLuaProbe/`). No other files are
installed. Saves and reports created by scripts live either in the app folder
or under `PSP/OPENLUA_TEST/`; remove those if you do not need them.

## Next

- [Quick Start](Quick-Start)
- [Hardware Test Menu](Hardware-Test-Menu)
