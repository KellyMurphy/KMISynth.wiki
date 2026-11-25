# Oscillators

Every voice has **8 oscillators**. Each one reads a [[wavetable|Waveforms]], has its own pitch, level, feedback and envelope, and is either a **carrier** (heard) or a **modulator** (reshapes another oscillator), depending on the [[algorithm|Algorithms]].

![Oscillators page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/oscillators.png)

The Oscillators page edits one oscillator at a time. Its **section title** tells you its role: *Carrier*, or *modulates Osc N using Mode*. **Group edit** shows one parameter across all eight oscillators at once, with their envelopes overlaid.

## Waveform

| Control | Range | Notes |
|---|---|---|
| **Waveform** | 322 built-in + 8 User | See [Waveforms](Waveforms). Sine is the classic FM starting point. |
| **Invert** | on/off | Flips the wave upside down. |
| **Load WAV…** | — | Load a single-cycle file or a wavetable into the User slots. |

### Wave Scan

**Wave Scan** crossfades the oscillator from its selected wave through the next **Scan Range** waves, in Waveform-menu order.

| Control | Range | Notes |
|---|---|---|
| **Wave Scan** | 0–100% | 0 = the selected wave, 100% = *Scan Range* waves further on. |
| **Wave Scan Range** | 0 up to the whole bank | 0 = off. 15 sweeps one whole wavetable family when you start on its frame 1. |

Scan is a mod destination per oscillator (*Osc N Scan*) and for all oscillators at once (*All Osc Scan*). Route an LFO, envelope, velocity or macro to it (right-click › **Modulate with…**) and the timbre moves by itself. The picture beside the knobs shows the live crossfade. The **wavetable families** are made for this: pick frame 1 of a family (e.g. *FM Index 1*), set Scan Range to 15, and Wave Scan morphs through all 16 frames. See [Waveforms](Waveforms#wavetable-families).

Hear **Wave Scanner**, **Crystal Bloom**, **Growl Scan**, **Tidal Drone**, **Scan Orchestra**, **Wavetable Tour** and **Living Tables**.

## Pitch

**Pitch Mode** chooses how the oscillator's frequency is set. Only the controls for the chosen mode are shown.

| Pitch Mode | Controls | Use it for |
|---|---|---|
| **Semitone** | Semitone (−36…+36), Cents (−50…+50) | Carriers and layers tuned in musical intervals |
| **Ratio** | Ratio (0.25…64), Ratio Fine (−50…+100%) | Modulators. The pitch is a multiple of the note. |
| **Frequency** | Frequency (0–10 kHz), Frequency Fine | A fixed pitch whatever key you play: drum tones, formants, rumbles |

| Control | Range | Notes |
|---|---|---|
| **Keytrack** | −200…+200% | 100% = follows the keyboard normally; 0% = same pitch on every key. |
| **Phase** | 0–360° | Starting phase when the note begins (see also *Random Phase* on the Voice page). |

### Choosing a ratio

| Ratio | Result |
|---|---|
| 1, 2, 3, 4… | Harmonic, instrument-like tones. 1:1 is warm and saw-like, 2:1 square-ish and hollow. |
| 0.5 | Adds a sub-octave component. |
| 14 and other high integers | A glassy tine or click on the attack (electric piano). |
| 1.41, 3.5, 7.13 and other non-integers | Inharmonic: bells, metal, gongs. |
| Slightly off an integer (e.g. 1.01 via Ratio Fine) | Slow beating and movement. |

## Level

| Control | Range | Carrier | Modulator |
|---|---|---|---|
| **Initial Level** | 0–128 | Loudness | Modulation depth |
| **Env Level** | −128…+128 | How far the oscillator envelope raises (or lowers) the level | How far the envelope changes the depth over time |
| **Velocity** | −64…+64 | Harder playing = louder | Harder playing = brighter |
| **Poly Aftertouch** | −64…+64 | Pressure changes loudness | Pressure changes brightness |
| **Feedback** | 0–100 | The oscillator modulates itself: adds harmonics, then grit, then noise at high settings |

The level at any moment is *Initial Level × velocity scaling + aftertouch + modulation*, plus *Env Level × envelope*, limited to 0–full, and then multiplied by **keyscale**.

### Keyscale

Keyscale fades the oscillator away from a **breakpoint** key, separately below and above it. Use it to keep bright modulators from getting harsh in the high register, or to thin out the bass.

| Control | Range |
|---|---|
| **Keyscale Breakpoint** | Any MIDI note (default C4 / 60) |
| **Keyscale Low Depth / High Depth** | 0–100% (full depth reaches silence 4 octaves from the breakpoint) |
| **Keyscale Low Curve / High Curve** | −64 (exponential) … 0 (linear) … +64 (logarithmic) |

## Modulation mode

**Mode** only matters when the oscillator is a **modulator**. It decides how the oscillator changes the carrier(s) it is wired to.

| Mode | What it does | Good carriers | Try |
|---|---|---|---|
| **Phase Mod** | Classic "FM" (as in most FM synths). The modulator pushes the carrier's phase back and forth. Bright, stable pitch. | Sine, Triangle | **Velvet Tines**, **Glass Carillon** |
| **Freq Mod** | True frequency modulation: the modulator speeds the carrier up and slows it down. Similar brightness to Phase Mod; with asymmetric waves or high depth the perceived pitch can shift. | Sine | — |
| **PW Mod** | Warps the carrier's cycle like pulse-width modulation: the first and second halves stretch and squash. | Square, Saw, any table | **Narrow Gauge**, **Pulse Ribbon** |
| **Hard Sync** | Restarts the carrier's cycle at the modulator's rate, so the modulator sets the pitch you hear. The modulator's **level** speeds up the carrier inside each cycle (up to 8×): sweep the level for the tearing "sync sweep". | Saw, Square | **Sync Sweeper**, **Sync Pluck**, **Table Sync** |
| **PD Square** | Phase distortion that bends the carrier towards a square/pulse. | Sine | **Hammer Clav** |
| **PD Saw** | Phase distortion that bends the carrier towards a saw, closing like a filter as the level falls. | Sine | **Saw Pressure**, **Phase Brass** |
| **PD Saw-Pulse** | Saw and square distortion combined; resonant, vocal shapes. | Sine, Sine Skew | **Skew Bass** |

For **PW Mod, PD and Hard Sync**, the modulator's **pitch** sets how often the process happens per carrier cycle (keep it at Ratio 1 for a stable pitch), and its **level** sets the amount. KMISynth uses its own phase-warp formulation for these.

## Envelope and routing

| Control | Notes |
|---|---|
| **Oscillator N Envelope** | A full DAHDSR envelope for this oscillator (see [Envelopes](Envelopes)). It drives *Env Level*. |
| **Env Source** | *Self* (the oscillator's own envelope) or *Env 1 / Env 2 / Env 3*: follow one of the main envelopes instead, so several oscillators share one contour. |
| **Direct Out** (Osc 2–8) | Also send this oscillator to the output, on top of the algorithm. A modulator can be heard *and* modulate. |
| **Mute** | Silence the oscillator (useful while editing). |
| **Pan** (−64…+64) | Only with **Osc Stereo** on (Voice page): where this oscillator sits between the left and right voice of the pair. |

## Quick experiments

1. **Init**, algorithm **One Pair**. Osc 2: Ratio 1, raise Initial Level from 0 to 60. Sine → saw-like.
2. Change Osc 2's Ratio to 2: hollow, square-like. To 3.5: a bell.
3. Give Osc 2 Env Level 50, Initial Level 0, and a fast decay: each note starts bright and mellows. That is the heart of FM keys and plucks.
4. Osc 1 to **Saw**, Osc 2 Mode to **Hard Sync**, Ratio 1. Route the mod wheel (or an envelope) to *Osc 2 Level*: a sync lead.
5. Osc 2 Mode **PD Saw**, Osc 1 Sine. Sweep Osc 2's level: a "filter" sweep with no filter.

Next: [[Algorithms]] to wire more oscillators together, or [[Making a Patch|Making-a-Patch]] for a full walkthrough.
