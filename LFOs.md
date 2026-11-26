# LFOs

KMISynth has **5 LFOs** and a separate **vibrato LFO**.

![LFOs page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/lfos.png)

| LFO | Fixed job | Amount knob |
|---|---|---|
| **LFO 1** | Digital filter cutoff | *LFO 1 Amount* (Filters / VCA) |
| **LFO 2** | Analog filter cutoff | *LFO 2 Amount* |
| **LFO 3** | VCA (tremolo) | *LFO 3 Amount* |
| **LFO 4, LFO 5** | None: free for the mod matrix | — |
| **Vibrato** | Pitch, scaled by the mod wheel | *Vibrato Amount* (Voice page) |

Every LFO is available in the mod matrix twice: **LFO N** (bipolar, −1…+1) and **LFO N+** (unipolar, 0…1). Use the unipolar version when you only want to add (e.g. a filter that opens but never closes below its setting).

## Controls

| Control | Range / options | Notes |
|---|---|---|
| **Wave** | Sine, Triangle, Saw Up, Saw Down, Square, Pulse 27%, Pulse 13%, S&H, Noise, Random, Step | *S&H* holds a random value each cycle; *Random* is smoother random movement; *Step* plays the drawn sequence |
| **Rate** | 0–150 Hz | One continuous range, from very slow to audio rate |
| **BPM Sync** / **Sync Division** | 1/64T … 48 bars | Locks the rate to the host tempo |
| **Trig Sync** | Poly, Single, Free | See below |
| **Delay** / **Fade** | ms | Wait, then fade in (classic delayed vibrato: **Phase Brass**, **Square Hero**) |
| **Phase** | 0–360° | Start phase on retrigger |
| **Phase Stagger** | degrees | *Free* mode only: offsets each voice's phase, so voices move out of step (**Living Strings**) |
| **Level** | 0–100% | Output of the LFO |
| **Smooth** | 0–100% | Rounds off sharp edges (squares, S&H, steps) |
| **One-Shot** | Off, On, Step | *On*: run one cycle then stop (an extra envelope). *Step*: advance one step per note instead of running (**Glitch Conveyor**) |
| **Steps** | 2–64 | Length of the step sequence |

## Shape preview and handles

Below the controls, the **Shape** graph runs a copy of the LFO and draws **three cycles from note-on**, exactly as it will play: wave, phase, smoothing, delay, fade-in and level. Synced rates are drawn at 120 BPM. With a Step wave it sits beside the step editor.

Drag its handles to edit:

| Handle | Drag | Sets |
|---|---|---|
| Right edge (with a dashed level line) | Up / down | **Level** |
| On the curve where the wave starts | Sideways | **Phase**: drag right to slide the wave right |
| Bottom marker | Sideways | **Delay** |
| Top marker | Sideways | **Fade** (measured from the end of the delay) |

Rate stays on its knob: the graph always shows three cycles, whatever the rate.

### Trigger modes

| Mode | Behaviour | Use for |
|---|---|---|
| **Poly** | Every voice has its own LFO, restarted on each note | Per-note wobble, delayed vibrato, consistent attacks |
| **Single** | One shared LFO, restarted whenever a new note starts | Step patterns that restart from the first key, synced gates |
| **Free** | One shared LFO that never restarts | Slow evolving pads and drones (with optional phase stagger) |

## Step LFO

Set **Wave** to **Step** and draw the sequence with the mouse in the step editor (up to 64 steps, −1…+1 each). Sync it to the tempo for rhythmic filter or FM patterns: **Step Machine** uses a step LFO on the filter and another on FM depth, and **Tempo Machine** combines one with the arpeggiator. The step values are saved with the patch.

## Vibrato

The vibrato LFO (Voice page) is controlled by the **mod wheel**:

| Control | Notes |
|---|---|
| **Vibrato Amount** | Semitones of vibrato at full mod wheel (0–12, default 0.5) |
| **Vibrato Rate** / **BPM Sync** | Speed |
| **Vibrato Wave** | Sine, Triangle, Square, S&H, Noise |

## Ideas

- **Slow timbre drift:** LFO 4, Free, 0.1 Hz → *Osc 2 Level* at a small depth.
- **Auto-pan:** LFO 5 → *Voice Pan*.
- **Wave scanning:** LFO 4, Triangle, 0.05 Hz → *All Osc Scan* (with Scan Range set on the oscillators).
- **Trance gate:** LFO 3, Square, synced to 1/16, *LFO 3 Amount* full (**Trance Gate**).
- **Random per-note colour:** S&H LFO in Poly mode → modulator level.
- **Audio-rate:** push an LFO above 50 Hz on a filter or oscillator pitch for growls and AM-like tones.
