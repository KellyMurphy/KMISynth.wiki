# Voice and Performance

The **Voice** page holds everything about how notes are allocated and played: polyphony, unison, glide, vibrato, stereo, character, MPE and the [[Arpeggiator]].

![Voice page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/voice.png)

## Voice modes

| Mode | Behaviour |
|---|---|
| **Poly Rotate** | Each new note takes the next free voice in rotation (so release tails ring on). |
| **Poly Reassign** | Replaying a note reuses the voice already playing that note. |
| **Mono** | One voice, last-note priority. |
| **Mono Lo / Mono Hi** | One voice, lowest / highest held note wins. |
| **Unison** | Mono, with *Density* voices stacked and detuned on one note. |
| **Unison Lo / Unison Hi** | Unison with low / high note priority. |
| **Unison Poly** | Polyphonic unison: the *Density* voices are shared between the held notes (e.g. Density 16 with 4 notes held = 4 voices per note). |

| Control | Notes |
|---|---|
| **Voice Limit** | 1–16 voices |
| **Density** | 1–16: voices per note in the unison modes |
| **Unison Detune** | Spread of the stacked voices (up to ±50 cents); also a mod destination |
| **Analog Feel** | Gentle random pitch drift per voice |
| **Random Phase** | Oscillators start at a random phase on every note |
| **Pitch Bend Range** | Semitones |
| **Oversampling** | 1× or 2× (default 2×; 1× saves CPU) |

**Unison Wall** shows six-voice detuned unison; **Living Strings** shows Unison Poly with analog feel.

## Glide

| Control | Notes |
|---|---|
| **Glide** | **Off**, **Glide** (smooth slide) or **Glissando** (steps in semitones, or through the scale when a [[scale|Scales-and-Tuning]] is set) |
| **Glide Time** | Also a mod destination |
| **Legato** | Glide only when notes overlap (mono modes) |

## Vibrato

The vibrato LFO is applied by the **mod wheel**: *Vibrato Amount* (semitones at full wheel), *Rate* or *BPM Sync*, and *Wave* (Sine, Triangle, Square, S&H, Noise). See [[LFOs#vibrato]].

## Osc Stereo

With **Osc Stereo** on, each note plays on a **left/right pair of voices**, which halves the polyphony. The two sides can differ:

| Control | Notes |
|---|---|
| **Osc Pan Applies To** | Carriers, Modulators or Both: which oscillators use their **Pan** knob |
| **Pan** (on each oscillator) | Where that oscillator sits between the two sides; also a mod destination |
| **Carrier Detune** | Spreads the two sides by up to ±20 cents |

Panning modulators means the *timbre* differs left and right, not just the level. Hear **Stereo Glass** (body left, tine right), **Wide Reed** and **Stereo Universe**.

## Panner

The **Panner** gives each new note the next position in a stereo sequence:

*Off, Alternate L-R, Alternate R-L, Alternate Narrow, Rotate L>R, Rotate R>L, Rotate L>R>L, Rotate R>L>R, Rotate Three, Rotate Three Rev, Sides Outward, Sides Inward, Sides Mirror, Sides Mirror Rev, Centre-Sides, Four Across, Random.*

| Control | Notes |
|---|---|
| **Panner Width** | How far the positions spread |
| **Panner Mode** | *Sequential* (keeps stepping) or *Reset* (restarts when all keys are up) |

Hear **Pan Pluck**.

## Voice Mod

**Voice Mod** is a table of 16 fixed offsets (−1…+1), one per voice number. It feeds the **Voice Mod** (bipolar) and **Voice Mod+** (unipolar) mod sources, so every voice can be slightly different in a repeatable way: route them to oscillator Fine for an ensemble, to Pan for width, to a filter for per-voice colour. **Strata Strings** gives each of the 16 voices its own tuning and pan this way.

(For *random* per-note variation, use the **Random per Note** source instead.)

## Character

| Control | Notes |
|---|---|
| **Bit Depth** | 4–24 bits (24 = off), applied to the oscillator sum before the filters |
| **Vintage Digital** | Reads raw, aliasing wavetables without interpolation, for an early-digital sound |

Hear **Bit Choir** (10 bits), **Retro Bells**, **Stepped Arp** (8 bits) and **Glitch Bits** (6 bits).

## MPE

Turn on **MPE** (lower zone) for expressive controllers:

- MIDI channel 1 is global; channels 2–16 each carry one note.
- A note's own pitch bend uses the **MPE Bend Range** (default 48 semitones).
- Its channel pressure drives every *Poly Aftertouch* routing (oscillator levels, both filters, VCA, mod matrix) for that note only.
- Its CC74 drives the **Timbre** mod source. Outside MPE, CC74 drives Timbre for all notes.
- Bends sent before a note-on apply to that note, and the same key held on two channels releases independently.

VST3 Note Expression isn't supported yet. Hosts with MPE support (Cubase, Bitwig and others) send MPE to VST3 plugins instead. Try **Pressure Glide** and **Expressive Brass** (both also work on an ordinary keyboard).

## MIDI learn

1. Right-click any knob, switch or choice and pick **MIDI Learn**.
2. Move a controller (CC 0–119). **Esc** cancels.

- Each parameter answers to one CC, and each CC drives one parameter. Learning again moves the mapping.
- Learned CCs still reach the mod matrix as CC sources.
- Mappings are saved with the **host session**, not in presets, so changing presets keeps your controller layout.
- Remove one with **Forget MIDI CC** on the control, or all with **Clear all MIDI mappings** in the preset menu.
- The header shows the mapping count, and the knob menu shows the assigned CC.

## Other MIDI

- **Sustain pedal** holds notes (and the arpeggiator's keys), and is a mod source and an envelope trigger.
- **Poly aftertouch** is supported per note; **channel aftertouch**, **expression** and every CC are mod sources.
- MIDI is sample-accurate.
