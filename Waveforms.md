# Waveforms

Every oscillator reads one of **50 original band-limited wavetables** (mip-mapped per octave, so high notes don't alias) or one of **8 User slots** you fill with your own WAV files. The Waveform menu lists them under group headings, each with a small picture of its shape.

> The **menu order** matters for [[Wave Scan|Oscillators#wave-scan]]: scanning goes from the selected wave through the next *Scan Range* waves in menu order.

## Basic

The classic shapes. Sine is the standard FM starting point.

**Sine**, **Triangle**, **TriSaw**, **Saw**, **Square**, **Pulse 25**, **Pulse 12**

## Analog

Softened and stacked versions of analog shapes, plus narrow pulses.

**Twin Saw**, **Soft Square**, **Soft Saw**, **Pulse 40**, **Pulse 5**, **Saw Stack**, **Exp Ramp**

## Additive

Sums of harmonics: drawbars, organ registrations, reed, strings, choir vowels, partial series.

**Octave Pair**, **Drawbars**, **Hollow**, **Bell Partials**, **Odd Soft**, **Organ 8+4**, **Organ Full**, **Reed**, **Strings**, **Choir Ah**, **Choir Oo**, **Square Partials**, **Prime Partials**, **Even Partials**

## Shaped

A sine bent, folded, clipped or skewed. Good under FM and for scanning.

**Half Sine**, **Rect Sine**, **Cubed Sine**, **Sine Ramp**, **Sine Fold**, **Sine Clip**, **Parabola**, **Half Saw**, **Lean Triangle**, **Bump**, **Sine Squash**, **Sine Skew**

## Digital

Stepped, formant and sync-like shapes for an early-digital edge.

**Formant**, **Sync Sweep**, **Stairs**, **Stairs 8**, **Step Saw**, **Pulse Train**, **Sync 2.5**, **Grain**

## FM

Pre-computed FM spectra, useful as rich carriers without extra operators.

**FM Bright**, **FM Hollow**

## User waves

Use **Load WAV…** on the Oscillators page:

- A **single-cycle** WAV/AIFF/FLAC (up to 8192 samples, resampled to 2048) fills one User slot.
- A **wavetable file** of 2048-sample frames fills consecutive User slots (up to 8 frames, evenly picked) and sets *Scan Range* so the oscillator sweeps them.

User waves are band-limited like the built-in ones and are saved in the DAW session and in user presets. **Init** and factory presets clear them.

## Vintage Digital and Bit Depth

On the [[Voice page|Voice-and-Performance#character]], **Vintage Digital** reads raw (aliasing) tables without interpolation, and **Bit Depth** (4–24 bits) quantises the oscillator sum before the filters. Together they give an early-digital-synth character (hear **Retro Bells**, **Stepped Arp** and **Glitch Bits**).
