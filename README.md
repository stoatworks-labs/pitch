# pitch

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The physics is measured rather than
> taken on trust: an offline harness drives the real plugin class without a host and checks each
> effect (the moiré, the scan bands, low-grey breakup, the optics, dead cabinets and the neutral
> settings) against its closed form, and broken versions of the model are there to prove the
> checks can fail. On macOS, Resolume has only checked v0.1.1's presets: it loads in Arena
> 7.29, all six presets in Resolume's menu are listed and each recalls exactly through Arena's
> REST API, and each was drawn there as a still, never watched moving. On Windows, a build of
> v0.1.0 loads, registers and renders in Resolume Arena 7.27.1 with every control as declared,
> on software rendering. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all its presets exactly; the gate passed all 9 checks. See [Status](#status).

An LED wall seen through a camera, as an FFGL effect for [Resolume](https://resolume.com)
Arena and Avenue. It gives you the moiré, the scan bands, the low-grey breakup and the dead
cabinets that you'd normally spend the camera check trying to get rid of, only this time on
purpose.

The [project page](https://stoatworks-labs.com/software/pitch/) has the downloads, the [user guide](https://stoatworks-labs.com/software/pitch/guide/) and the video.

![A test card on an LED wall photographed through a rolling-shutter camera: fine coloured moiré, horizontal scan bands, and cabinets that are dead, dim or missing a row](docs/hero.png)

<sub>One frame, rendered by `pitest`, the offline harness, rather than captured from
Resolume: a 1.25-pixel-pitch wall at 0.8 LEDs per sensor pixel, one degree off square,
1/4 scan through a 1/1600 shutter, with a fifth of the cabinets faulted.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/pitch/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`pitch-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/pitch/releases/download/v0.1.1/pitch-0.1.1-macos-universal.dmg) | 265 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`pitch-macos-universal.zip`](https://github.com/stoatworks-labs/pitch/releases/latest/download/pitch-macos-universal.zip) | 218 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`pitch-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/pitch/releases/download/v0.1.1/pitch-0.1.1-windows-x86_64-setup.exe) | 268 KB |
| x64 · .zip archive | [`pitch-windows-x86_64.zip`](https://github.com/stoatworks-labs/pitch/releases/latest/download/pitch-windows-x86_64.zip) | 141 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/pitch/releases](https://github.com/stoatworks-labs/pitch/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

Every IMAG camera pointed at an LED wall samples a grid with a grid, and it does it twice.

In **space**: the wall is a lattice of small emitters with black between them, and
the sensor is a second lattice behind a Bayer mosaic. In **time**: the wall is lit
one scan group at a time and makes grey by pulse-width modulation, and each sensor
row integrates its own slice of that pulse train as the rolling shutter slides down
the frame.

So every pixel is a small box laid over the LED grid, and every row is a window laid
over the pulse train. The plugin integrates both, analytically rather than by
sampling, and that's the whole plugin.

## What falls out

None of these is drawn. Each is one of the two samplings applied to something:

- **Moiré.** The LED lattice at *s* LEDs per pixel aliases against the pixel lattice
  to a fringe `1 / |s − round(s)|` pixels long. It swims when `Camera Scale` moves,
  and it's coloured because the Bayer mosaic samples red and blue a pixel apart
  (half a cycle, near Nyquist). `Focus` kills it, because a lens blurs *before* the
  sensor samples, and that's the only place a blur can remove aliasing.
- **Scan bands.** Row *r* of *H* integrates from `r × Readout / H` for one `Shutter`.
  Against a pulse train of period *P* the rows band with a period of `P / (Readout / H)`
  rows. Set the shutter to a whole number of refresh periods and the band depth is
  zero. That's the camera op's rule of thumb, and here it's a theorem rather than a tip.
- **Low-grey breakup.** A dark level is a short pulse, and a short pulse is either
  caught or missed by a window, so the relative band depth is highest at low grey.
  `Scrambled` PWM spreads the same on-time over sixteen sub-periods and the depth
  falls by about that factor.
- **Black between the pixels.** `Fill Factor` is the emitting fraction of each cell.
  Zoom in and the pixels separate; zoom out and the light is the same.
- **Cabinet seams.** A seeded draw per cabinet: dead, dim (a gain, which leaves a
  visible seam), a dead row in one module, or a colour bin a shade off.

`Pitch 1`, `Fill Factor 1`, `Camera Scale 1`, a shutter of whole periods and Bayer
off is the identity, to the byte.

### The honest limit

The wall drives its PWM with the clip's code values. A real processor applies a
gamma first, so a real wall's dark pulses are shorter still and its low-grey breakup
worse than modelled here. The sensor integrates the LEDs exactly, but the LEDs
themselves are square emitters with hard edges, where a real chip has a radiation
pattern and the lens has an MTF beyond the disc that `Focus` models. Under `Rotation` the
pixel's footprint is approximated by nine axis-aligned boxes rather than one rotated
square. And a pixel that holds more than three LEDs a side reads a prefiltered mean
instead of walking every emitter, which is what a real lens would have done anyway.

[![Pitch — an LED wall seen through a camera, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=FOQa3280HJ8)

*[Watch it](https://www.youtube.com/watch?v=FOQa3280HJ8) (53 seconds): black opening up
between the LEDs, moiré swimming as the camera backs off and dying under Focus, scan bands
standing at 60 fps and crawling at 59.94, a whole-period shutter clearing them, Scrambled PWM
taking the low-grey bands away, and a seeded bad day of dead cabinets. It's all the plugin's
own output. An FFGL plugin doesn't have a window to film, so the footage comes from this
repo's offline harness (`pitest --pipe`, driven by a cue sheet) rather than a screen
recording, and the clips are Resolume's bundled demo media.*

## Try it in your browser

**<https://pitch-demo.stoatworks-labs.com>**

This is the five shaders from `source/Shaders.cpp`, copied across unedited and run in
WebGL2 with the plugin's own controls, groups and defaults, rather than the plugin itself.
The small CPU half (the control conversions, the wall's cabinet count and origin, the
per-row exposure windows in PWM sub-periods, the frame-period estimate) is a hand port to
JavaScript that only a person reading it checks. `demo/tools/check_shaders.py`, run by
`tools/verify.sh`, fails if a character of the shaders drifts. The integer controls are
sliders there, there's no host-clock unit voting, and a browser that can't filter a
32-bit float texture keeps the wall at RGBA16F and says so. The page lists every
difference at the bottom.

## Controls

| Group | |
| --- | --- |
| **Wall** | Pitch (1–16 source px per LED), Fill Factor, LED Layout (3-in-1 SMD or Discrete RGB), Cabinet W, Cabinet H (LEDs), Module Rows. |
| **Drive** | Refresh (240–7680 Hz), Scan Ratio (1/1 … 1/32), Grey Bits (4–16), PWM (Conventional or Scrambled), Refresh Phase. |
| **Camera** | Camera Scale (0.125–8 LEDs per pixel: zoom and distance in one number), Rotation (±10°), Focus (a blur disc of 0–4 px), OLPF, Shutter (1/8000–1/24 s), Readout (4–40 ms), Frame Rate, Bayer On. |
| **Faults** | Fault Rate, Dead, Dim, Dead Row, Bin Shift, Fault Seed. Each kind's control is both how often it happens and how badly. |
| **Output** | Mix. |

The wall is a whole number of cabinets, the nearest whole number to what the clip
holds at the chosen pitch, centred on the clip. At the defaults (a 4-pixel pitch
seen at a quarter of an LED per pixel) the wall fills the frame and the pixel
structure shows, and the moiré turns up the moment Camera Scale moves.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's
panel) has six presets for SW Pitch. Pitch has no Preset control, so all six are
Arena-only:

- **Rolling Bands**: the default wall through a 1/2000 shutter on a 59.94 camera.
  The shutter isn't a whole number of refresh periods, so the wall bands, and at
  59.94 the bands crawl.
- **Coloured Moire**: a 1.25-pixel-pitch wall at 0.8 LEDs per pixel, square on and
  filling the frame. A 5-pixel fringe, coloured by the Bayer mosaic, and a shutter
  of four whole refresh periods, so no bands.
- **Cheap Wall Fast Shutter**: a lower-fill wall at 960 Hz and 1/32 scan, seen
  through a 1/4000 shutter with a 30 ms readout on a 59.94 camera. Deep, tall bands
  that crawl.
- **Premium Wall**: the Rolling Bands camera on a 7680 Hz, 1/8-scan, 16-bit wall with
  Scrambled PWM, and the OLPF on. The bands go far finer and shallower.
- **Chips Close Up**: Discrete RGB at a quarter fill, with the camera close in at
  eight pixels per LED, so it resolves each LED's red, green and blue chips. A
  whole-period shutter, so no bands.
- **Bad Day on the Wall**: the default wall with Fault Rate at 0.35 and every kind
  of fault turned up (dead, dim, a dead row, a colour bin off), and a whole-period
  shutter so the faults are what you see.

There's nothing to install: the first time Arena or Avenue loads Pitch, it writes
these into `Documents/Resolume Arena/Presets/Video Effects/SW Pitch/` (Avenue's own
folders in Avenue) before Resolume reads that folder. Loaded anywhere but Resolume,
it writes nothing. No preset touches the cabinet size (Cabinet W, Cabinet H), Module
Rows, Refresh Phase, Fault Seed, Mix or Arena's own Opacity: those are how your wall
is built, where its bands sit, which cabinets fail, and how you're mixing it. Pitch
only replaces a preset it wrote and you haven't changed: edit one and yours stays,
delete one and it stays gone. Delete the `SW Pitch` folder to get them all back, or
set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 23 September 2026. v0.1.1
adds the presets above, and:

- **The bands roll steadily in Resolume.** They're the plugin's model of a camera
  shutter beating against the wall's refresh. The camera's clock used to be
  Resolume's own clock, which counts from around 100,000 seconds, multiplied by a
  ratio measured from the time between frames. That ratio wobbles, and at that clock
  a wobble of a millionth moves the camera by a tenth of a second, hundreds of
  refresh periods. So in Arena the bands jumped somewhere new every frame instead of
  standing still at 60 or crawling at 59.94. The camera now counts whole frames, one
  for each new frame Resolume draws, which holds exactly however Resolume's timing
  jitters.
- **Preview, output and thumbnails agree.** Resolume draws each frame more than once
  at the same time, and a repeat no longer moves the camera on.
- **No jumps at the edges.** The switch from the plugin's own clock to Resolume's,
  a few frames after it loads, is one frame and nothing more. A seek or a stall
  (the clock stepping backwards, or forwards by more than a quarter of a second)
  starts the count again from Resolume's time, and changing Frame Rate doesn't
  make the bands jump.
- **It loads faster.** Creating the effect no longer runs a shell command (about
  5 ms) or touches the disk; the log is opened when the effect first sets up its
  graphics.
- **Resolume's graphics state is handed back as Pitch found it**, so it no longer
  disturbs other effects' drawing. With Bayer On off it used to leave one of its
  own textures bound in Resolume's context.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only checked the presets.
The effect loaded, and all six presets are listed under SW Pitch and recall exactly
the values `presets/arena.json` asks for, read back through Arena's REST API. Each
was drawn there as a still on a test picture; none was watched moving, so the
rolling bands and the fixes above are proven by the harness, not in Resolume.

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (M4 Max, macOS 26.4.1) against a fresh
universal Release build, running every check at **two rasters**, 320×180 and
1280×720, and v0.1.0's checks pass at 1920×1080 too. Here's what it shows, in numbers:

| check | result |
| --- | --- |
| `--identity` | the neutral settings return the test card at **0/255** deviation, at every raster; the negative control (fill 0.5) differs by 128/255 |
| `--energy` | the frame mean equals fill × level × wall area to **2.6e-8** with Focus off and **1.9e-8** with a 1.5 px blur disc on, against a float tolerance of 2.2e-6 |
| `--moire` | at 0.8 LEDs/px the DFT peak is bin 32 of 160 = **5.00 px**, expected 5.00, contrast 0.126; at 1.25 LEDs/px bin 40 = **4.00 px**, expected 4.00; at 1.0 the contrast is **1e-5**; a 1.5 px blur drops the 0.126 to **0.0099** (floor 0.05, from the disc's MTF of 0.037 at the fundamental) |
| `--bands` | the band period is DFT bin **20** at every raster (9 rows at 180, 36 at 720, 54 at 1080), as `P / (Tr / H)` says; depth **0.20000** against a closed form of 0.20000; at a two-period shutter the depth is **1.2e-7** |
| `--pwm` | relative band depth **0.769 > 0.460 > 0.084** at 10%, 50%, 90% grey under Conventional, each within 1e-4 of the closed-form overlap; **0.019** under Scrambled at 50% |
| `--faults` | 26 of 50 cabinets (372 of 800 at 720p) exactly black and exactly cabinet-aligned, 0 stray pixels; dead rows exactly one row and cabinet-wide; the same seed is byte-identical twice and another seed differs |
| `--bayer` | Bayer off is neutral at every pixel; at each mosaic site the demosaic returns the sensor's own channel to **0/255**; colour moiré `|R − B|` reaches **36/255** on a white wall |
| `--negative` | the overlap integral detuned by 10% **fails** `--bands` and `--energy`; the mosaic phase swapped **fails** `--bayer` |
| `--clock` | from v0.1.1, under Arena's clock as measured (milliseconds from 88,113,550, ±1 ms of jitter, three draws an instant, the unit left to the plugin's vote): every repeat draw is the first draw exactly; at 60 fps the bands stand still frame to frame; at 59.94 they crawl by the exact clock's step (on the check's 1200 Hz wall, 0.126 rad a frame) to 1e-3 rad. v0.1.0's code missed that step by **2.8–3.1 rad**; v0.1.1 by **0** |
| repeats | from v0.1.1, in `verify.sh`: 30 frames under Arena's clock, drawn once and three times an instant, are byte for byte the same, and byte for byte the picture on the exact clock |
| `--construct` | from v0.1.1: the process's first constructor takes **11–21 µs** (budget 1 ms) and makes no log folder; InitGL makes it. v0.1.0's took **5.1–5.7 ms** |
| `--glstate` | from v0.1.1: the host's GL state is as it left it after every draw, with Bayer on and off, from FFGL's default state and from a dirty one (textures on units 0 to 3, unit 2 active, a program, a vertex array, an array buffer, blend and scissor on). v0.1.0's code left **5** things changed on the default host and **38** on the dirty one; v0.1.1 leaves **0** |
| Arena presets | from v0.1.1: the preset XML compiled into the plugin is what `presets/arena.json` says |
| mutation | one character of the shipped GLSL (`( i1 - i0 )` → `( i1 + i0 )` in the overlap) was caught by `--identity`, `--bands`, `--pwm` and `--energy`, then reverted |
| `tools/sweep.py` | all **26** swept controls measurably change the picture |
| shaders | all 5 compile through `glslc`, not merely through Apple's driver |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Pitch` / `PI01` / `effect` and renders 120 frames through `plugMain` (v0.1.0's run; v0.1.1's ran from a git worktree with no oxbow build beside it, so that step skipped) |

Render cost at the defaults (Bayer on), best of three runs of 60 frames after a
warm-up, `glFinish` both sides, on a GPU shared with other work: **0.74 ms** at
720p, **1.29 ms** at 1080p, **2.11 ms** at 1440p, **4.91 ms** at 4K, which is three
tenths of a 60 fps frame at 4K. Rotation costs nine boxes per pixel instead of one, and Focus
thirty-two disc taps per box; both are off by default. macOS figures only.

### Not established

**On macOS, Resolume has only checked v0.1.1's presets** (above). Everything else was
compiled, rendered and measured offline against the real plugin class in a headless
CGL context, plus an `oxbow` load. The harness drives the plugin with a model of
Arena's clock, not Arena itself, so nobody has watched the bands roll in Arena. I
haven't tested how the controls look in Arena's inspector on macOS, whether the
integer cabinet fields type sensibly, or what the host's clock does to the band phase
over a long session. It hasn't been through a show. There's no OpenFX port (not in
scope for 0.1.x). The
[browser demo](https://pitch-demo.stoatworks-labs.com) runs the plugin's own shaders, but its
small CPU half is a hand port that only a person reading it checks.

**Windows, in Resolume Arena 7.27.1** (win-lab, Mesa llvmpipe, no GPU, 2026-09-23):
a CI build of this source loads from Extra Effects, registers as `SW Pitch` / `PI01` /
effect, all 32 host controls match the declaration in name, order, type, range and
default, it renders, and Arena's log stays clean: 9 of 9 of the fleet gate's checks.
20 controls moved the picture and 7 were inconclusive (Scan Ratio, Grey Bits, Refresh
Phase, Readout, Frame Rate, Module Rows, Dead Row), because the gate compares single
frames of a still picture and those act on the time-varying scan bands or on one row
per cabinet. `tools/sweep.py` proves all of them are live. Software rendering says
nothing about a GPU or about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all its presets exactly; the gate passed all 9 checks.

The [user guide](docs/USER-GUIDE.md) goes through every control, what it does and why.

## Build

Needs CMake 3.15+, a C++17 compiler, and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/pitch
cd pitch
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the real plugin class without a host, on a synthetic
60 fps clock:

```bash
./build/pitest --out /tmp/frame.png --size 1920x1080   # the test card
./build/pitest --list                                  # every control, kind and default
./build/pitest --identity --energy --moire             # each claim, measured
./build/pitest --bands --pwm --faults --bayer
./build/pitest --negative                              # and the checks can fail
./build/pitest --clock --glstate --construct           # Resolume's habits: its clock, its GL state, a quick constructor
./build/pitest --out /tmp/f.png --host-clock ms --jitter 1 --repeat 3   # any render under Arena's clock, three draws an instant
./build/pitest --bench                                 # 720p through 4K
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`, so run it at 320×180 as well as at the raster you care about.
Footage goes through the real shaders with `--pipe`, in the fleet's frame format:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/pitest --pipe --size 1920x1080 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -i - out.mov
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under
`presets/arena/`, which is committed and compiled into the plugin, and
`tools/verify.sh` checks the XML is current.

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and
[`AGENTS.md`](AGENTS.md) for the model and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
