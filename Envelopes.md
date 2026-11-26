# Envelopes

Each voice has **13 envelopes**: five main envelopes on the **Envelopes** page, and one per oscillator (on the Oscillators page, beside the oscillator). They all share the same design. Env 1–3 (the filter and VCA envelopes) can also be edited on the **Filters / VCA** page, next to what they control.

| Envelope | Fixed job | Also available as |
|---|---|---|
| **Env 1** | Digital filter cutoff (*Env 1 Amount*) | Mod source, oscillator *Env Source* |
| **Env 2** | Analog filter cutoff (*Env 2 Amount*) | Mod source, oscillator *Env Source* |
| **Env 3 (VCA)** | Loudness of the voice | Mod source, oscillator *Env Source* |
| **Env 4, Env 5** | None: free for the mod matrix | Mod source |
| **Osc 1–8 Env** | That oscillator's level (*Env Level*) | Mod source |

## Stages: DAHDSR

```
level
  │      ┌──hold──┐
  │     /          \__decay__
  │    /                     \________ sustain ________
  │   / attack                                        \ release
  │__/                                                 \____
  └─delay──────────────────────────────────── key up ─┘
```

| Control | Notes |
|---|---|
| **Delay** | Wait before the attack starts |
| **Attack** | Rise to full |
| **Hold** | Stay at full |
| **Decay** | Fall to the sustain level |
| **Sustain** | Level held while the key is down (0–100%) |
| **Release** | Fall to zero after the key is released |
| **Attack / Decay / Release Curve** | −1…+1: shape of each segment (0 = linear) |
| **Level** | Overall output of the envelope |
| **Velocity Amount / Velocity Curve** | How much, and how, velocity scales the envelope |

## Editing on the graph

Every envelope graph has five round handles. Drag them instead of (or as well as) turning the knobs:

| Handle | Drag sideways | Drag up / down |
|---|---|---|
| **Delay** (bottom left) | Delay time | — |
| **Attack peak** | Attack time | **Level** (Env 1–5 only; oscillator envelopes have no Level) |
| **Hold** (just right of the peak when Hold is 0) | Hold time | — |
| **Decay / sustain** | Decay time | Sustain level |
| **Release** (right edge) | Release time: left is shorter | — |

The graph always fits its box and redraws the new shape as you drag, keeping the handle under the mouse. Each drag is one Undo step and records as host automation. Times are drawn on a square-root scale so short and long stages both stay visible.

When an oscillator's **Env Source** is Env 1–3, its own envelope is unused: the whole envelope panel is greyed out and its title says which envelope it follows.

## Modes

| Control | Effect |
|---|---|
| **Fast / Slow** | *Slow* stretches all the times for long evolving sounds. The time knobs keep showing their Fast-mode value. |
| **BPM Sync** | Each segment snaps to the nearest tempo division. |
| **Legato** | A new note played while others are held doesn't retrigger the envelope. |
| **Reset** | On: every trigger restarts from zero. Off: the attack starts from wherever the envelope currently is (smoother for fast playing). |
| **Freerun** | Delay–Attack–Hold–Decay always run to the end, even if the key is released early (good for percussion). |
| **Loop** | Off, 2–50 passes, or infinite. While the key is held, the envelope repeats. |
| **Stage Loop** | Which part loops: *Delay>Attack*, *Delay>Hold* or *Delay>Decay*. Greyed out while Loop is Off. |

Looping, tempo-synced envelopes make rhythmic patterns without an LFO (hear **Clockwork Garden** and **Poly Ticks**, which tick 3 against 2 and 3 against 4).

## Triggers

Each envelope has up to **4 trigger sources**:

| Trigger | Starts the envelope when… |
|---|---|
| **Note On** | A note starts (the default) |
| **LFO 1–5 Cycle** | That LFO starts a new cycle |
| **Sustain Down** | The sustain pedal is pressed |
| **CC Threshold** | The chosen MIDI CC crosses the threshold (set *Trigger CC* and its threshold in the **Trigger Sources** section of the Envelopes page; shared by all envelopes) |
| **Tap** | You click the **Tap** button on the Envelopes page |

The **Tap** button, **Trigger CC** and **Threshold** are greyed out until some envelope actually uses that trigger. Triggers other than Note On act only while the note is held. An envelope **without** Note On waits for its other triggers. If that envelope is the **VCA** (Env 3), the note stays silent until something triggers it.

**Example (Gated Pulse):** Env 3 triggers on *Note On* and *LFO 4 Cycle*, with LFO 4 synced to 1/16. Hold a chord and the VCA retriggers every 16th.

## Typical shapes

| Sound | Attack | Decay | Sustain | Release |
|---|---|---|---|---|
| Piano / electric piano (VCA) | 0 | 3000 ms | 0 | 400 ms |
| Organ (VCA) | 0–5 ms | — | 100% | 30 ms |
| Pad (VCA) | 800 ms | — | 100% | 2000 ms |
| Pluck (VCA) | 0 | 300–600 ms | 0 | 200 ms |
| FM modulator "bright attack" (osc env) | 0 | 800 ms | 0 | — |
| Brass swell (filter env) | 80–200 ms | 600 ms | 60% | 300 ms |
