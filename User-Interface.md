# User Interface

The window scales from **75% to 200%** with a fixed aspect ratio (drag the corner). Pages show only the controls that apply: an effects slot shows only the selected effect's parameters, and an oscillator shows only the pitch controls for its pitch mode.

## Header

| Control | What it does |
|---|---|
| **Preset name** | Opens the [preset browser](Presets-and-Randomiser#the-preset-browser). |
| **◀ / ▶** | Previous / next factory preset. |
| **Init** | Loads a blank patch: one sine on Osc 1, filters open, the *Eight Carriers* algorithm. |
| **Random** | Opens the [Randomiser](Presets-and-Randomiser#the-randomiser). |
| **Load / Save** | Open or save a `.kmip` preset file. |
| **Undo / Redo** | Step through parameter changes (each Random press is one step). |
| **Voice count** | How many voices are sounding. |
| **MIDI mappings** | The number of [MIDI-learned](Voice-and-Performance#midi-learn) controls. |

## Pages

| Page | Contents | Reference |
|---|---|---|
| **Home** | Macros 1–8, the main algorithm, output, filter and effect controls, and an Arp switch | — |
| **Algorithm** | Algorithm mode, preset choice, morph slots, a live carrier/modulator diagram and the clickable 8×8 matrix | [Algorithms](Algorithms) |
| **Oscillators** | One oscillator at a time (or group edit), with its envelope, waveform picture and Load WAV | [Oscillators](Oscillators) |
| **Filters / VCA** | Digital filter, analog filter, VCA and gain staging | [Filters and VCA](Filters-and-VCA) |
| **Envelopes** | Env 1–5 with drawings, triggers and a Tap button | [Envelopes](Envelopes) |
| **LFOs** | LFO 1–5, including the step-LFO editor | [LFOs](LFOs) |
| **Mod Matrix** | 32 routes: source, destination, depth | [Modulation](Modulation) |
| **Macros** | 8 macro cards, each with 8 destinations | [Modulation#macros](Modulation#macros) |
| **Effects** | 1 Pre-FX → 2 Delay → 3 Reverb → 4 Post-FX | [Effects](Effects) |
| **Voice** | Polyphony, glide, vibrato, Osc Stereo, Panner, MPE, character, Voice Mod, arpeggiator | [Voice and Performance](Voice-and-Performance), [Arpeggiator](Arpeggiator) |
| **Scales** | Scale, root, Key Lock, tuning, Scala files | [Scales and Tuning](Scales-and-Tuning) |
| **Sequencer** | Piano roll for two note tracks plus 8 macro lanes | [Sequencer](Sequencer) |

There is also an on-screen **keyboard** for playing without a controller, and an **oscilloscope**.

## Working with controls

| Action | Result |
|---|---|
| Drag | Change the value |
| **Ctrl**-drag | Fine adjustment |
| Double-click | Reset to default |
| Hover | Tooltip |
| Right-click | Menu: **Reset**, **Copy / Paste**, **Modulate with…**, **MIDI Learn** / **Forget MIDI CC** |

**Modulate with…** adds a route to the [[mod matrix|Modulation]] from the source you choose to that control.

### Modulation rings

A knob whose parameter is the destination of a mod-matrix route or a macro shows an **orange outer arc**: the range the modulation can reach. Bipolar sources (LFOs, pitch bend, Voice Mod, random) extend both ways. A dot on the arc follows the live, modulated value of the newest voice. Rings are the quickest way to see what a preset is doing.

## Screenshots

| | |
|---|---|
| ![Oscillators](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/oscillators.png) | ![LFOs](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/lfos.png) |
| **Oscillators**: the waveform panel shows Wave Scan's live crossfade | **LFOs**: a step sequence drawn with the mouse |
| ![Effects](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/effects.png) | ![Voice](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/voice.png) |
| **Effects**, numbered in signal order | **Voice**: polyphony, glide, stereo, MPE, arpeggiator |
| ![Scales](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/scales.png) | ![Sequencer](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/sequencer.png) |
| **Scales** | **Sequencer** |
