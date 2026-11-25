# Step Sequencer

The **Sequencer** page has **two polyphonic note tracks** and a **macro track** of 8 lanes, shown as a piano roll.

![Sequencer page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/sequencer.png)

## Tracks

| Track | Holds |
|---|---|
| **Track 1**, **Track 2** | Up to 4 notes per step, each with its own velocity and length (¼ step to 16 steps) |
| **Macro Lanes** | 8 lanes, each setting Macro 1–8 step by step. A lane drives its macro only when it is ticked on. |

Each track has its own settings:

| Control | Range |
|---|---|
| **On** | Track enabled |
| **Length** | 1–128 steps |
| **Rate** | Tempo division per step (default 1/16) |
| **Play Mode** | Forward, Backward, Ping-Pong, Random |
| **Transpose** | ±24 semitones (note tracks) |

Different lengths per track give polymetric patterns (e.g. Track 1 at 16 steps, Track 2 at 12, a macro lane at 7).

## Per-step settings

| Setting | Range | Effect |
|---|---|---|
| **Probability** | 0–100% | Chance the step plays |
| **Multi-trigger** | 1–4 | Hits inside the step |
| **Drift** | 0–100 | Random lateness (up to 30% of a step) and velocity spread, for a human feel |

## Trigger

| Trigger | Behaviour |
|---|---|
| **Host Transport** | Runs while the DAW plays, locked to its bar grid |
| **Held Key** | Runs while you hold a key, transposed by that key relative to C3. Great for playing a pattern from the keyboard live. |

## Recording

- **Real-time:** notes you play go into the step that is playing.
- **Step record:** notes go into the selected step, then the cursor moves on. Play a chord for a chord.
- Or draw and edit notes in the piano roll with the mouse.

## Using macro lanes

1. Select **Macro Lanes**, pick a lane, tick it **on**, then draw values.
2. Set up what that macro does on the **Macros** page (see [[Modulation#macros]]). A lane on Macro 1 that controls filter cutoff and modulator level gives a per-step timbre sequence; a lane on a Space macro can throw single steps into reverb.

## Output

**MIDI Out** sends the sequencer's notes to the host. The step data is saved with the patch.
