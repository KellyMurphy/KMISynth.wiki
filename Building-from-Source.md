# Building from Source

## Requirements

- Windows with **Visual Studio 2022** and the **C++ workload**. Its bundled CMake is enough.
- **JUCE 8.0.15** is fetched automatically on the first configure.
- Optional: **Inno Setup 6** (installer), **ffmpeg** (MP3 demos).

## Build

```powershell
git clone https://github.com/KellyMurphy/KMISynth.git
cd KMISynth
.\scripts\build.ps1                      # Release: VST3 + Standalone + tests
.\scripts\build.ps1 -Test                # build, then run the engine tests
.\scripts\build.ps1 -EngineOnly -Test    # DSP only, no JUCE (fast iteration)
```

Outputs in `build\plugin\KMISynth_artefacts\Release\`:

- `VST3\KMISynth.vst3`: copy it to `C:\Program Files\Common Files\VST3`.
- `Standalone\KMISynth.exe`

## Repository layout

| Path | What |
|---|---|
| `engine/` | Framework-agnostic C++20 DSP engine (`kmi::Engine`). No JUCE dependency. |
| `engine/include/kmi/Patch.h` | The complete sound description: every parameter the engine reads. |
| `engine/src/Presets.cpp` | The factory presets, defined in code. |
| `engine/src/Algorithm.cpp` | The 64 preset algorithms (edge lists such as `"2>1 4>3"`). |
| `engine/src/Wavetables.cpp` | The 50 built-in wavetables. |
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

## Demo renders

```powershell
.\build\tests\Release\kmi_render.exe "$env:USERPROFILE\Music\KMISynth demos"   # 24-bit WAVs + levels
.\scripts\make-audio-demos.ps1                                                 # regenerate docs/audio MP3s (needs ffmpeg)
```

## UI snapshots

Set `KMI_UI_SNAPSHOT_DIR` and run the standalone app. It renders every page (plus a few non-default states) to PNG files, round-trips every factory preset through the plugin parameters (`presets-check.txt`), and exercises MIDI learn (`midi-check.txt`):

```powershell
$env:KMI_UI_SNAPSHOT_DIR = "$env:TEMP\kmi-snap"; .\build\plugin\KMISynth_artefacts\Release\Standalone\KMISynth.exe
```

Snapshot mode changes parameters during its second pass, so use a throwaway instance.

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request (Windows, VS 2022). It builds Release, runs the engine tests through ctest, validates the VST3 with **pluginval** at strictness 10, builds the installer, and uploads the VST3, installer and pluginval logs as artifacts.

## Format compatibility

Enum orders and mod source/destination indices are part of the preset format: **append only**. New built-in wavetables take indices after the reserved User slots (50–57), so existing presets keep working.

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
