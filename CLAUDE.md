# pitch

An LED wall seen through a camera, as an FFGL **effect** for Resolume Arena/Avenue.
C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

Read `AGENTS.md` before changing the sensor pass, the row table or the drive model.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/pitest --out /tmp/f.png --size 1920x1080`
- Set anything by name: `--set "Camera Scale=0.4" --set "Bayer On=0" --set "Cabinet W=64"`
  (0..1 for sliders, the real integer for integers, the element index for options)
- List parameters, kinds, defaults and ranges: `./build/pitest --list`
- Other sources: `--source flat --level 128`, `--source white`
- Footage through the real shaders — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH` and an optional `--script` of timed `frame Name Value` cues:
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/pitest --pipe --size 1920x1080 [--script cues.txt] | ffmpeg …`
  A cue line is `frame  Parameter Name  value` (`#` starts a comment), in the same
  units as `--set`. Values interpolate linearly between a name's cues and hold
  before the first and after the last, so a step needs two cues a frame apart —
  an option index interpolated is a different option on the way. Frame *n* is
  clocked at `n / --fps` (default 60). An unknown name exits 2 before any frame; a
  partial frame at EOF ends the stream with exit 0.
- Arena's clock and draw pattern, on any render or check: `--host-clock ms` (SetTime
  in milliseconds from Arena's measured 88,113,550, the unit left to the plugin's
  vote, frames paced in real time; `s`, the default, is seconds, declared),
  `--jitter MS` (each frame's host time moved up to MS either way), `--repeat N`
  (every frame drawn N times at one host time, as Resolume's preview, output and
  thumbnail do)

## Verify
- Everything: `tools/verify.sh` (16 steps: shaders, the demo's shader copy, a fresh
  universal build, every check at 320x180 AND 1280x720, the constructor, repeats,
  the pipe, the sweep, the bench, the bundle (registration, lipo, plist, codesign,
  oxbow), the Arena presets). v0.1.1's run: "all checks passed", 36 `ok`, oxbow
  skipped from a worktree with no `../oxbow/build/oxbow`
- The neutral settings return the input byte for byte: `./build/pitest --identity`
- The optics conserve light: `./build/pitest --energy`
- The fringe period is `1/|s - round(s)|` px and Focus kills it: `./build/pitest --moire`
- The band period is `P/(Tr/H)` rows and a whole-period shutter has none: `./build/pitest --bands`
- Band depth against the closed-form overlap: `./build/pitest --pwm`
- Dead cabinets exactly black and aligned; a seed reproduces: `./build/pitest --faults`
- The mosaic samples each colour where it says: `./build/pitest --bayer`
- The checks can fail: `./build/pitest --negative`
- Under Arena's clock (ms, ±1 ms jitter, three draws an instant) the bands stand still
  at 60, crawl at 59.94 by the exact clock's step, and every repeat equals the first
  draw: `./build/pitest --clock` (v0.1.0's code: 2.8-3.1 rad off the step)
- The host's GL state survives every draw, a default host and a dirty one, Bayer on
  and off: `./build/pitest --glstate` (v0.1.0's code: 5 and 38 left changed)
- The process's first constructor takes microseconds and makes no log folder:
  `./build/pitest --construct` (main runs it first; 11-21 us, v0.1.0's 5.1-5.7 ms)
- verify.sh's "repeats" step: 30 frames at 320x180 under `--host-clock ms --jitter 1`,
  once and `--repeat 3`, `cmp`'d to each other and to the exact clock
- Every check takes `--size WxH`; CI runs them at 320x180
- `--pipe` keeps the fleet frame format: `tools/verify.sh` feeds it 2.5 frames and wants
  exactly 2 back, and feeds it a cue naming no control and wants exit 2
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost: `./build/pitest --bench` (best of three; the GPU here is shared)
- What a host sees: `../oxbow/build/oxbow probe build-universal/Pitch.bundle`
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- Six in Resolume's own menu (`presets/arena/Video Effects/SW Pitch/`): Rolling Bands,
  Coloured Moire, Cheap Wall Fast Shutter, Premium Wall, Chips Close Up, Bad Day on
  the Wall. No Preset control, so all six are Arena-only. Ledger `PI01`
  (`arena_presets_embed(pitch_core … PI01)` in CMakeLists.txt).
- **Edit `presets/arena.json` by hand** (0..1 slider positions via `Controls.cpp`'s
  inverses, real integers for integers, option NAMES for choices), then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  writes `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit
  both: the build only embeds the XML.
- `keep`: Cabinet W, Cabinet H, Module Rows, Refresh Phase, Fault Seed, Mix, Opacity.
  Everything else is set by every preset.
- Names are file names: no commas or full stops (Arena drops them; `build` refuses).
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build (it reads the preset folder once, at startup).
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes a preset:
  keep names stable once shipped.

## Notes
- **Two samplings.** The sensor pass does both: an analytic box over the LED grid
  per pixel (space) and a closed-form overlap with the PWM pulse train per row
  (time). `Pitch.cpp` only converts controls into the shader's units and fills the
  per-row window table in double. A wrong fringe or a wrong band is a GLSL fix.
- **Nothing absolute crosses into GLSL.** The row table carries each row's window as
  `( floor, frac )` pairs in sub-periods, with the frame's whole sub-periods dropped
  in double on the CPU. Resolume's clock has been seen at 499,217 s.
- **The camera counts frames; never multiply the host's clock by a ratio.**
  `Pitch::cameraSeconds` is an origin plus whole camera frames, one per new host
  instant (`round( dt / frameSeconds )` if the host dropped some). v0.1.0 used
  `now / ( frameSeconds * frameRate )`; at Arena's ~1e5 s a 1e-6 wobble in the
  measured ratio is 0.1 s, and the bands jumped every frame.
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. A step
  under `kRepeatSeconds` (0.0005) is a repeat and returns the time already counted;
  more than `kMaxRepeats` (8) in a row is a stopped clock and counts again. Before the
  unit vote settles, repeats are found by the host's RAW time (`lastHostRaw`), since
  the fallback clock moves between draws of one instant.
- **The clock hand-over is one counted frame**; never step across two clocks. A step
  back or over `kMaxFrameDelta` (0.25 s) restarts at the host's time. A Frame Rate
  change folds the counted frames into `cameraOrigin`.
- **`HostGLState` (`GLState.h`)** wraps ProcessOpenGL: units 0-2, the active unit,
  program, VAO, array/unpack buffers, both framebuffers, viewport, clear colour,
  blend, unpack alignment, saved and put back; blend, depth, scissor, cull off while
  drawing. The SDK's `Scoped*` helpers put back 0, not what they found: with Bayer
  off the row table used to stay bound on unit 1 in the host's context.
- **The constructor must not shell out or touch the disk.** `diag::init()` runs in
  InitGL and makes the folder with mkdir(2), never `std::system( "mkdir -p" )`. The
  only disk work a constructor does is `installBundled`, inside Arena/Avenue only;
  its logger opens the log early.
- **Every overlap is taken in the LED's own coordinates**, and every pixel box is
  built from mapped pixel EDGES. At the wall's magnitude a float resolves 1e-5 of an
  LED, and building boxes as centre ± half leaves a gap of that size at every pixel.
- **`OverlapDetune` and `BayerPhase` are test hooks**, always 0 in the plugin; they
  exist so `--negative` can prove the checks fail.
- **Parameter names must be unique** — `--set` and the sweep find them by name.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can widen
  it, so every slider is 0..1 and `Controls.cpp` holds the units, with inverses.
  `FF_TYPE_INTEGER` is exempt: Cabinet W/H, Module Rows, Grey Bits and Fault Seed
  hold their real values. Options are mapped by index in `Controls.cpp`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `pitch_core` is an OBJECT library, not STATIC — the plugin registers itself from a
  file-scope constructor nothing references by name.
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include `<ffglex/FFGLScopedFBOBinding.h>`.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `PI01`, display name `SW Pitch`.

## Not done yet
- **v0.1.1 (next): on macOS Resolume has only checked the presets** (Arena 7.29: loaded,
  all six listed and recalled exactly through REST, `arena_presets.py check`; drawn
  as stills, not checked moving). The camera clock fix is proven by the harness's
  model of Arena's clock, not in Arena. Everything numeric is measured offline on
  macOS, plus an `oxbow` load. The v0.1.0 Windows CI build passed the Arena gate 9/9
  on win-lab (Arena 7.27.1, llvmpipe) on 2026-09-23. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all its presets exactly; the gate passed all 9 checks.
- No OpenFX port, no Preset control (the presets are Arena-native only). The browser
  demo is below. The user guide is `docs/USER-GUIDE.md`; every claim in it is read
  from the code, so change both together.
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are provisional hand copies; `guide` is set
  to the fleet URL so the About button count is final at v0.1.0.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
The folder and file are made by InitGL's `diag::init()` (or by the preset installer's
first log line inside Resolume), never by the constructor itself.

    ~/Library/Logs/pitch/pitch.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\pitch\logs\pitch.YYYY-MM-DD.log   (Windows)

## Browser demo

`demo/` is a static page at **pitch-demo.stoatworks-labs.com**, deployed by
`cf-run npx wrangler deploy` from the repo root (`wrangler.toml`, a
static-assets-only Worker — no build step, no Pages, no `_redirects`).

- `demo/vendor/` is vendored from
  `infrastructure/stoatworks-backend/resolume-demo/kit/` and is **not** a place
  to edit. Re-sync with
  `~/Projects/infrastructure/stoatworks-backend/resolume-demo/sync.sh pitch`
  and confirm it says `synced pitch` rather than skipping.
- The five shader constants in `demo/plugin.js` are `source/Shaders.cpp`
  verbatim, and `demo/tools/check_shaders.py` (run by `verify.sh`) fails on a
  single character of drift.
- **Everything else in `demo/plugin.js` is a hand port** of `Controls.cpp`,
  `drive::greyLevels`, the wall/row-window/`split()` half of
  `Pitch::ProcessOpenGL` and `Pitch::cameraSeconds` (ported for v0.1.1), and
  **nothing checks it but a reader.** Change the row-window arithmetic or the
  camera's clock in C++ and it has to be changed there too.
- Absent from the page and said so on it: the host-clock unit voting, the
  eight-repeat cap (a paused page must hold its bands) and the About block. The
  five FF_TYPE_INTEGER controls are 0..1 sliders over the plugin's own ranges. No
  audio caveat — Pitch has no audio path. The page's presets are its own; it still
  says the plugin "ships no factory presets".
