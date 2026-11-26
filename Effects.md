# Effects

The effects process the mixed stereo output of all voices, in this fixed order (the **Effects** page numbers them):

```
① Pre-FX insert  →  ② Delay  →  ③ Reverb  →  ④ Post-FX insert  →  Patch Level
```

![Effects page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/effects.png)

The page lays the four stages out left to right in that order, above an output scope. While the Delay or Reverb is switched off, its other controls are greyed out.

Where you put an insert matters. A chorus in **slot 1** is then delayed and reverberated (a classic keys sound). In **slot 4** it also colours the echoes and the reverb tail. A compressor or distortion in slot 1 shapes the dry synth; in slot 4 it squashes or drives the whole wet mix.

## Insert slots (Pre-FX and Post-FX)

Each insert slot holds one of: **Bypass, Chorus, Flanger, Rotary, Phaser, Lo-Fi, Tremolo, EQ, Compressor, Distort**. Only the selected type's controls are shown.

| Type | Controls | Notes |
|---|---|---|
| **Chorus** | Rate (0.02–10 Hz), Depth, Offset (right-channel LFO phase, −180…+180°), Feedback, Stereo, Mix | |
| **Flanger** | Same as Chorus | Default has feedback for a jet sound |
| **Rotary** | Woofer speed, Horn speed (0.02–10 Hz), Low depth, High depth, Balance (low ↔ high), Mix | Rotating-speaker simulation; organ presets put rotor speed on the wheel |
| **Phaser** | Rate, Feedback (−1…+1), Depth, Low Freq (bottom of the sweep), Offset, Mix | |
| **Lo-Fi** | Cutoff (160 Hz–20 kHz), Resonance (Q 1–12), Filter (Thru, Low Pass, Radio, Telephone, High Pass), Output (−6…+36 dB), Sample Rate (2756–44100 Hz), Mix | Sample-rate reduction plus a character filter |
| **Tremolo** | Rate, Depth, Square, L/R Phase (auto-pan when offset), Pitch Mod (vibrato), Mix | |
| **EQ** | Low / Mid / High gain (−36…+24 dB), Low and High crossover, Mix | Three-band |
| **Compressor** | Sidechain (Off, Tempo Duck, Note Duck), Ratio (1–20), Threshold (−64…0 dB; the duck depth when side-chained), Attack (1–400 ms), Release (5–560 ms), Makeup (−12…+24 dB), Mix | *Tempo Duck* pumps in time with the host; *Note Duck* ducks on each new note |
| **Distort** | Drive, Tone (high cut ↔ low cut), Asymmetry, Curve (soft ↔ hard), Output (−36…+24 dB), Mix | |

### Modulating the inserts

Each slot exposes three mod destinations: **Param 1**, **Param 2** and **Dry/Wet**. What the params do depends on the type:

| Type | Param 1 | Param 2 |
|---|---|---|
| Chorus, Flanger, Phaser, Tremolo | Rate | Depth |
| Rotary | Woofer speed | Horn speed |
| Lo-Fi | Cutoff | Resonance |
| EQ | Low gain | High gain |
| Compressor | Ratio | Threshold |
| Distort | Drive | Tone |

## Delay

| Control | Notes |
|---|---|
| **On** | Enables the delay |
| **Type** | **Mono**, **Stereo**, **Ping-Pong**, **L-R-C** (left, right, centre taps), **Reverse** |
| **Time** | 1–3000 ms, or **BPM Sync** with a division (default 1/8 dotted) |
| **Feedback** | 0–100% |
| **Wet Tone** | −1 (low-pass) … +1 (high-pass) on the echoes |
| **Feedback Tone** | Dark … bright: how each repeat is coloured |
| **Mix** | Dry/wet |

## Reverb

| Control | Notes |
|---|---|
| **On** | Enables the reverb |
| **Type** | **Hall**, **Plate**, **Room**, **Cloud** (diffuse, very long) |
| **Pre-Delay** | 0.5–250 ms |
| **Time** | 0.12–90 s |
| **Freeze** | Holds the current tail indefinitely |
| **Tone** | Darker ↔ brighter |
| **Hi Damp / Lo Damp** | How fast highs / lows die away |
| **Mix** | Dry/wet |

## Starting points

| Sound | Pre-FX | Delay | Reverb | Post-FX |
|---|---|---|---|---|
| Electric piano | Chorus or Tremolo (auto-pan) | Stereo, 1/8D, low mix | Plate, 15–25% | — |
| Organ | Distort (light) | — | Room | Rotary |
| Pad | Chorus | Ping-Pong, 1/4, 20% | Hall or Cloud, 30–40% | EQ (trim lows) |
| Pluck | — | Ping-Pong 1/8D | Room or Plate | — |
| Lead | Distort | Stereo, 1/8 | Plate | Compressor |
| Lo-fi keys | — | — | Room | Lo-Fi (Radio) |
| Pumping chords | — | Stereo | Hall | Compressor, Tempo Duck |

Global FX bypass and per-type FX templates are not implemented yet.
