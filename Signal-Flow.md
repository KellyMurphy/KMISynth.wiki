# Signal Flow: How the Modules Interact

This page explains how sound travels through KMISynth and how the control modules (envelopes, LFOs, MIDI, macros, sequencer) reach the parts that make the sound.

## The audio path

```mermaid
flowchart LR
    subgraph VOICE["Each voice (×16)"]
        direction LR
        subgraph OSCS["8 oscillators + algorithm"]
            M["Modulators<br/>(reshape carriers)"] -->|Mode: PM / FM / Sync / PD| C["Carriers<br/>(heard)"]
        end
        C --> SUM["Σ carriers<br/>× OSCs Level"]
        D["Direct Out<br/>(Osc 2–8)"] --> SUM
        SUM --> BIT["Bit Depth<br/>4–24 bits"]
        BIT --> DF["Digital Filter<br/>18 types · Drive<br/>Env 1 · LFO 1"]
        DF --> AF["Analog Filter<br/>4-pole ladder · Pre-Drive<br/>Env 2 · LFO 2"]
        AF --> VCA["VCA<br/>Env 3 · LFO 3<br/>pan"]
    end
    VCA --> MIX["Voice mix<br/>(stereo)"]
    MIX --> PRE["① Pre-FX insert"] --> DLY["② Delay"] --> REV["③ Reverb"] --> POST["④ Post-FX insert"] --> PL["Patch Level"] --> OUT(("Out"))
```

Step by step:

1. **Oscillators.** Each voice runs 8 oscillators. The [[algorithm|Algorithms]] decides which ones are **carriers** and which are **modulators**. Modulators never reach the output by themselves. They change the carrier they are wired to, in the way their **Mode** describes (see [[Oscillators]]). Oscillators are evaluated 8 → 1, so a higher-numbered modulator acts on the current sample.
2. **Carrier sum.** The carriers, plus any oscillator with **Direct Out** on, are summed and scaled by **OSCs Level**.
3. **Bit Depth.** Optional quantisation (4–24 bits; 24 = off), before the filters.
4. **Digital filter.** One of 18 types (ladders, SVF morph, diode, modular, 8-pole, Vowel…), with Drive (pre or post), its own **Output Level**, and dedicated **Env 1** and **LFO 1** amounts.
5. **Analog filter.** A modelled 4-pole low-pass ladder with **Pre-Drive**, dedicated **Env 2** and **LFO 2** amounts. It keytracks by default.
6. **VCA.** The loudness of the voice: **Env 3** × velocity, plus **LFO 3** (tremolo), poly aftertouch and an optional constant **Initial Level** (for drones). The voice is then panned (Osc Stereo, Panner, unison spread, Voice Pan).
7. **Effects.** All voices are mixed into stereo and run through **1 Pre-FX → 2 Delay → 3 Reverb → 4 Post-FX**. Effects are global (one set for the whole instrument).
8. **Patch Level** sets the final volume.

The engine runs at **2× oversampling** by default and decimates back to the host rate before the effects.

## Why "carrier" and "modulator" matter

The algorithm changes what an oscillator's controls *mean*:

| Control | On a carrier | On a modulator |
|---|---|---|
| **Initial Level / Env Level** | Volume of that oscillator in the mix | **Modulation depth**: how bright or strange the carrier becomes |
| **Pitch / Ratio** | The note you hear | The *kind* of timbre: whole-number ratios are harmonic, others inharmonic (bells, metal) |
| **Mode** | Ignored | *How* it acts on the carrier: Phase Mod, Freq Mod, PW Mod, Hard Sync, PD Square / Saw / Saw-Pulse |
| **Oscillator envelope** | Volume contour of that layer | **Timbre** contour (bright attack that mellows, etc.) |

The section titles on the Oscillators page always tell you which role an oscillator has (*Carrier* or *modulates Osc N using Mode*).

## The control path

Nothing in the audio path moves on its own. These modules move it:

```mermaid
flowchart LR
    subgraph SOURCES["Modulation sources"]
        E["Env 1–5<br/>Osc Env 1–8"]
        L["LFO 1–5<br/>(bipolar & unipolar)"]
        MIDI["Velocity · Release vel<br/>Keytrack · Mod wheel<br/>Pitch bend · Aftertouch<br/>Expression · Sustain · CC 0–127<br/>MPE Timbre"]
        V["Voice Mod · Random per Note"]
        MAC["Macros 1–8"]
    end
    SEQ["Sequencer<br/>macro lanes"] --> MAC
    HOST["DAW automation<br/>MIDI learn"] --> MAC
    E -->|fixed| DFc["Env 1 → Digital filter<br/>Env 2 → Analog filter<br/>Env 3 → VCA"]
    L -->|fixed| LFc["LFO 1 → Digital filter<br/>LFO 2 → Analog filter<br/>LFO 3 → VCA"]
    E --> MM["Mod Matrix<br/>32 routes"]
    L --> MM
    MIDI --> MM
    V --> MM
    MAC --> MM
    MAC -->|8 routes each| DEST
    MM --> DEST["Destinations<br/>oscillator level / pitch / pan / scan<br/>filters · VCA · envelopes · LFOs<br/>voice · algorithm morph<br/>other routes' depth · effects"]
```

### Hard-wired connections

Some routes exist without touching the mod matrix:

| Source | Destination | Knob that sets the amount |
|---|---|---|
| Env 1 | Digital filter cutoff | *Env 1 Amount* (Filters / VCA) |
| Env 2 | Analog filter cutoff | *Env 2 Amount* |
| Env 3 | VCA (loudness) | always on; this *is* the amplitude envelope |
| LFO 1 | Digital filter cutoff | *LFO 1 Amount* |
| LFO 2 | Analog filter cutoff | *LFO 2 Amount* |
| LFO 3 | VCA (tremolo) | *LFO 3 Amount* |
| Each oscillator's own envelope | That oscillator's level | *Env Level* on the oscillator (or set *Env Source* to Env 1, 2 or 3 to share a main envelope) |
| Velocity | Oscillator level, filter envelopes, VCA | *Velocity* / *Vel > Env* knobs |
| Poly aftertouch | Oscillator level, both filters, VCA | *Poly Aftertouch* knobs |
| Key position | Oscillator pitch, filter cutoff, oscillator level | *Keytrack*, *Keyscale* |
| Mod wheel | Vibrato (vibrato LFO) | *Vibrato Amount* (Voice) |

**Env 4, Env 5, LFO 4 and LFO 5** have no fixed job. Use them through the mod matrix, as envelope or LFO triggers, or for anything else.

### The mod matrix and macros

- The **mod matrix** has 32 routes. Each route has a source, a destination and a bipolar depth. A route's depth can itself be a destination, so the mod wheel can scale how much an LFO does ("depth of depth").
- **Macros** are 8 knobs, each driving up to 8 destinations with their own depths. They can be automated by the DAW, MIDI-learned, driven by the [[Sequencer]]'s macro lanes, and used as sources in the mod matrix.

See [[Modulation]] for the full source and destination lists.

### Per-voice vs global

| Per voice (every note has its own) | Shared (one for the instrument) |
|---|---|
| Oscillators, algorithm morph position, filters, VCA | Effects (their mod destinations take values from the most recently started voice) |
| Envelopes | LFOs set to *Single* or *Free* |
| LFOs set to *Poly* | Arpeggiator, sequencer |
| Velocity, keytrack, poly aftertouch, MPE bend/pressure/timbre, Voice Mod, Random per Note | Mod wheel, pitch bend (outside MPE), channel aftertouch, CCs, macros |

### Timing and triggers

- Notes from MIDI, the [[Arpeggiator]] or the [[Sequencer]] start voices, which start their envelopes and Poly LFOs.
- Envelopes can also be retriggered by an **LFO cycle**, the **sustain pedal**, a **MIDI CC threshold** or the **Tap** button ([[Envelopes#triggers]]). This is how gated and rhythmic patches work (hear **Gated Pulse** and **Poly Ticks**).
- Envelopes and LFOs that nothing listens to are paused to save CPU. They resume from where they stopped if a route starts using them mid-note.

## Pitch path

Key → [[Scales and Tuning|Scales-and-Tuning]] (Key Lock, tuning table) → glide/glissando → pitch bend / MPE bend / vibrato → each oscillator's pitch mode (**Semitone**, **Ratio** of the note, or a **Fixed frequency**) × keytrack.
