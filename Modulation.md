# Modulation: Mod Matrix and Macros

Beyond the [[hard-wired routes|Signal-Flow#hard-wired-connections]] (Env 1/2/3 and LFO 1/2/3 to the filters and VCA), all modulation goes through two places:

- the **Mod Matrix**: 32 routes, each *source → destination × depth*;
- the **Macros**: 8 knobs, each driving up to 8 destinations.

## Adding a route

The fast way: **right-click any knob › Modulate with…** and pick a source. A route appears on the **Mod Matrix** page and the knob gets an orange **modulation ring** showing how far the modulation reaches.

Or open the **Mod Matrix** page and fill in a free slot:

| Field | Notes |
|---|---|
| **Source** | What moves (list below) |
| **Destination** | What gets moved |
| **Depth** | −1…+1 (bipolar). Negative depth inverts the source. |

Up to **32 routes** per patch. Several routes can target the same destination; their effects add up.

## Sources

| Group | Sources | Notes |
|---|---|---|
| Envelopes | Env 1–5, Osc 1–8 Env | Per voice |
| LFOs | LFO 1–5 (bipolar), LFO 1+ – LFO 5+ (unipolar) | Per voice (Poly) or shared (Single / Free) |
| Note | Keytrack, Velocity, Release Velocity, Random per Note | *Release Velocity* is known only at key-up: use it for release times and tails (**Living Strings**) |
| Pressure | Poly Aftertouch, Channel Aftertouch | With MPE on, a note's channel pressure feeds its Poly Aftertouch routes |
| Controllers | Mod Wheel, Pitch Bend, Expression, Sustain Pedal, CC 0–127 | MIDI-learned CCs still reach the matrix as CC sources |
| MPE | Timbre (MPE CC74) | Per note with MPE on; global CC74 otherwise |
| Voice | Voice Mod (bipolar), Voice Mod+ (unipolar) | A fixed offset per voice number: see [[Voice Mod|Voice-and-Performance#voice-mod]] |
| Macros | Macro 1–8 | |

## Destinations

| Group | Destinations |
|---|---|
| Each oscillator (Osc 1–8) | Level, Env Level, Pitch, Fine, Feedback, Pan, Scan |
| All oscillators at once | All Osc Level, Env Level, Pitch, Fine, Feedback, Pan, Scan |
| By role | Carriers Level, Carriers Env Level, Modulators Level, Modulators Env Level |
| Digital filter | Cutoff, Resonance, Morph, Drive, Env 1 Amt, LFO 1 Amt, Level |
| Analog filter | Cutoff, Resonance, Pre-Drive, Env 2 Amt, LFO 2 Amt |
| VCA | Level, LFO 3 Amt |
| Envelopes (Env 1–5) | Attack, Decay, Sustain, Release, Level |
| LFOs (LFO 1–5) | Rate, Level |
| Voice | Unison Detune, Pan, Vibrato Amount, Glide Time |
| Algorithm | Algorithm Morph |
| **Route depths** | Mod 1 Depth … Mod 32 Depth |
| Effects | Pre-FX Param 1, Param 2, Dry/Wet · Delay Time, Feedback, Wet Tone, Feedback Tone, Dry/Wet · Reverb Time, Tone, Hi Damp, Lo Damp, Dry/Wet · Post-FX Param 1, Param 2, Dry/Wet |

**Carriers / Modulators Level** follow the algorithm: *Modulators Level* is one destination that means "brightness" in almost any FM patch, and it keeps working if you change the algorithm.

**Effects are global.** Their destinations take values from the most recently started voice, so per-voice sources such as Poly LFOs behave as they would on a mono synth. What *Param 1* and *Param 2* do depends on the insert type: see [[Effects#modulating-the-inserts]].

### Depth of depth

Any route's depth can be a destination. **Pressure Organism** uses this: channel pressure and the mod wheel scale a random-FM route. The idea looks like this:

| Slot | Source | Destination | Depth |
|---|---|---|---|
| 1 | Random per Note | a modulator's Level | 0 |
| 2 | Channel Aftertouch | Mod 1 Depth | + |
| 3 | Mod Wheel | Mod 1 Depth | + |

Slot 1 does nothing until you press harder or move the wheel. Use this to make vibrato only come in on the wheel, an LFO only shake the filter when you press, and so on.

## Macros

![Home page with macros](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/home.png)

A **macro** is one knob that moves up to **8 destinations at once**, each with its own depth. Macros:

- appear on the **Home** page (Macro 1–8) and the **Macros** page (one card per macro, with its 8 routes);
- are DAW-automatable and [[MIDI-learnable|Voice-and-Performance#midi-learn]];
- can be stepped by the [[Sequencer]]'s **macro lanes**;
- are mod-matrix **sources** too, so a macro can also scale other routes.

Every factory preset sets **Macro 1** and **Macro 2** to something useful. When you make a patch, give it two or three: for example

| Macro | Routes |
|---|---|
| **Brightness** | Modulators Level +0.4, D.Filter Cutoff +0.3 |
| **Attack** | Env 3 Attack +0.6, Env 1 Attack +0.4 |
| **Space** | Reverb Dry/Wet +0.5, Delay Dry/Wet +0.3 |
| **Motion** | LFO 4 Level +0.8, LFO 4 Rate +0.3 |
| **Grit** | Osc feedback +0.5, Post-FX Param 1 (Distort drive) +0.4 |

**Grand Tour** uses all eight: Morph, Brightness, Motion, Space, Grit, Width, Snap, Echo.

## Seeing modulation

- **Orange rings** on knobs show the reachable range of every routed destination; a dot follows the live value of the newest voice.
- The **Oscillators** page section titles show the algorithm roles, so you know whether a level route changes loudness or brightness.

## Classic routes

| Effect | Route |
|---|---|
| Velocity brightness | Velocity → Modulators Level |
| Aftertouch swell | Channel Aftertouch → A.Filter Cutoff and VCA Level |
| Wheel-controlled wobble | LFO 4 → D.Filter Cutoff (depth 0) + Mod Wheel → Mod *n* Depth |
| Per-note variation | Random per Note → Osc 1 Fine, Osc 1 Pan |
| Evolving timbre | LFO 5 (Free, slow) → All Osc Scan |
| Algorithm movement | LFO / envelope → Algorithm Morph (with Algorithm Mode = Morph) |
| Keyboard-dependent decay | Keytrack → Env 3 Decay (negative depth: higher notes decay faster) |
| Pitch drop on attack | Env 4 (fast decay, sustain 0) → All Osc Pitch |
