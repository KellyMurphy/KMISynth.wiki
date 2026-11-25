# Waveforms

Every oscillator reads one of **322 original band-limited wavetables** (mip-mapped per octave, so high notes don't alias, and built with an FFT at startup in about 0.1 s) or one of **8 User slots** you fill with your own WAV files:

- **50 single waves** in 6 groups (Basic, Shaped, Additive, Digital, Analog, FM);
- **17 wavetable families** of 16 frames each, made to be scanned;
- **8 User slots**.

The Waveform picker has a submenu per group, each wave with a small picture of its shape. The families sit under the **Wavetables** heading, one submenu per family.

> **Menu order is scan order.** [Wave Scan](Oscillators#wave-scan) goes from the selected wave through the next *Scan Range* waves in menu order: the single-wave groups first, then the families, then the User slots.

## Wavetable families

Each family is 16 frames of one idea with a control running from frame 1 to frame 16, so scanning through it morphs smoothly.

**To sweep a whole family:** pick **frame 1** of the family (e.g. *Vowel Morph 1*), set **Scan Range** to **15**, then move **Wave Scan**, or better, route an LFO, envelope, velocity, pressure or a macro to it. A smaller Scan Range sweeps part of the family; starting at a later frame offsets the sweep. Scanning past the last frame carries on into the next family.

| Family | What scanning it does |
|---|---|
| **Pulse Width** | A square that narrows to a thin pulse: classic PWM, without a modulator. |
| **Saw Bright** | A dark, almost sine-like tone that brightens into a full saw. |
| **Square to Saw** | Odd harmonics only (square), with the even harmonics fading in until it is a saw. |
| **Harmonic Build** | Harmonics added one at a time, from a pure sine up to 16 partials. |
| **Formant Sweep** | One formant peak sweeping from the fundamental up to the 48th harmonic. |
| **Vowel Morph** | Sung vowels on a 110 Hz voice, morphing a → e → i → o → u. |
| **FM Index** | A sine phase-modulated by a sine at the same pitch (1:1 FM), the index rising from 0 to 10: FM brightness in one oscillator. |
| **FM Octave** | A sine modulated an octave up, the index rising to 8. |
| **Hard Sync** | A synced saw, the slave climbing from 1× to 8× the master: the sync sweep without a modulator. |
| **Wavefold** | A sine folded back on itself harder and harder (West Coast style). |
| **Tube Drive** | A sine through asymmetric saturation, from clean to heavily driven (even harmonics). |
| **Phase Bend** | Cosine phase distortion, from a sine to a bright, resonant-sounding bend. |
| **Resonant Sweep** | A saw through a resonant low-pass whose cutoff sweeps up: a filter sweep baked into the table. |
| **Crusher** | A sine progressively bit-crushed and sample-reduced. |
| **Comb Sweep** | A saw through a moving comb filter: notches glide through the spectrum (flanger-like). |
| **Organ Stops** | 16 drawbar registrations, from a lone 8′ through richer and brighter stop combinations. |
| **Spectra** | Four deterministic pseudo-random spectra blending into each other: bright, glassy, unpredictable. |

Frames are named *Family 1* … *Family 16* (e.g. *Wavefold 7*), so any single frame can also be used as a static wave. **Wavetable Tour** and **Living Tables** in the [Sound Library](Sound-Library) show the families in action.

## Single waves

### Basic

The classic shapes. Sine is the standard FM starting point.

**Sine**, **Triangle**, **TriSaw**, **Saw**, **Square**, **Pulse 25**, **Pulse 12**

### Shaped

A sine bent, folded, clipped or skewed. Good under FM and for scanning.

**Half Sine**, **Rect Sine**, **Cubed Sine**, **Sine Ramp**, **Sine Fold**, **Sine Clip**, **Parabola**, **Half Saw**, **Lean Triangle**, **Bump**, **Sine Squash**, **Sine Skew**

### Additive

Sums of harmonics: drawbars, organ registrations, reed, strings, choir vowels, partial series.

**Octave Pair**, **Drawbars**, **Hollow**, **Bell Partials**, **Odd Soft**, **Organ 8+4**, **Organ Full**, **Reed**, **Strings**, **Choir Ah**, **Choir Oo**, **Square Partials**, **Prime Partials**, **Even Partials**

### Digital

Stepped, formant and sync-like shapes for an early-digital edge.

**Formant**, **Sync Sweep**, **Stairs**, **Stairs 8**, **Step Saw**, **Pulse Train**, **Sync 2.5**, **Grain**

### Analog

Softened and stacked versions of analog shapes, plus narrow pulses.

**Twin Saw**, **Soft Square**, **Soft Saw**, **Pulse 40**, **Pulse 5**, **Saw Stack**, **Exp Ramp**

### FM

Pre-computed FM spectra, useful as rich carriers without extra operators.

**FM Bright**, **FM Hollow**

## User waves

Use **Load WAV…** on the Oscillators page:

- A **single-cycle** WAV/AIFF/FLAC (up to 8192 samples, resampled to 2048) fills one User slot.
- A **wavetable file** of 2048-sample frames fills consecutive User slots (up to 8 frames, evenly picked) and sets *Scan Range* so the oscillator sweeps them.

User waves are band-limited like the built-in ones and are saved in the DAW session and in user presets. **Init** and factory presets clear them.

## Vintage Digital and Bit Depth

On the [Voice page](Voice-and-Performance#character), **Vintage Digital** reads raw (aliasing) tables without interpolation, and **Bit Depth** (4–24 bits) quantises the oscillator sum before the filters. Together they give an early-digital-synth character (hear **Retro Bells**, **Stepped Arp** and **Glitch Bits**).
