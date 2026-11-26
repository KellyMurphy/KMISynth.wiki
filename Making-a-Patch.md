# Making a Patch

KMISynth is an 8-oscillator FM / phase-modulation synth. Every sound is built from the same idea: some oscillators are **carriers** (you hear them) and some are **modulators** (they reshape a carrier's waveform instead of being heard). The **algorithm** decides which is which.

This walkthrough builds a simple electric-piano-style patch from scratch, then shows where to go from there. Keep [[Signal Flow|Signal-Flow]] open in another tab if you want the big picture.

## 1. Start from a blank patch

Click **Init** in the header. You get:

- one sine on **Osc 1** at full level;
- every filter open;
- the **Eight Carriers** algorithm, where all eight oscillators are carriers and nothing modulates anything.

That's also why an oscillator's **Mode** does nothing in Init: Mode only matters for a modulator. The Oscillators page says so in the section title.

## 2. Choose an algorithm

Open the **Algorithm** page and pick **One Pair** from *Preset Algorithm*. The diagram shows `2 > 1`: Osc 2 modulates Osc 1, and Osc 1 is the carrier.

| Algorithm | Use it for |
|---|---|
| One Pair | The simplest FM voice: one modulator on one carrier, six spare carriers for layers |
| Two Pairs, Four Free / Four Pairs | Two (or four) independent FM voices layered, e.g. a body and a bright attack |
| Stack Three, Five Free / Tall Tower | Modulators feeding modulators: brighter, more complex and harsher spectra |
| Many Into One | Several modulators on one carrier, each with its own ratio and envelope |
| Eight Carriers | Additive / layered sounds with no FM at all (drawbar organs, wavetable layers) |

You can also click cells in the 8×8 matrix to wire your own; the patch switches to **Custom**. All 148 are listed in [[Algorithms]].

## 3. Set up the carrier

Open **Oscillators › Osc 1**. The section title confirms it is a carrier.

- **Waveform:** the base tone. Sine is the classic FM starting point; any of the 322 [[tables|Waveforms]] works (Saw, Reed, Choir, Bell Partials, or a frame of one of the wavetable families…).
- **Initial Level:** how loud the carrier is. Leave it near 128 for now.
- **Wave Scan / Scan Range:** set Scan Range to, say, 4 and turn Wave Scan. The oscillator crossfades from the selected wave through the next four in the Waveform menu. Route an LFO or envelope to it (right-click › **Modulate with…**) and the timbre moves on its own. The picture beside the knobs shows what is playing.
  For a smooth morph, pick **frame 1** of a family under **Wavetables** in the menu (Pulse Width, Vowel Morph, FM Index…) and set Scan Range to **15**: Wave Scan then sweeps the whole family.
- **Load WAV…:** load your own single-cycle WAV, or a wavetable WAV of 2048-sample frames (it fills several User slots and sets Scan Range to sweep them).

## 4. Add a modulator

Select **Osc 2**. The title now reads *modulates Osc 1 using Mode*.

- **Initial Level** on a modulator is the *modulation depth*. Raise it slowly from 0: the sine turns brighter and buzzier.
- **Pitch Mode › Ratio**, then **Ratio:** whole numbers (1, 2, 3, 4…) give harmonic, instrument-like tones. Ratios like 3.5 or 7.13 give bells and metal. For an electric piano, try 1 for a soft body or 14 for a glassy tine.
- **Mode** sets *how* Osc 2 acts on Osc 1:
  - **Phase Mod** and **Freq Mod**: classic FM brightness.
  - **Hard Sync**: Osc 1's cycle restarts at Osc 2's rate, the tearing "sync sweep". Use a Saw carrier.
  - **PW Mod**, **PD Square**, **PD Saw**, **PD Saw-Pulse**: phase distortion, which bends the carrier's shape into pulse, saw or resonant-sounding forms.
- **Feedback:** the oscillator modulates itself, adding grit or noise at high settings.

## 5. Shape it over time

Real instruments get darker as they fade. Give the modulator its own envelope:

- On **Osc 2**, raise **Env Level** (for example 40) and set **Initial Level** lower (for example 10).
- In **Oscillator 2 Envelope** to the right, set **Attack** 0, **Decay** about 800 ms and **Sustain** 0. Each note now starts bright and mellows as the modulation dies away.
- **Velocity** on the oscillator (and **Vel › Env** on the envelope) makes harder playing brighter, which is essential for keys and plucks.

The overall volume shape is the **VCA** envelope, **Env 3** on the **Envelopes** page (labelled *Env 3 (VCA)*):

| Sound | Attack | Decay | Sustain | Release |
|---|---|---|---|---|
| Piano-like | 0 | 3000 ms | 0 | 400 ms |
| Pad | 800 ms | — | top | 2000 ms |

See [[Envelopes]] for loops, curves and triggers.

## 6. Filter (optional)

FM gets its brightness from the modulators, so many FM patches leave the filters open. For subtractive-style sounds (or to tame a bright patch), use the **Filters / VCA** page:

- **Digital Filter** (driven by Env 1 and LFO 1): many types, including ladder, SVF morph and Vowel.
- **Analog Filter** (Env 2, LFO 2): a warm ladder with Pre-Drive.
- Lower **Cutoff**, add **Resonance**, then raise **Env 1 Amount** or **Env 2 Amount** for a filter sweep on every note.

See [[Filters and VCA|Filters-and-VCA]].

## 7. Add movement

- **LFOs page:** set a rate (or BPM sync) and shape. LFO 1, 2 and 3 have dedicated depth knobs on the digital filter, analog filter and VCA (*LFO 1/2/3 Amount*).
- **Anything else:** right-click any knob and choose **Modulate with…** to route an LFO, envelope, velocity, mod wheel, aftertouch and so on to it. The route appears on the **Mod Matrix** page, and the knob gets an orange ring showing how far the modulation reaches. Classic example: a slow LFO on a modulator's level for a gently shifting timbre.
- **Voice page:** vibrato (mod wheel), glide, mono/unison, Osc Stereo, the Panner and the arpeggiator.

See [[LFOs]], [[Modulation]] and [[Voice and Performance|Voice-and-Performance]].

## 8. Effects

On the **Effects** page the signal runs **1 Pre-FX insert › 2 Delay › 3 Reverb › 4 Post-FX insert**. The inserts can each hold a chorus, flanger, phaser, rotary, lo-fi, tremolo, EQ, compressor or distortion. A chorus in slot 1 is then delayed and reverberated; in slot 4 it also colours the reverb tail.

A typical keys patch: chorus in slot 1, a little delay, a plate or hall reverb at 15–25% mix. See [[Effects]].

## 9. Macros and level

- **Macros page:** each of the 8 macros drives up to 8 destinations, each with its own depth. Give a patch two or three useful ones (Brightness, Attack, Space) so it can be tweaked from the Home page or automated in the DAW.
- **Patch Level** (Filters / VCA › VCA) sets the overall volume. Factory presets sit around −18 to −24 dB RMS; match that so your patches sit alongside them.

## 10. Save it

Click **Save…** and give it a name. User presets live in `Documents\KMISynth\Presets` (subfolders are fine) and appear under **User** in the preset browser. If the patch has no author, description or tags yet, KMISynth asks for them first: fill them in so you (and anyone you share it with) can find it later. Change them any time with **About…** in the header. See [[Presets and Randomiser|Presets-and-Randomiser#about-patch]].

## Stuck for ideas?

Click **Random** in the header. With Amount around 20–30% it makes variations of the current sound; at 100% it builds a new patch. Untick the parts you like (for example Envelopes and Effects) so they stay as they are, and use **Undo** to step back. Save anything worth keeping.

## Learning from the factory presets

Each factory preset shows one technique (see the [[Sound Library|Sound-Library]]). Load one, then step through its Algorithm and Oscillators pages: the section titles show which oscillators modulate which, and the orange rings show what is being modulated. Good ones to study:

| Preset | Technique | Listen |
|---|---|---|
| **Velvet Tines** | Two-pair electric piano | [▶](https://kellymurphy.github.io/KMISynth/sounds.html#01-velvet-tines) |
| **Glass Carillon** | Inharmonic bell ratios | [▶](https://kellymurphy.github.io/KMISynth/sounds.html#02-glass-carillon) |
| **Sync Sweeper** | Hard Sync | [▶](https://kellymurphy.github.io/KMISynth/sounds.html#06-sync-sweeper) |
| **Phase Brass** | Phase distortion | [▶](https://kellymurphy.github.io/KMISynth/sounds.html#08-phase-brass) |
| **Wave Scanner** | Layered wavetables | [▶](https://kellymurphy.github.io/KMISynth/sounds.html#35-wave-scanner) |
| **Grand Tour** | Everything at once | [▶](https://kellymurphy.github.io/KMISynth/sounds.html#22-grand-tour) |

Next: [[Patch Recipes|Patch-Recipes]] has step-by-step starting points for basses, pads, bells, organs, leads and rhythmic patches.
