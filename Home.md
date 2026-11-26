# KMISynth Wiki

**KMISynth** is a hybrid algorithmic polyphonic synthesizer for Windows and macOS (VST3 and Audio Unit plugins, and a standalone app). Download it from the [Releases page](https://github.com/KellyMurphy/KMISynth/releases). Each of its 16 voices has **8 multi-mode oscillators** wired together by **morphable algorithms (148 built in)**. They feed a **digital multimode filter**, then a **modelled analog 4-pole low-pass**, a **VCA**, and a four-stage **effects chain**, with deep modulation over all of it. The architecture follows the ASM Leviasynth, and all of the content (wavetables, algorithms, presets, phrases) is original.

![KMISynth Home page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/home.png)

## Start here

| If you want to… | Read |
|---|---|
| Install it and make a sound in five minutes | [Getting Started](Getting-Started) |
| Find your way around the screen | [User Interface](User-Interface) |
| Understand how the parts connect | [Signal Flow](Signal-Flow) |
| Build your first patch, step by step | [Making a Patch](Making-a-Patch) |
| Copy a working starting point for a bass, pad, bell… | [Patch Recipes](Patch-Recipes) |
| Hear all 256 factory sounds | [Sound Library](Sound-Library) · [🎧 player](https://kellymurphy.github.io/KMISynth/sounds.html) |

## Module reference

| Module | What it does |
|---|---|
| [Oscillators](Oscillators) | 8 per voice. Carriers make sound; modulators reshape carriers with 7 modes (Phase/Freq Mod, PW Mod, Hard Sync, 3 kinds of phase distortion). |
| [Waveforms](Waveforms) | 322 band-limited wavetables: 50 single waves and 17 scannable families of 16 frames, plus 8 User slots for your own WAVs. Wave Scan morphs through them. |
| [Algorithms](Algorithms) | 148 preset wirings, a Custom 8×8 matrix, and Morph across 8 slots. |
| [Filters and VCA](Filters-and-VCA) | 18-type digital filter → analog ladder → VCA, with gain staging. |
| [Envelopes](Envelopes) | 13 per voice (5 main + 8 oscillator envelopes), DAHDSR with curves, loops and alternative triggers. |
| [LFOs](LFOs) | 5 LFOs plus a vibrato LFO: poly, single or free-running, step sequences, S&H, one-shot. |
| [Modulation](Modulation) | A 32-slot mod matrix (routes can modulate other routes) and 8 macros with 8 routes each. |
| [Effects](Effects) | Pre-FX insert → Delay → Reverb → Post-FX insert. |
| [Voice and Performance](Voice-and-Performance) | Poly/mono/unison modes, glide, Osc Stereo, Panner, Voice Mod, bit depth, MPE, MIDI learn. |
| [Arpeggiator](Arpeggiator) | 10 modes including 64 original phrases, octave modes, ratchets, chance, swing and MIDI out. |
| [Sequencer](Sequencer) | Two polyphonic note tracks plus 8 macro lanes, up to 128 steps, real-time and step recording. |
| [Scales and Tuning](Scales-and-Tuning) | 44 scales plus Custom, Key Lock, 7 historical temperaments and Scala `.scl`/`.kbm` files. |

## Everything else

- [[Presets and the Randomiser|Presets-and-Randomiser]]: saving, About Patch (author, description, tags), the browser, community patches, `.kmip` files and the Random button.
- [[Building from Source|Building-from-Source]]: Windows (Visual Studio) and macOS (Xcode tools), CMake, tests, installer, demo renders, CI and releases.
- [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]].

## At a glance

| | |
|---|---|
| Format | VST3 and Standalone on Windows (x64); Audio Unit, VST3 and Standalone on macOS 11+ (universal: Apple Silicon and Intel) |
| Polyphony | 16 voices × 8 oscillators (Osc Stereo uses voices in pairs) |
| Oversampling | 2× (switchable to 1×) |
| CPU | A full patch (16 voices × 8 oscillators, 2× oversampling, all FX) uses about 14–15% of one core on a Ryzen 9 7940HS |
| Presets | 256 factory, with MP3 demos; user presets in `Documents/KMISynth/Presets`; a [community library](https://github.com/KellyMurphy/KMISynth-UserPatches) one click away |
| License | [GNU AGPL v3](https://github.com/KellyMurphy/KMISynth/blob/main/LICENSE) (built on JUCE, used under its AGPLv3 licence) |
