# `sound`

[← Modules](Modules) · [API Reference](API-Reference)

Load and play WAV, VMA/VOX and streamed MP3 audio through the PSP's eight
hardware channels. Sounds are 1-based handles; loading many sounds is fine, but
only eight can play at once.

| | |
|---|---|
| **Status** | Implemented |
| **Global** | `sound` |
| **Source** | `engine/snd/sound.c` |
| **Verification** | Host-tested; PPSSPP-verified |
| **Related** | [`pmf`](Module-pmf), [`screen`](Module-screen) |

## Quick start

```lua
local music = sound.load("assets/music.mp3")
local shot  = sound.load("assets/shot.wav")

sound.loop(music)
sound.vol(music, 70)
sound.play(music)

sound.play(shot)                  -- next free channel
sound.play(shot, 3)               -- reserve channel 3

-- later
sound.free(shot)
sound.free(music)
```

## Loading

### `sound.load(path)`

Loads audio from a path. The format is detected from the file contents and
extension:

| Format | Behaviour |
|---|---|
| WAV (PCM16) | Decoded fully into RAM at load time; capped at 8 MB |
| VMA / VOX | Decoded fully into RAM |
| MP3 | Streamed: the compressed file stays on the memory stick, one frame decoded per output chunk |

MP3 is detected from a `.mp3` extension, an `ID3v2` tag, or a raw MPEG frame
sync. MP3 sources of any sample rate are downmixed to mono and resampled to
44100 Hz, like WAV. S3M/other tracker formats are not supported.

**Returns:** a 1-based sound handle, or `nil` when the file cannot be loaded or
decoded.

Any number of sounds can be loaded at once: handles index a slot table that
grows on demand. The eight-channel limit applies to playback, not to resident
sounds.

## Playback

### `sound.play(handle [, channel])`

Starts playback. `channel` is `1..8`; omitting it (or passing `0`) reserves the
next free channel.

```lua
sound.play(handle)        -- auto channel
sound.play(handle, 1)     -- explicit channel 1
```

**Returns:** nothing. Raises for an unknown handle, an out-of-range channel or
when no channel is available.

### `sound.pause(handle [, mode])`

| `mode` | Action |
|---|---|
| `-1` or omitted | Toggle pause/resume |
| `0` | Resume |
| `1` | Pause |

**Returns:** nothing. Raises for an unknown handle.

### `sound.stop(handle)`

Stops playback, marks the sound as end-of-stream and releases its channel.

**Returns:** nothing. Raises for an unknown handle.

### `sound.free(handle)`

Stops the sound if needed, releases its channel and frees the loaded audio and
handle slot.

**Returns:** nothing. Freeing an unknown handle is a no-op.

## State queries

### `sound.loop(handle)`

Toggles looping and returns the new state.

```lua
if sound.loop(music) then
    -- looping is now on
end
```

**Returns:** boolean.

### `sound.looping(handle)`

**Returns:** the current loop flag as a boolean.

### `sound.playing(handle)`

**Returns:** `true` while the sound is playing and not paused.

### `sound.endstream(handle)`

**Returns:** `true` after playback finished naturally or was stopped.

## Volume and rate

### `sound.vol(handle [, pct])`

With a non-negative percentage, stores the sound's volume. With no percentage,
returns the current value. Values above `100` are stored and returned as given;
only the hardware output clamps them to `100`.

```lua
sound.vol(music, 60)
local v = sound.vol(music)       -- 60
```

**Returns:** the current integer volume percentage. Raises for an unknown
handle.

### `sound.rate(handle)`

**Returns:** the output sample rate. OpenLua's software channels always mix at
**44100 Hz**, the PSP hardware rate, so this is always `44100` for a valid
handle. Source files at other rates are converted at load/stream time.

## Channels and lifetime

- Channels are `1..8` and map to PSP hardware channels `0..7`.
- `sound.play` reserves a channel until `sound.stop`, `sound.free` or natural
  end of playback releases it.
- Explicitly reserving a channel that is still busy raises instead of silently
  stealing it.
- In PSP builds, each sound is fed by a small output thread using
  `sceAudioOutputBlocking`. Two private buffers keep playback gapless without
  rewriting a buffer the hardware is still reading. `screen.flip` is still the
  frame clock, but it does not pump PSP audio.
- On host builds, `screen.flip` pumps the software mixer so tests can run the
  same streaming path.

## Codec notes

- WAV is PCM16 only. Other WAV encodings are rejected at load time.
- VMA/VOX is decoded fully into RAM.
- MP3 uses the vendored minimp3 decoder and is streamed, so multi-megabyte
  music tracks do not need to fit in RAM.
- All playback is mono at 44100 Hz on the output side, matching the PSP
  hardware channel rate.
- There is no global mixer volume, pan, pitch or DSP effect API. `sound.vol` is
  per sound. `hw.volume` changes the firmware's system volume, not a channel
  level.

## Notes and limits

- A failed `sound.load` returns `nil`; playback calls with an invalid handle
  raise.
- Sounds are userdata-free integer handles; there is no automatic finalizer.
  Call `sound.free` when a sound is no longer needed.
- `sound.stop` leaves the handle allocated, so it can be played again;
  `sound.free` releases it.
- Loading is synchronous and can take noticeable time for a large WAV or VMA.
  MP3 is streamed but still performs an initial header probe.
- The PSP audio thread starts with playback; `screen.flip` does not need to be
  called at a particular rate for audio continuity, though it remains the
  frame clock for the rest of the app.

## Related

- [`pmf`](Module-pmf) — video with ATRAC3+ audio.
- [`screen`](Module-screen) — frame presentation.
- [`hw`](Module-hw) — system volume, mute and audio route.
- [Demos](Demos) — audio demos.
