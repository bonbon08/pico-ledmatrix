# Technical report: Pico LED matrix 16×16

[Deutsch](../technischer-bericht.md) | **English**

As of: October 2026 · Author: bonbon · License: [MIT](../../LICENSE)

## 1. Summary

Four WS2812B matrices with 8×8 LEDs each form a display of 16×16 pixels. A Raspberry Pi Pico (RP2040) with MicroPython drives them over a single data
line. Power comes exclusively from the USB port of the PC.

The project has four parts:

| Part | Contents | Size |
|---|---|---|
| Library | `matrix.py`: coordinates, dimming, brightness compensation, current limiter | approx. 80 lines |
| Demos | 26 animations in `demos/`, one per file, plus an image player | approx. 3,800 lines |
| PC tools | GUI, senders for sound, video, screen and keyboard, preview | approx. 2,000 lines |
| Case | parametric OpenSCAD model with pixel grid and diffuser | 3 STL parts |

The most important technical points:

- **USB is enough as the power supply**, because each colour is limited to 16 of 255 and a current limiter dims the whole image when too many LEDs are
  bright.
- **One matrix comes from a different batch** and is about twice as bright. This is compensated per colour channel with rounded fixed-point arithmetic,
  so that all four matrices change their colour levels at the same time.
- **Outputting an image takes about 8 ms.** Most of this is the WS2812 protocol itself (7.7 ms for 256 LEDs). The conversion runs as native code
  (`@micropython.viper`).
- **All PC–Pico protocols consist only of printable characters**; otherwise a byte 0x03 could abort the program on the Pico.
- **Every demo also runs on the PC**, with mock-ups of the hardware. This provides preview images and a live preview in the GUI.

## 2. Hardware

### 2.1 Components and wiring

| Component | Details |
|---|---|
| Controller | Raspberry Pi Pico (RP2040, 2 × Cortex-M0+ at 125 MHz, 264 KB RAM, 2 MB flash) |
| Display | 4 × WS2812B matrix 8×8 (64 LEDs each, 65 × 67 mm) |
| Data line | GP22 → DIN matrix 1 → DOUT → DIN matrix 2 → … → matrix 4 |
| Power | 5 V from VBUS (USB), common GND |

The chain runs through the matrices column by column, but within a matrix row by row and not in a zigzag:

```
seen from the front        LED index in the chain
┌─────────┬─────────┐
│    1    │    3    │      matrix m (0–3) = (x // 8) · 2 + (y // 8)
│ (0–63)  │(128–191)│      index = m · 64 + (y mod 8) · 8 + (x mod 8)
├─────────┼─────────┤
│    2    │    4    │      (0,0) is at the top left
│(64–127) │(192–255)│
└─────────┴─────────┘
```

The formula is in `matrix.xy()`. All demos draw in screen coordinates and know nothing about the wiring.

The Pico outputs the data at 3.3 V, while the WS2812B, at 5 V, actually expects at least 3.5 V. In this setup it works without a level shifter. The
README lists countermeasures in case a replica flickers.

### 2.2 Current budget

A WS2812B draws up to about 60 mA at full white, so 256 LEDs would need more than 15 A. A USB 2.0 port supplies 500 mA.

| Consumer | Current (estimated) |
|---|---|
| Quiescent current of the LED drivers, 0.6–1 mA per LED, even when off | 150–250 mA |
| Light at `MAX = 16` (approx. 1.25 mA per LED on average) | approx. 320 mA |
| Pico | approx. 25 mA |
| **Total** | **approx. 500 mA** |

There are two levels of limiting:

1. **`MAX = 16`:** each colour channel is mapped from 0–255 to 0–16, i.e. about 6 % of full brightness. Demos still always specify colours in the full range.
2. **Current limiter `BUDGET`:** `show()` adds up all 768 channel values. If the sum exceeds `256 × 255`, the whole image is dimmed by the same factor. This
   corresponds to a rainbow in which each LED has a sum of 255. A white full-screen image (sum `256 × 765`) is therefore dimmed to a third.

**Measurement:** VSYS was measured through ADC3 (GP29). The voltage fell evenly from 4.71 V (all LEDs off) to 4.61 V at `MAX = 22`, without a collapse. The
limit in the code is therefore 22. For more brightness, an external 5 V power supply connected directly to the matrices is needed.

### 2.3 Different LED batches

Matrix 1 is clearly brighter than the other three: red and green about twice as bright, blue about 1.45 times. This only became apparent with single-colour
test images. It is compensated with a table `GAIN` per matrix and channel:

```python
GAIN = ((0.5, 0.5, 0.69), (1, 1, 1), (1, 1, 1), (1, 1, 1))
```

The values were matched by eye, not measured. A replica with other matrices will probably need different values.

**Rounding:** with only 17 brightness levels (0–16), a colour visibly jumps from level to level. At first, values were rounded down. Matrix 1, with half the
factor, then changed its levels at different times from the others, and in slow colour gradients it looked as if it was reacting with a delay. Since then,
values are rounded to the nearest level everywhere (`(x · f + 127) // 255`), which puts the switching points of all matrices close together.

## 3. Software on the Pico

### 3.1 Image pipeline in `matrix.py`

```mermaid
flowchart LR
    D["Demo<br/>m.set / m.buf[:] = …"] --> B["buf<br/>768 bytes RGB<br/>0–255, chain order"]
    B --> S["_sum (viper)<br/>sum of all channels"]
    S --> K["Factor k<br/>1024 or 1024·BUDGET/sum"]
    B --> R["_render (viper)<br/>× mul[i] × k, round, RGB→GRB"]
    K --> R
    R --> N["neopixel.write()<br/>7.7 ms transfer"]
```

- `buf` already holds the colours in the order of the LED chain. Demos with a fixed background copy it in one step with `m.buf[:] = BG` instead of calling
  `set()` 256 times.
- On import, a factor `mul[i] = round(MAX · GAIN · 1024 / 255)` is precomputed for each of the 768 channel positions (fixed point ×1024). `show()` therefore
  needs no floating point.
- `_render` computes `(src · mul · k + 2¹⁹) >> 20` per channel, applying both fixed-point factors at once, with rounding. The intermediate value stays below
  2³¹ (255 · 1024 · 1024 ≈ 2.7 · 10⁸) and thus fits viper's 32-bit integers.
- The result goes directly into the buffer of the `neopixel` driver in GRB order.

**Time needed:** the WS2812 protocol transfers 24 bits per LED at 1.25 µs per bit. 256 LEDs therefore need 7.68 ms, plus the reset pause. Measured, `show()`
takes about 8 ms. The conversion itself thus costs almost nothing, and more than about 120 frames per second are physically impossible with a single data line.
The demos run at 20–40 frames per second.

### 3.2 Structure of a demo

Each demo is a standalone script that is copied to the Pico as `main.py` and starts on power-up. The pattern:

```python
import time
import matrix as m

FRAME_MS = 40                       # time budget per frame
BG = …                              # static background, precomputed once

while True:
    t = time.ticks_ms()
    …                               # advance the state, draw
    m.show()
    time.sleep_ms(max(0, FRAME_MS - time.ticks_diff(time.ticks_ms(), t)))
```

Frame times (`FRAME_MS`) range from 25 ms (visualiser) to 50 ms (robot). According to the project rules, every new demo is measured on the Pico to check that
computation and `show()` together stay below `FRAME_MS`. The individual measurements are not documented.

### 3.3 Performance techniques

The RP2040 has no floating-point unit, and MicroPython bytecode is about 100 times slower than C. A loop over 256 pixels with `m.set()` and floating point
quickly costs more than the whole frame budget. The techniques used:

| Technique | Where | Effect |
|---|---|---|
| `@micropython.viper` with integers | 10 demos and the image player, including fire, elements, dirt block, cobblestone, AI core, video | pixel loops run as native machine code |
| Fixed point instead of floating point | `matrix.py`, 3D demos | no software floating-point routines in the inner loop |
| Precompute the background, `buf[:] = BG` | aquarium, bongo cat, duck, Mampf, shooter, terminal | one memory copy instead of 256 function calls |
| Palettes and tables | fire (heat → colour), video and image player (index table for reordering) | colour computation replaced by lookup |
| Coefficients per face instead of per pixel | dirt block, cobblestone | 6 coefficients per cube face per frame; the texture coordinate then depends linearly on the pixel position |
| `gc.collect()` every 8 frames | elements, AI core, Mampf, shooter, terminal | short, predictable pauses instead of rare long ones |

viper has limitations that came up several times in the project: no chained comparisons (`0 <= x < 16`), no `random`, only 32-bit integers without overflow
protection.

### 3.4 Memory

After startup, about 190 KB of heap are free. Large allocations failed nevertheless: if a demo first creates many small objects (lists, tuples, strings), the
heap is then so fragmented that 4 KB in one piece are no longer available. All demos therefore create large `bytearray`s at the very beginning, before anything
else.

The top-down race computes a track of 64 × 64 pixels at startup (about 4 seconds, with a progress bar) and keeps it in three `bytearray`s of 4 KB each, which
it creates first. The image player `_bild.py` reads GIFs from flash frame by frame, so that even 400 frames (approx. 300 KB) do not have to fit in RAM.

### 3.5 Clock without a battery

The Pico has no battery-backed real-time clock. After plugging it in, the time is 1 January 2021, and the clock demo then shows a blinking `-- --`. When
uploading, `mpremote rtc --set` sets the PC time, and `main.py` is started with `exec "import main"` instead of a reset, because a reset would clear the time
again.

## 4. Communication PC → Pico

### 4.1 Basics

The Pico appears on the PC as a USB serial device (`/dev/ttyACM*`, vendor ID `0x2E8A`). A running demo reads from `sys.stdin`, non-blocking through
`select.poll()`, and keeps drawing even if nothing arrives.

The serial interface is also MicroPython's REPL. A byte `0x03` (Ctrl+C) triggers a `KeyboardInterrupt` on the Pico and aborts the demo. All protocols therefore
use **only printable ASCII characters**. Binary data is converted to characters.

Every demo that receives data has a **demo mode**: if nothing arrives for a while, it animates itself. It thus also works without a PC and in the PC preview with
an empty stdin.

### 4.2 Protocols

| Sender → demo | Format | Rate |
|---|---|---|
| `visualizer.py` → `visualizer.py` | 16 characters `'0' + level` (level 0–64 per frequency band), then `\n` | approx. 40 lines/s |
| `video.py`, `bildschirm.py` → `video.py` | `#`, 768 characters `'0'`–`'o'` (6 bits per colour channel, RGB row by row), `\n` | tested up to 50 frames/s |
| `tastatur.py` → `bongocat.py`, `ente.py` | one character for the row per key press, `l` on release, `.` or `h` every second | event-driven |

**Visualiser:** the PC reads the sound with `parec` from the monitor of the default output (PipeWire or PulseAudio), computes an FFT over 2048 values and
combines them into 16 logarithmically spaced bands from 40 Hz to 16 kHz. The volume is adjusted automatically. If no data arrives for 2 seconds, the Pico shows
a waiting animation.

**Video:** ffmpeg decodes, crops and scales down to 16×16 by area averaging. yt-dlp resolves links from video sites. One frame is 770 bytes, so 50 frames per
second are about 38 KB/s. The Pico decodes with viper and reorders into chain order through a precomputed table. Every 5 seconds it reports its frame rate. If it
cannot keep up, the sender skips frames so that the video stays in time. 6 bits per channel are enough because only 17 levels remain after dimming anyway.

**Screen:** on Wayland, capture goes through xdg-desktop-portal and PipeWire (GStreamer via python-gobject). The sharing permission is stored as a token so that
the selection dialog only appears once. On X11, ffmpeg captures the screen. The format is the same as for video.

**Keyboard:** `tastatur.py` reads the events directly from `/dev/input/event*`. This works on Wayland and regardless of the active window, but requires the user to
be in the `input` group. This is a real security risk: all programs of this user may then read the keyboard. The sender therefore sends as little as possible, and
never the key itself:

| Character | Meaning |
|---|---|
| `q` | key in the upper rows pressed (Esc, F keys, digits, Q row) |
| `a` | key in the middle row (A row, Enter, Caps Lock) |
| `y` | key in the lower row (Y row on a German keyboard, Shift, Ctrl, Alt, Space) |
| `k` | other key (arrows, numeric keypad, …) |
| `l` | a key was released |
| `.` / `h` | heartbeat, every second: no key held / at least one held |

The row is derived from the Linux key code. This describes the position of the key, not its label, and is therefore the same for QWERTZ and QWERTY. Automatic key
repeat while holding is ignored. The heartbeat `.` resets the hold counter on the Pico, so the duck does not get stuck if an `l` is lost.

### 4.3 File format `bild.bin`

For your own images and GIFs, the GUI converts everything on the PC and uploads one file:

```
b"LEDB" | number of frames (uint16 LE) | per frame: duration in ms (uint16 LE) + 768 bytes RGB, row by row
```

The player on the Pico reads the frames one by one from flash and reorders them into chain order with viper.

## 5. Software on the PC

### 5.1 Preview without hardware

`tools/vorschau.py` runs a demo unchanged in CPython. Beforehand it replaces the modules `matrix` and `micropython` with mock-ups:

- `matrix` draws into a buffer; `xy()` simply counts row by row.
- `@micropython.viper` becomes a function that does nothing. The type annotations `ptr8`, `ptr16` and `ptr32` are provided as names so that the code can be
  compiled at all.
- In **image mode**, time advances by exactly 40 ms per frame, regardless of computing time. With a fixed random seed, the images are reproducible. The output is a
  PNG with the requested frame numbers side by side.
- In **live mode** (`--live`), real time runs and each `show()` writes 768 bytes to stdout, which the GUI reads.

This leads to two rules for demos: they may only use the functions of `matrix.py`, and they must run with an empty stdin without getting stuck in a loop without
`sleep_ms`.

Most errors in a new demo (orientation, colours, sizes) already show in this preview. Run time, memory, brightness and the look of the colours on the real LEDs are
not visible there.

### 5.2 GUI

`tools/gui.py` is a Tkinter application with five tabs: demos, image/GIF, video & screen, OS logo and tools.

```mermaid
flowchart TB
    G["gui.py (Tkinter)"] -->|"subprocess, output to the log"| M["mpremote<br/>cp / run / rtc / exec / reset"]
    G -->|"subprocess, 768 bytes per frame"| V["vorschau.py --live"]
    G -->|"starts after the upload"| S["Senders<br/>visualizer / tastatur / video / bildschirm"]
    M --> P["Pico (USB serial)"]
    S --> P
```

- **Pico access** always goes through `mpremote` as a subprocess (`uvx mpremote` if it is not installed). The commands run in a background thread; their output
  reaches the log through a queue. Directly after a reset, the Pico takes 1–3 seconds to reappear on USB. The GUI recognises typical error messages from this period
  and tries again.
- **Port conflict:** a running sender occupies the serial interface. The GUI ends it before every `mpremote` call.
- **Demo list:** every file in `demos/` that does not start with `_` appears automatically. Names and descriptions come from a table in the GUI or from the header
  comment of the demo.
- **Image/GIF:** Pillow scales (fit, crop, stretch, optionally without smoothing for pixel art) and raises the brightness of all frames by the same factor so that
  GIFs do not flicker.

### 5.3 Start and update

The GUI can add itself to the application menu (`~/.local/share/applications/ledmatrix.desktop`). The entry starts `tools/starten.sh`. It first runs
`git pull --ff-only` with a 10-second time limit and no password prompt, then starts the GUI. It passes the result (up to date, updated or not possible) in an
environment variable, and the GUI writes it to the log. Without a network, on another branch or with local changes in the way, the existing version starts.

## 6. Case

The case is described parametrically in OpenSCAD (`gehaeuse/gehaeuse.scad`) and consists of three parts:

- **Front frame:** 0.6 mm diffuser with an 8 mm deep grid of 16×16 cells behind it. The walls sit between two LEDs each and thus also on the joints of the matrices.
  The diffuser is printed in white, followed by a filament change to black, so that no cell shines into its neighbour.
- **Back cover:** 38 mm of interior space, corner holders for the boards, a holder for the Pico with a USB opening, keyholes for hanging it up.
- **Measuring gauge:** a thin plate with rows of holes spaced 8.0 to 8.5 mm apart.

External dimensions 148.6 × 152.6 × 50 mm. Details are in [`gehaeuse/README.md`](../../gehaeuse/README.md) (German).

**Lessons from the first print:**

1. The holders in the middle and at the sides hit the cables behind the matrices. The cover is now 1 cm deeper and only has corner holders.
2. The grid did not fit. From the middle of each matrix, the LEDs were next to the cells, so the LED spacing is not 8 mm as assumed. The real value is determined with
   the measuring gauge and then entered in `pitch_x` and `pitch_y`.

## 7. Development process

New demos follow a fixed process (described in the Claude Code skill `.claude/skills/neue-demo/SKILL.md`):

1. Decide on the idea and pixel art. No replicas of particular games or characters; own graphics and names.
2. Render the preview on the PC and look at it.
3. Run it on the Pico and measure the frame time against `FRAME_MS`; speed it up with the techniques from 3.3 if necessary.
4. Look at it on the real matrix. Only then is a demo considered finished, because brightness and the look of the colours cannot be judged in the preview.
5. Add the README, GUI entry and preview image, then commit.

A large part of the code was created together with the AI assistant Claude Code. The project rules for this are in `CLAUDE.md`.

## 8. Limits and open points

| Point | Status |
|---|---|
| LED spacing for the case | unknown; measurement with the gauge is pending |
| Brightness compensation | matched by eye, only valid for these four matrices |
| Brightness | limited to approx. 6 %; more only with a power supply |
| Data level 3.3 V on 5 V LEDs | works here; other setups may need a level shifter |
| Time of day | lost whenever it is unplugged (no RTC battery) |
| Frame times on the Pico | checked per demo but not documented systematically |
| PC tools | only tested on Linux. Keyboard (`/dev/input`), sound (`parec`) and screen (xdg-desktop-portal) are Linux-specific |
| Serial interface | only one program at a time: sender or `mpremote` |
| Keyboard sender | needs the `input` group and thus allows all of the user's programs to read the keyboard |
