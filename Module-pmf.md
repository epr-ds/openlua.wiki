# `pmf`

[← Modules](Modules) · [API Reference](API-Reference)

Play PSP PSMF/PMF video with ATRAC3+ audio through `sceMpeg`. `pmf.run` is
blocking: it returns after the movie finishes, is stopped, or fails.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `pmf` |
| **Source** | `engine/video/pmf.c` |
| **Verification** | Host-tested; PPSSPP-verified through a captured audio dump; PSP playback pending |
| **Related** | [`sound`](Module-sound), [`screen`](Module-screen), [`buttons`](Module-buttons) |

## Quick start

```lua
function onPmfPlay(playing)
    if playing then
        buttons.read()
        if buttons.cross or buttons.start then
            pmf.stop()
        end
    end
end

pmf.run("assets/intro.pmf")
```

## Function reference

### `pmf.run(path [, x, y])`

Opens and plays a PMF/PSMF file, blocking until playback ends. `x` and `y`
default to `0, 0` and place a smaller clip on the 480x272 screen; a full-screen
480x272 clip covers it.

**Returns:** nothing after playback finishes. Raises on a bad header, a missing
file, a decoder failure, or when another movie is already active.

```lua
pmf.run("assets/splash.pmf")          -- full screen at 0,0
pmf.run("assets/logo.pmf", 120, 80)   -- smaller clip
```

### `pmf.play()`

Resumes playback after `pmf.pause()`.

**Returns:** nothing.

### `pmf.pause()`

Requests a pause at the next frame boundary. The pause takes effect through the
playback loop, not instantly inside the current frame.

**Returns:** nothing.

### `pmf.stop()`

Stops playback and restores the previous display buffer. Safe to call from the
`onPmfPlay` callback.

**Returns:** nothing.

## The `onPmfPlay` callback

If a global function named `onPmfPlay` exists, the player calls it:

- `onPmfPlay(true)` for every displayed frame;
- `onPmfPlay(false)` on every pause update.

The callback runs from inside `pmf.run`, so it can call `pmf.pause()`,
`pmf.play()` or `pmf.stop()`.

```lua
function onPmfPlay(playing)
    if not playing then return end

    buttons.read()
    if buttons.circle then
        pmf.stop()
    elseif buttons.start then
        pmf.pause()
    end
end
```

Avoid long work in the callback: it directly delays video and audio. Poll input
with one `buttons.read()` per callback, not per button test.

## Format support

- **Container:** PSMF/PMF only. MP4 containers are not supported.
- **Video:** decoded with the PSP `sceMpeg` libraries.
- **Audio:** ATRAC3+ played through `sceAudioOutputBlocking`.
- The file must be a valid PMF with a header the PSP decoder accepts. A bad
  header raises rather than playing a partial movie.

## Placement and display

- `x`, `y` position the video rectangle. Full-screen content is 480x272 and
  covers the display at `0, 0`.
- Playback manages the display buffer directly; `screen.flip` is not needed
  while a movie is running.
- `pmf.stop()` restores the previous display buffer before returning.
- The callback timing follows displayed frames, so an audio-only or stalled
  stream may call it less often.

## Notes and limits

- `pmf.run` blocks the Lua thread. Input, timers and other modules only progress
  through the callback.
- Only one movie can be active; a nested `pmf.run` raises
  `playback already active`.
- There is no seek, playback-speed, volume, subtitle or track-selection API.
- `pmf.play`, `pmf.pause` and `pmf.stop` are playback controls, not a general
  media session. Calling them with no active movie is a no-op.
- Do not call `pmf` from inside another render pass or while a 3D scene is
  being submitted.
- ATRAC3+ decoding is verified through a PPSSPP WAV dump; a physical PSP
  playback run is still pending.

## Related

- [`sound`](Module-sound) — standalone audio playback.
- [`screen`](Module-screen) — 2D frame presentation.
- [`buttons`](Module-buttons) — input polling inside the callback.
- [API Reference](API-Reference) — conventions and module index.
