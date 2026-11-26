# Filters and VCA

After the oscillators, each voice passes through a **digital multimode filter**, then a **modelled analog 4-pole low-pass ladder**, then the **VCA**. All three are on the **Filters / VCA** page, with the envelopes that drive them (Env 1 → digital filter, Env 2 → analog filter, Env 3 → VCA) shown and editable below: drag the handles on each graph or turn its Delay–Release knobs. Curves, loops and triggers are on the [[Envelopes]] page. See [[Signal Flow|Signal-Flow]] for where they sit.

![Filters / VCA page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/filters.png)

```
carriers × OSCs Level → [Bit Depth] → Digital Filter → Output Level → Analog Filter → VCA → pan → effects
```

FM gets its brightness from the modulators, so many FM patches leave both filters open (Init does). Use the filters for subtractive-style sounds, to tame a bright patch, or for vowel and gate effects.

## Digital filter

Hard-wired to **Env 1** and **LFO 1**.

| Control | Range | Notes |
|---|---|---|
| **Type** | 18 types | See below |
| **Cutoff** | 0–128 | For *Vowel*, Cutoff moves through the five vowels instead |
| **Resonance** | 0–128 | For *Vowel*, more resonance = narrower formants |
| **Morph** | 0–128 | SVF types: crossfades LP → BP/Notch → HP. *Vowel*: shifts the formants down or up by up to an octave. |
| **Drive** | 0–128 | Saturation. **Drive Post** puts it after the filter instead of before (non-morph types). |
| **Env 1 Amount** | −64…+64 | How far Env 1 moves the cutoff |
| **Velocity > Env** | −64…+64 | Velocity scales the Env 1 amount |
| **Poly Aftertouch** | −64…+64 | Pressure moves the cutoff |
| **Keytrack** | −200…+200% | Cutoff follows the keyboard (centred on C2) |
| **LFO 1 Amount** | −64…+64 | Cutoff wobble from LFO 1 |
| **Output Level** | 0–128 (64 = unity) | Gain into the analog filter |
| **Vowel Order** | 8 orders | The sequence the Vowel type walks through: A-E-I-O-U, U-O-I-E-A, A-O-U-E-I, I-E-A-O-U, O-A-U-I-E, E-I-U-O-A, U-A-E-O-I, A-I-O-E-U |

### Filter types

| Group | Types | Character |
|---|---|---|
| State-variable | **SVF LP-BP-HP**, **SVF LP-Notch-HP** | Morphable; clean and flexible |
| High-pass | **HP Diode**, **HP Modular**, **HP 12** | Thin out the low end; resonant sweeps |
| Band-pass | **BP Modular**, **BP 12** | Nasal, telephone, muted horn (**Muted Horn**, **Wind**) |
| Low-pass ladders | **LP Ladder 12**, **LP Ladder 24** | Classic ladder, 2- or 4-pole |
| Low-pass fat | **LP Fat 12**, **LP Fat 24** | Thicker, heavier ladder |
| Low-pass other | **LP Diode**, **LP Modular**, **LP 12**, **LP 1-Pole**, **LP 8-Pole** | From very gentle (1-pole) to very steep (8-pole) |
| Low-pass gate | **LP Gate** | Cutoff also controls level, so closing it both darkens *and* quietens, like a vactrol gate. Great for plucks and percussion (**Fixed Point Kit**). |
| Formant | **Vowel** | Three formant filters that talk; sweep Cutoff with an LFO or the wheel (**Vowel Choir**, **Vowel Lead**) |

## Analog filter

A modelled 4-pole (24 dB/oct) low-pass ladder. Hard-wired to **Env 2** and **LFO 2**.

| Control | Range | Notes |
|---|---|---|
| **Pre-Drive** | 0–128 | Drives the ladder input for warmth and grit |
| **Cutoff** | 0–128 | |
| **Resonance** | 0–128 | |
| **Env 2 Amount** | −64…+64 | |
| **Velocity > Env** | −64…+64 | |
| **Poly Aftertouch** | −64…+64 | |
| **Keytrack** | −200…+200% | Defaults to 100%, so the tone stays even across the keyboard |
| **LFO 2 Amount** | −64…+64 | |

### Using both filters

- **Leave one open.** Most patches use one filter and leave the other at full cutoff.
- **Series shaping.** Use the digital filter as a high-pass or band-pass and the analog ladder as the low-pass: together they make a band-pass with two independent envelopes.
- **Character.** A clean digital type with the ladder slightly closed and some Pre-Drive gives a warm, "analog" top.

## VCA

The VCA is the voice's loudness. **Env 3** is hard-wired to it; the Envelopes page labels it *Env 3 (VCA)*.

| Control | Notes |
|---|---|
| **LFO 3 Amount** | Tremolo from LFO 3 (bipolar) |
| **Velocity > Env** | How much velocity scales the VCA envelope (default about halfway) |
| **Poly Aftertouch** | Pressure adds level |
| **Initial Level** | A constant level added to the envelope: the note keeps sounding, for drones and organ-like hold |
| **Snap** | Off: a ~1.5 ms "analog" smoothing on the VCA. On: instant response, for clicky attacks and hard gating |
| **VCA Level** | Pre-effects level |

## Gain staging

| Control | Where | What it scales |
|---|---|---|
| **OSCs Level** | VCA section | The carrier sum going into the digital filter (default 75%). Lower it if many carriers overload the filter; raise it to push Drive. |
| **Digital filter Output Level** | Digital filter | Into the analog filter (64 = unity) |
| **VCA Level** | VCA | Into the effects |
| **Patch Level** | VCA | The final output (64 = unity) |

Factory presets sit around **−18 to −24 dB RMS**. Match that with *Patch Level* so your patches sit level with them.

## Recipes

- **Classic filter sweep:** Analog filter Cutoff 30, Resonance 60, Env 2 Amount +40; Env 2 Attack 0, Decay 400 ms, Sustain 20%.
- **Acid:** LP Ladder 24 or the analog ladder, high resonance, short Env decay, mono legato glide (**Acid Line**).
- **Wah on the wheel:** route *Mod Wheel* → *D.Filter Cutoff* with a band-pass or Vowel type.
- **Pluck through a gate:** LP Gate, Cutoff low, Env 1 Amount high, Env 1 short decay, VCA Snap on.
