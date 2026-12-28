# Pico LED matrix 16×16

[Deutsch](README.md) | **English**

Four inexpensive WS2812B 8×8 matrices on a Raspberry Pi Pico, forming a 16×16 pixel display powered only by USB.
The project includes 26 animations in MicroPython, a PC interface for uploading and streaming, and a case for 3D printing.

![All demos at a glance (PC preview)](bilder/uebersicht.png)

*The pictures are PC previews from `tools/vorschau.py`, not photos of the real matrix.*

**What it can do**

- **26 demos** that run without a PC: fire, fireworks, aquarium, clock, Game of Life, a physics sandbox, a raycasting shooter, two car races, rotating 3D blocks and more.
- **With the PC:** sound visualizer, live video and screen, your own images and GIFs, and a bongo cat and a duck that type along with every key press.
- **One GUI** (`tools/gui.py`) for everything, with a live preview of every demo on the PC. The GUI is in German.
- **No power supply needed:** `matrix.py` dims to about 6 % and limits the total current, so the 500 mA of a USB port are enough.
- **Parametric case** in OpenSCAD with pixel grid and diffuser.

**Quick start**

```bash
# Flash MicroPython onto the Pico (https://micropython.org/download/RPI_PICO/), then:
uvx mpremote cp matrix.py :matrix.py + cp demos/feuer.py :main.py + reset
# or do everything in the GUI (needs Python 3 with tkinter, Pillow, pyserial):
python tools/gui.py
```

**More documentation (German):** [technical report](docs/technischer-bericht.md) (design, power, image pipeline, protocols,
performance) and [case](gehaeuse/README.md) (printing, assembly, measuring the LED spacing).

## Hardware

| Part | Details |
|---|---|
| Controller | Raspberry Pi Pico (RP2040) with MicroPython |
| LEDs | 4 × WS2812B 8×8 (64 LEDs per matrix), connected in series |
| Data | **GP22** → DIN of matrix 1, DOUT → DIN of the next matrix, and so on |
| Power | 5 V from VBUS (USB) and GND shared with the Pico |

### Matrix arrangement

Order in the data chain (seen from the front):

```
┌─────────┬─────────┐
│    1    │    3    │
│ (0–63)  │(128–191)│
├─────────┼─────────┤
│    2    │    4    │
│ (64–127)│(192–255)│
└─────────┴─────────┘
```

Within each matrix the LEDs run row by row from left to right and then from top to bottom, not in a zigzag.

### Coordinates

`xy(x, y)` converts a coordinate to the LED index. (0,0) is top left, (15,15) bottom right:

```python
def xy(x, y):
    m = (x // 8) * 2 + (y // 8)          # which matrix (0–3)
    return m * 64 + (y % 8) * 8 + (x % 8)
```

## Power consumption and brightness

At full brightness a WS2812B draws up to about 60 mA for white. 256 LEDs would need more than 15 A, far too much for USB
(500 mA). `MAX` in `matrix.py` therefore limits each colour channel to **16 of 255**, about 6 %.

There is also a **current limiter**: `show()` adds up all colour values and dims the whole picture evenly if the sum exceeds
`BUDGET`. This keeps demos with many white or yellow pixels in the safe range too.

Rough estimate:

| Consumer | Current |
|---|---|
| Idle current of the LEDs (0.6–1 mA per LED, even when off) | 150–250 mA |
| Light at `MAX = 16` (about 1.25 mA per LED) | about 320 mA |
| Pico | about 25 mA |
| **Total** | **about 500 mA** |

That is roughly the limit of a USB 2.0 port.

> Without an external 5 V supply, do not set `MAX` above about 22. If you see flickering or crashes, go back to 12.
> With a power supply, feed the 5 V directly to the matrices and connect GND to the Pico.

## Demos

| File | Description |
|---|---|
| `demos/regenbogen.py` | rainbow rings from the centre outwards |
| `demos/bloecke.py` | falling blocks that stack up; full rows disappear |
| `demos/snake.py` | snake that plays by itself |
| `demos/gameoflife.py` | Conway's Game of Life with crossfades and colour by cell age |
| `demos/feuer.py` | campfire with flames, wind and rising sparks |
| `demos/uhr.py` | clock: hours above, minutes below, ring of seconds at the edge |
| `demos/rennen_oben.py` | car race from above with a moving camera |
| `demos/rennen_hinten.py` | car race from behind (pseudo-3D) with bends, sunset and oncoming traffic |
| `demos/shooter.py` | 90s-style first-person shooter that plays itself |
| `demos/visualizer.py` | sound visualizer with 16 frequency bars (needs `tools/visualizer.py` on the PC) |
| `demos/bongocat.py` | bongo cat that reacts to every key press on the PC (needs `tools/tastatur.py`) |
| `demos/ente.py` | typing duck that pecks at its keyboard on every key press (needs `tools/tastatur.py`) |
| `demos/mampf.py` | Mampf, a round blob that eats falling food |
| `demos/terminal.py` | old amber terminal with typed text and symbols |
| `demos/oslogo.py` | logo of the PC's operating system (created by `tools/oslogo.py`) |
| `demos/elemente.py` | physics sandbox with sand, water, lava and seeds |
| `demos/kikern.py` | rotating 3D armoured sphere with a glowing eye |
| `demos/video.py` | plays video from the PC (needs `tools/video.py`) |
| `demos/roboter.py` | small robot that looks, blinks, waves, dances and falls asleep |
| `demos/kopfstein.py` | Minecraft-style cobblestone block tumbling around all three axes |
| `demos/matrixcode.py` | green Matrix code rain |
| `demos/erdblock.py` | rotating 3D dirt block, optionally a grass block |
| `demos/feuerwerk.py` | fireworks with spheres, rings, golden rain and glitter |
| `demos/aquarium.py` | aquarium with fish, seaweed, treasure chest and bubbles |
| `demos/sternhimmel.py` | twinkling stars, crescent moon and occasional shooting stars |
| `demos/kirschbaum.py` | blue cherry tree at night with falling petals |

## Tools

| File | Purpose |
|---|---|
| `matrix.py` | shared library: coordinates, brightness, balancing, current limiter |
| `tools/gui.py` | GUI for everything |
| `tools/vorschau.py` | creates a preview image of a demo on the PC; `--live` runs it in real time |
| `tools/testbild.py` | test picture for checking the orientation |
| `tools/visualizer.py` | PC side of the sound visualizer |
| `tools/tastatur.py` | PC side of the bongo cat and the typing duck |
| `tools/oslogo.py` | converts the fastfetch logo to 16×16 and uploads it with the demo |
| `tools/video.py` | decodes video with ffmpeg (files, or links via yt-dlp) and streams it to the Pico |
| `tools/bildschirm.py` | streams the PC screen live to the Pico |
| `tools/starten.sh` | launcher for the menu entry: runs `git pull`, then starts the GUI |

## GUI

```bash
python tools/gui.py
```

It needs `tkinter`, Pillow and pyserial. Some functions need more: numpy and `parec` (visualizer), ffmpeg (video), fastfetch
(OS logo), python-gobject and gst-plugin-pipewire (screen on Wayland). `mpremote` is used if installed, otherwise it is
started through `uvx mpremote`.

- **Demos:** live preview, search, and upload by button, double-click or Enter. `matrix.py` is always sent along.
- **Bild / GIF** (image/GIF): open PNG, GIF, JPG, BMP or WebP, choose how it is fitted and upload it (at most 400 frames).
- **Video & Bildschirm** (video and screen): choose a file, link or this PC's screen, and set cropping, frame rate, colour and contrast.
- **OS-Logo:** choose a logo, adjust the contrast and upload it.
- **Werkzeuge** (tools): test picture, restart, switch off, set the clock, audio source, keyboard permissions, files on the Pico, add a menu entry.

New files in `demos/` appear in the list automatically. Files starting with `_` are not treated as demos.

## Installation by hand

You need [`mpremote`](https://docs.micropython.org/en/latest/reference/mpremote.html), for example through `uv`.
Upload the library once, then the demo you want as `main.py`:

```bash
uvx mpremote cp matrix.py :matrix.py
uvx mpremote cp demos/regenbogen.py :main.py + reset
```

`main.py` starts automatically at power-up. The `neopixel` driver is already included in MicroPython for the RP2040.

### Clock

The Pico has no battery-backed clock. After power-up or a hardware reset the clock blinks `-- --`. Take the time from the PC
when uploading, and start `main.py` without a reset:

```bash
uvx mpremote cp demos/uhr.py :main.py + rtc --set + exec --no-follow "import main"
```

### Sound visualizer

The PC captures the sound being played (PipeWire/PulseAudio), calculates 16 frequency bands and sends them to the Pico about
40 times a second. Without data, the Pico shows a blue waiting wave.

```bash
uvx mpremote cp demos/visualizer.py :main.py + reset
python tools/visualizer.py          # needs parec, numpy, pyserial; Ctrl+C stops it
```

While a PC tool is streaming it occupies the USB port, and `mpremote` does not work.

### OS logo

```bash
python tools/oslogo.py --upload                 # logo of this PC
python tools/oslogo.py --logo debian --upload   # another logo (list: fastfetch --list-logos)
python tools/oslogo.py --png /tmp/logo.png      # only look at it, upload nothing
```

### Video

```bash
uvx mpremote cp demos/video.py :main.py + reset
python tools/video.py film.mp4                       # play once
python tools/video.py film.mp4 --schleife --modus rand   # loop, whole picture with border
python tools/video.py "https://..." --fps 30         # link, 30 frames/s
```

Tested at 50 frames/s without dropouts.

### Screen

This uses the same receiver as video (`demos/video.py`). On Wayland, the desktop asks which screen to share the first time.
On X11, ffmpeg does the recording.

```bash
python tools/bildschirm.py                        # whole screen, black border above and below
python tools/bildschirm.py --bereich 0.25,0.25,0.5,0.5   # only the centre (x, y, width, height)
python tools/bildschirm.py --neu                  # choose the screen again
```

### Bongo cat and typing duck

`tools/tastatur.py` reads the keyboard directly from `/dev/input`, so it also works on Wayland and with any active window.
Your user must be in the `input` group:

```bash
sudo usermod -aG input $USER      # then log out and back in
uvx mpremote cp demos/bongocat.py :main.py + reset   # or demos/ente.py
python tools/tastatur.py
```

Only the fact that a key was pressed or released and its keyboard row are sent to the Pico, never which key it was.
Note that membership in the `input` group allows **all** programs run by this user to read the keyboard. Without the PC, both
demos run in demo mode by themselves.

## Your own demos

```python
import matrix as m

m.clear()
m.set(0, 0, (255, 0, 0))      # top left pixel red, colours always 0-255
m.set(15, 15, m.wheel(300))   # colour from the colour wheel (0-767)
m.show()                      # dims, corrects and sends to the LEDs
```

`python tools/vorschau.py demos/my_demo.py bilder/my_demo.png 30,60,90` creates a preview image without a Pico. The numbers
are the frames shown side by side. `show()` takes about 8 ms.

## Test picture

```bash
uvx mpremote run tools/testbild.py
```

If the mapping is correct you see the whole top row in **red**, the whole left column in **green**, a **yellow** dot at (1,1)
and a **blue** dot at the bottom right (15,15).

## Customising

- **Brightness:** `MAX` in `matrix.py`
- **Balance per matrix and colour:** `GAIN` in `matrix.py`. The values are matched to the author's matrices, whose first panel has brighter LEDs.
- **Demos:** each demo has its settings (speed, amounts, colours) as constants at the top of the file. The
  [German README](README.md#anpassen) describes them one by one.

## Troubleshooting

- **LEDs stay dark or flicker:** the Pico's 3.3 V data level is sometimes not quite enough for 5 V LEDs. A 330 Ω resistor in the data line, a short wire or a level shifter (e.g. 74AHCT125) helps. Also check that GND is shared.
- **Colours swapped:** other LED types use a different channel order (e.g. RGB instead of GRB).
- **Picture rotated or mirrored:** check with the test picture and adjust `xy()`.

## License

[MIT](LICENSE), © 2026 bonbon. This covers the code, case files and pictures in this repository.

Some demos are modelled on well-known game genres. Graphics, levels and names are self-made, and the project is not affiliated
with the owners of those games or trademarks. The preview `bilder/oslogo.png` (and its tile in `bilder/uebersicht.png`) shows
the Arch Linux logo, which belongs to the Arch Linux project and is not covered by the MIT license.
