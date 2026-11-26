# User Interface

The window scales from **75% to 200%** with a fixed aspect ratio (drag the corner). Each page is laid out in full-width rows of panels, with the graphs (envelopes, LFO shapes, scopes, editors) taking the spare height. Pages show only the controls that apply: an effects slot shows only the selected effect's parameters, and an oscillator shows only the pitch controls for its pitch mode. Controls that are shown but do nothing in the current setup are [greyed out](#greyed-out-controls).

## Header

| Control | What it does |
|---|---|
| **Preset name** | Opens the [preset browser](Presets-and-Randomiser#the-preset-browser). |
| **◀ / ▶** | Previous / next factory preset. |
| **Init** | Loads a blank patch: one sine on Osc 1, filters open, the *Eight Carriers* algorithm. |
| **Random** | Opens the [Randomiser](Presets-and-Randomiser#the-randomiser). |
| **Load / Save** | Open or save a `.kmip` preset file. **Save** first asks for the patch's author, description and tags if any are missing. |
| **About…** | [About Patch](Presets-and-Randomiser#about-patch): the patch's name, author, description and tags, with an **Edit** button. |
| **Undo / Redo** | Step through parameter changes (each Random press is one step). |
| **Voice count** | How many voices are sounding. |
| **MIDI mappings** | The number of [MIDI-learned](Voice-and-Performance#midi-learn) controls. |

## Pages

| Page | Contents | Reference |
|---|---|---|
| **Home** | Macros 1–8 and voice basics, the algorithm diagram beside the output scope, then the main filter and effect controls | — |
| **Algorithm** | Algorithm mode, preset choice, morph slots, a live carrier/modulator diagram and the clickable 8×8 matrix | [Algorithms](Algorithms) |
| **Oscillators** | One oscillator at a time (or group edit), with its envelope, waveform picture and Load WAV | [Oscillators](Oscillators) |
| **Filters / VCA** | Digital filter, analog filter, VCA and gain staging, with their three envelopes (Env 1–3) editable below | [Filters and VCA](Filters-and-VCA) |
| **Envelopes** | Env 1–5: a large graph with drag handles, curves, loops, triggers and a Tap button | [Envelopes](Envelopes) |
| **LFOs** | LFO 1–5 with a shape preview (drag handles) and the step-LFO editor | [LFOs](LFOs) |
| **Mod Matrix** | 32 routes: source, destination, depth | [Modulation](Modulation) |
| **Macros** | 8 macro cards, each with 8 destinations | [Modulation#macros](Modulation#macros) |
| **Effects** | 1 Pre-FX → 2 Delay → 3 Reverb → 4 Post-FX, left to right, above the output scope | [Effects](Effects) |
| **Voice** | Polyphony, glide, vibrato, Osc Stereo, Panner, MPE, character, Voice Mod, arpeggiator | [Voice and Performance](Voice-and-Performance), [Arpeggiator](Arpeggiator) |
| **Scales** | Scale, root, Key Lock, tuning, Scala files | [Scales and Tuning](Scales-and-Tuning) |
| **Sequencer** | Piano roll for two note tracks plus 8 macro lanes | [Sequencer](Sequencer) |

There is also an on-screen **keyboard** for playing without a controller, and an **oscilloscope**.

The Oscillators, Envelopes, LFOs and Sequencer pages have a row of tabs (Osc 1–8 / Group Edit, Env 1–5, LFO 1–5, Track 1 / Track 2 / Macro Lanes). Each page **remembers its tab**: leave the LFOs page on LFO 3 and it comes back on LFO 3. The editor also reopens on the page you left. (This lasts while the plugin is loaded; a new session starts on Home.)

## Working with controls

| Action | Result |
|---|---|
| Drag | Change the value |
| **Ctrl**-drag | Fine adjustment |
| Double-click | Reset to default |
| Hover | Tooltip |
| Right-click | Menu: **Reset**, **Copy / Paste**, **Modulate with…**, **MIDI Learn** / **Forget MIDI CC** |

**Modulate with…** adds a route to the [[mod matrix|Modulation]] from the source you choose to that control.

### Greyed-out controls

A control is greyed out (dimmed, and it can't be changed) whenever another setting means it would do nothing. It comes back as soon as that setting changes. Some examples:

| Greyed out | Because |
|---|---|
| Preset Algorithm | The algorithm Mode is Morph or Custom |
| Morph knob and Morph Slots | The algorithm Mode isn't Morph |
| An oscillator's Mode | It modulates nothing in this algorithm (carrier only) |
| Wave Scan | Scan Range is 0 (off) |
| Keyscale break and curves | Their depth is 0 |
| An oscillator's whole envelope | Its Env Source is Env 1–3 (it follows that envelope instead) |
| Loop Stages | Loop is Off |
| Tap, Trigger CC, Threshold | No envelope uses that trigger |
| Delay, Reverb or Arpeggiator settings | That effect, or the arpeggiator, is off |
| Glide Time, Glide Legato | Glide is Off |
| Vibrato rate, sync and wave | Vibrato depth is 0 |
| Sequencer and track settings | The sequencer, or that track, is off (the pattern stays editable) |
| A mod-matrix or macro route's depth | The route has no source or destination |

### Drag handles on the graphs

Envelope and LFO graphs have round handles you can drag; the knobs follow, and each drag is one Undo step and records as automation.

- **Envelopes** (on the Envelopes, Filters / VCA and Oscillators pages): delay, attack peak (up/down sets Level on Env 1–5), hold, decay and sustain level, release. The graph refits as you drag, with the handle kept under the mouse. See [[Envelopes|Envelopes#editing-on-the-graph]].
- **LFOs:** level (right edge), phase (where the wave starts), delay (bottom marker) and fade-in (top marker). See [[LFOs|LFOs#shape-preview-and-handles]].

### Modulation rings

A knob whose parameter is the destination of a mod-matrix route or a macro shows an **orange outer arc**: the range the modulation can reach. Bipolar sources (LFOs, pitch bend, Voice Mod, random) extend both ways. A dot on the arc follows the live, modulated value of the newest voice. Rings are the quickest way to see what a preset is doing.

## Screenshots

| | |
|---|---|
| ![Oscillators](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/oscillators.png) | ![LFOs](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/lfos.png) |
| **Oscillators**: the waveform panel shows Wave Scan's live crossfade | **LFOs**: a step sequence drawn with the mouse, and the shape preview |
| ![Filters / VCA](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/filters.png) | ![Envelopes](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/envelopes.png) |
| **Filters / VCA**: the filters and VCA with their envelopes | **Envelopes**: drag the handles on the graph |
| ![Effects](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/effects.png) | ![Voice](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/voice.png) |
| **Effects**, in signal order above the scope | **Voice**: polyphony, glide, stereo, MPE, arpeggiator |
| ![Scales](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/scales.png) | ![Sequencer](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/sequencer.png) |
| **Scales** | **Sequencer** |
