# Quick Start

This page gets a minimal script running on a PSP or in PPSSPP.

## 1. Deploy the engine

Follow [Installation](Installation). You need at least:

```text
PSP/GAME/OpenLua/EBOOT.PBP
PSP/GAME/OpenLua/script.lua
PSP/GAME/OpenLua/assets/        (if your script loads assets)
```

## 2. Write `script.lua`

OpenLua runs exactly one script: `script.lua` in the app directory. A minimal
frame loop looks like this:

```lua
local bg  = color.new(16, 24, 48)
local red = color.new(255, 0, 0)
local f   = font.new("assets/font.png", 8, 16)

screen.font(f)

while true do
    screen.clear(bg)
    draw.fillrect(20, 20, 120, 4, red)
    screen.print(20, 40, "Hello PSP")
    screen.flip()
end
```

Important points:

- `screen.flip()` presents the frame. In a 2D loop, always include it. On the
  PSP, audio runs on its own thread; host builds pump the software mixer here.
- `color.new(r, g, b)` builds a color value.
- `font.new(path, cellW, cellH)` loads a fixed-cell PNG sheet. You can also use
  `font.load("oneFont.pgf")`, `sfont.load(...)`, or rely on `oneFont.pgf`
  beside the EBOOT at startup.
- Paths are relative to the app directory, not to the script file.

## 3. Add assets

Copy the `assets/` folder from the repository next to `EBOOT.PBP`. The example
uses `assets/font.png`.

## 4. Run it

- **PSP:** launch **OpenLua** from the Game menu.
- **PPSSPP:** open `EBOOT.PBP` or point PPSSPP at the app folder. Use a desktop
  GPU backend; software rendering can be slow or unstable.

## 5. Read input

```lua
buttons.read()                 -- update the global buttons table once a frame

if buttons.cross then          -- pressed this frame
    -- X was just pressed
end
if buttons.held.circle then    -- held down
    -- O is held
end
if buttons.released.start then -- released this frame
    -- START was just released
end
```

`buttons.read()` also returns the raw mask and analog values if you prefer the
old form:

```lua
local mask, lx, ly = buttons.read()
if mask & __CROSS ~= 0 then
    -- X is held
end
```

See [`buttons`](Module-buttons) for the full field and constant list.

## 6. Use images

```lua
local img = image.load("assets/test_sheet.png", 64, 64)

image.reset(img)
image.blitsprite(img, 60, 80, 0)
image.fliph(img, true)
image.blitsprite(img, 140, 80, 1)
```

Image functions work both as module calls (`image.getw(img)`) and as methods
(`img:getw()`).

## Fonts on a real PSP

All three loaders work on hardware:

- `font.load(path)` — revision-2 PGF decoded in-process, with a same-stem
  `.png` fallback. No `sceLibFont`/`libfont.prx` needed.
- `font.new(path, cellW, cellH)` — fixed-cell PNG sheet.
- `sfont.load(path)` — classic variable-width SFont.

At startup the engine looks for `oneFont.pgf` (then `oneFont.png`) beside the
EBOOT and makes it the default for `screen.print`. If neither file exists, call
`font.setdefault`/`screen.font` before printing. See [`font`](Module-font) and
[`sfont`](Module-sfont).

## Next steps

- [Modules](Modules) — every module with its own reference page.
- [API Reference](API-Reference) — conventions and the module directory.
- [Demos](Demos) — runnable examples for each subsystem.
- [Hardware Test Menu](Hardware-Test-Menu) — validate the engine on a console.
