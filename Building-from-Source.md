# Building from Source

Prebuilt packages are on the [Releases page](https://github.com/KellyMurphy/KMISynth/releases). To build it yourself you need a C++20 compiler, **CMake 3.25+**, **Git**, and an internet connection for the first configure, which fetches **JUCE 8.0.15**.

```sh
git clone https://github.com/KellyMurphy/KMISynth.git
cd KMISynth
```

## Windows

Requirements:

- **Visual Studio 2022** (Community is fine) with the **Desktop development with C++** workload. Its bundled CMake is enough.
- Optional: **Inno Setup 6** (installer), **Python 3** (preset generation), **ffmpeg** (MP3 demos).

```powershell
.\scripts\build.ps1                      # Release: VST3 + Standalone + tests
.\scripts\build.ps1 -Test                # build, then run the engine tests
.\scripts\build.ps1 -EngineOnly -Test    # DSP only, no JUCE (fast iteration)
```

Outputs in `build\plugin\KMISynth_artefacts\Release\`:

- `VST3\KMISynth.vst3`: copy it to `C:\Program Files\Common Files\VST3`.
- `Standalone\KMISynth.exe`

## macOS

Requirements:

- **macOS 11** or later, Apple Silicon or Intel.
- **Xcode**, or just the **Command Line Tools** (`xcode-select --install`), for clang and Git.
- **CMake 3.25+**, e.g. `brew install cmake` with [Homebrew](https://brew.sh), or the installer from [cmake.org](https://cmake.org/download/).
- Optional: **Python 3**, **ffmpeg** (`brew install ffmpeg`).

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure      # engine tests
```

That builds for your Mac's own architecture. For a universal build like the release packages, add `-DCMAKE_OSX_ARCHITECTURES="arm64;x86_64" -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0` to the first command. `-DKMI_BUILD_PLUGIN=OFF` builds the engine only; `-G Xcode` makes an Xcode project.

Outputs in `build/plugin/KMISynth_artefacts/Release/`:

- `AU/KMISynth.component`: copy it to `~/Library/Audio/Plug-Ins/Components`.
- `VST3/KMISynth.vst3`: copy it to `~/Library/Audio/Plug-Ins/VST3`.
- `Standalone/KMISynth.app`

If a host doesn't see a newly copied AU, run `killall -9 AudioComponentRegistrar` and rescan; `auval -v aumu Kmis Kmii` checks that it loads. A plugin you build yourself isn't quarantined.

## Repository layout

| Path | What |
|---|---|
| `engine/` | Framework-agnostic C++20 DSP engine (`kmi::Engine`). No JUCE dependency. |
| `engine/include/kmi/Patch.h` | The complete sound description: every parameter the engine reads. |
| `engine/src/Presets.cpp` | The factory presets, defined in code. |
| `scripts/presets3/` | Spec files and generator for the third preset set (the last 136 presets). |
| `engine/src/Algorithm.cpp` | The 148 preset algorithms (edge lists such as `"2>1 4>3"`). |
| `engine/src/Wavetables.cpp` | The 50 single waves and the 17 wavetable families (built with an FFT at startup). |
| `plugin/` | JUCE wrapper: parameters, MIDI and state. `plugin/src/Parameters.cpp` is the single parameter description. |
| `plugin/src/ui/` | The custom UI (pages, controls, preset browser, sequencer view). |
| `tests/` | Offline engine tests (`kmi_engine_tests`, run by ctest), a CPU benchmark (`kmi_bench`) and the demo renderer (`kmi_render`). |
| `installer/` | Inno Setup script. |
| `scripts/` | Build, installer and demo scripts. |
| `docs/` | Requirements, screenshots, MP3 demos. |

## Tests

```powershell
.\scripts\build.ps1 -Test
```

The tests include:

- rendering every factory preset and checking for clipping, silence and stuck tails;
- checking that **Grand Tour** still covers every engine feature it claims to;
- checking the SIMD (4-voice) oscillator and filter paths against the scalar reference, lane by lane, across every oscillator mode, custom back edges, per-voice morph, Osc Stereo, keyscale, bit depth and Vintage Digital.

## Benchmark

Run `kmi_bench` for a per-configuration and per-component CPU breakdown. A full patch (16 voices × 8 oscillators, 2× oversampling, all FX) uses about 14–15% of one core on a Ryzen 9 7940HS (target ≤ 25%).

## Installer

```powershell
.\scripts\make-installer.ps1   # needs Inno Setup 6
```

Writes `build\installer\KMISynth-<version>-Windows-Setup.exe`. It installs the VST3 into `Common Files\VST3` and optionally the standalone app (with a Start-menu entry), and never touches `Documents\KMISynth`.

## Factory presets

The first 120 presets are written by hand in `engine/src/Presets.cpp`. The third set (the last 136, from **Tine Ladder** on) is generated from the spec files in `scripts/presets3`:

```powershell
python scripts\presets3\gen.py     # regenerate the presets from the specs
python scripts\presets3\level.py   # re-measure loudness with kmi_render and update each preset's level
```

After adding presets, add their rows to the README preset table, render the demos and rebuild the sound player (below).

## Demo renders

```powershell
.\build\tests\Release\kmi_render.exe "$env:USERPROFILE\Music\KMISynth demos"   # 24-bit WAVs + levels
.\scripts\make-audio-demos.ps1                                                 # regenerate docs/audio MP3s (needs ffmpeg)
python scripts\make-sound-page.py                                              # rebuild the docs/sounds.html player
```

The [sound player](https://kellymurphy.github.io/KMISynth/sounds.html) is served by GitHub Pages from `docs/`. It reads its preset list from the README table, so a preset only appears once it has a row there.

## UI snapshots

Set `KMI_UI_SNAPSHOT_DIR` and run the standalone app. It renders every page (plus a few non-default states) to PNG files and runs the editor's self-checks, each writing a `*-check.txt` that ends in `ALL OK`: factory presets round-tripped through the plugin parameters (`presets-check.txt`), MIDI learn, preset search, User waves, the Randomiser, the sequencer, tuning, the graph drag handles, the community-patch installer, remembered tabs and About Patch metadata. Set `KMI_COMMUNITY_LIVE=1` as well to include a real download of the community library.

```powershell
$env:KMI_UI_SNAPSHOT_DIR = "$env:TEMP\kmi-snap"; .\build\plugin\KMISynth_artefacts\Release\Standalone\KMISynth.exe
```

Snapshot mode changes parameters during its second pass, so use a throwaway instance.

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request (Windows, VS 2022). It builds Release, runs the engine tests through ctest, validates the VST3 with **pluginval** at strictness 10, builds the installer, and uploads the VST3, installer and pluginval logs as artifacts.

`.github/workflows/release.yml` builds the release packages: a universal macOS build (AU, VST3, Standalone; engine tests on both architectures, `auval`, pluginval on the AU and VST3, ad-hoc signing) and the Windows installer and zip. Run it by hand from the Actions tab to test without publishing. Pushing a tag such as `v0.1.0-rc3` also creates a GitHub pre-release with the packages attached, using `.github/release/notes.md` as the notes.

## Format compatibility

Enum orders and mod source/destination indices are part of the preset format: **append only**. The original 50 waves fill indices 0–49, the User slots are 50–57, and the wavetable families come after them (append only), so existing presets keep working.

## Implementation notes

- **LFO rate** uses one continuous 0–150 Hz range instead of separate Fast/Slow ranges.
- **Envelope Slow mode** stretches the time parameters, which show their Fast-mode value.
- **Envelope BPM sync** snaps each segment to the nearest note division.
- **Oscillator evaluation order** is 8 → 1. Lower-numbered modulators (custom algorithms only) are read from the previous sample.
- **PW Mod / PD / Sync** use KMISynth's own phase-warp formulation.
- **Effects are global**; their mod destinations take values from the most recently started voice.
- **Unused modulators pause** to save CPU and resume where they stopped.
- **Compressor sidechain** offers Off, Tempo Duck and Note Duck.
- Not done yet: global FX bypass, per-type FX templates, VST3 Note Expression.

See [docs/REQUIREMENTS.md](https://github.com/KellyMurphy/KMISynth/blob/main/docs/REQUIREMENTS.md) for the full specification.
