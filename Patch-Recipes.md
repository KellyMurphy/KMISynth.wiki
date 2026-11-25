# Patch Recipes

Each recipe starts from **Init** and lists only what you change. Values are starting points: tweak by ear, then save. The **Compare with** preset shows a finished version of the same idea.

Notation: *Osc 2: Ratio 14, Level 30* means set Osc 2's Pitch Mode to Ratio, Ratio to 14 and Initial Level to 30.

---

## FM electric piano

**Compare with:** Velvet Tines, Mellow Tines

1. **Algorithm:** Two Pairs, Four Free (`2>1`, `4>3`; carriers 1 and 3).
2. **Osc 1 (body carrier):** Sine, Level 110.
3. **Osc 2 (body modulator):** Ratio 1, Level 10, Env Level 35, Velocity +30. Envelope: A 0, D 1200 ms, S 0.
4. **Osc 3 (tine carrier):** Sine, Ratio 1, Level 60.
5. **Osc 4 (tine modulator):** Ratio 14, Level 0, Env Level 45, Velocity +40. Envelope: A 0, D 150 ms, S 0.
6. **Env 3 (VCA):** A 0, D 3000 ms, S 0, R 400 ms.
7. **Effects:** Pre-FX Tremolo with L/R phase (auto-pan) or Chorus; Reverb Plate 20%.
8. **Macro 1 "Bark":** Osc 2 Level +0.3, Osc 4 Level +0.3.

## Bell / carillon

**Compare with:** Glass Carillon, Tubular Hall

1. **Algorithm:** Bell Tree.
2. **Carriers (1, 2, 4, 5):** Sine. Give each its own long decay: 6 s, 4 s, 3 s, 2 s (so partials die at different rates).
3. **Modulators (3, 6, 7, 8):** non-integer ratios such as **3.5**, **1.41**, **7.13**, **2.76**. Levels 20–50 with a fast-decaying Env Level so the strike is brightest.
4. **Keyscale** the brightest modulator: breakpoint C5, High Depth 60%.
5. **Env 3:** A 0, D 8000 ms, S 0, R 3000 ms. **Reverb:** Hall 30%.

## Drawbar organ

**Compare with:** Drawbar Chapel, Jazz Drawbars

1. **Algorithm:** Eight Carriers.
2. **Osc 1–4:** Sine in **Semitone** mode at −12 (16′), 0 (8′), +12 (4′), +19 (2 ⅔′). Set the levels like drawbars (e.g. 120, 120, 80, 60).
3. **Key click:** Osc 5, Frequency mode ~3 kHz, short envelope (D 15 ms, S 0), Level 20.
4. **Env 3:** A 2 ms, S 100%, R 30 ms. VCA **Snap** on.
5. **Effects:** Pre-FX Distort (light drive); Post-FX **Rotary**. Route **Mod Wheel → Post-FX Param 1** and **Param 2** (woofer and horn speed) for slow/fast.

## Sub / FM bass

**Compare with:** Rubber Floor, Sub Thump, FM Pluck Bass

1. **Voice:** Mono, Glide on, Legato on, Glide Time short.
2. **Algorithm:** Stack Three, Five Free (`3>2>1`).
3. **Osc 1:** Sine. **Osc 2:** Ratio 1, Level 30, Env Level 40 with D 300 ms, S 20%. **Osc 3:** Ratio 2, Level 15, Feedback 30.
4. **Osc 4 (sub):** Sine, Semitone −12, Level 80 (it's a free carrier).
5. **Analog filter:** Cutoff 60, Resonance 30, Env 2 Amount +25, Env 2 D 250 ms S 0.
6. **Env 3:** A 0, D 600 ms, S 70%, R 80 ms.

## Acid line

**Compare with:** Acid Line

1. **Voice:** Mono, Glide + Legato.
2. **Osc 1:** Saw. Algorithm: Eight Carriers (nothing else needed).
3. **Digital filter:** LP Ladder 24, Cutoff 30, Resonance 100, Env 1 Amount +45, Velocity > Env +30. **Env 1:** A 0, D 180 ms, S 0.
4. **Env 3:** A 0, S 100%, R 40 ms.
5. **Post-FX:** Distort, Drive 30%. Delay: Stereo, 1/8D, 20%.
6. **Macro 1:** D.Filter Cutoff +0.5. **Macro 2:** D.Filter Env 1 Amt +0.4.

## Hard-sync lead

**Compare with:** Sync Sweeper

1. **Voice:** Mono, Glide.
2. **Algorithm:** One Pair. **Osc 1:** Saw, Level 110.
3. **Osc 2:** Mode **Hard Sync**, Ratio 1, Level 20, Env Level 50; envelope A 0, D 500 ms, S 30%.
4. **Mod matrix:** Mod Wheel → Osc 2 Level +0.6; LFO 4 (Triangle, 0.3 Hz) → Osc 2 Level +0.15.
5. **Delayed vibrato:** LFO 5, Sine 5 Hz, Poly, Delay 400 ms, Fade 600 ms → All Osc Pitch at a small depth (the mod wheel is busy with the sync).
6. **Effects:** Delay Stereo 1/8, Reverb Plate.

## Phase-distortion brass

**Compare with:** Phase Brass, Horn Section

1. **Voice:** Unison Poly, Density 6, Unison Detune 20%.
2. **Algorithm:** One Pair. **Osc 1:** Sine. **Osc 2:** Mode **PD Saw**, Ratio 1, Level 15, Env Level 60. Envelope: A 80 ms, D 600 ms, S 50%.
3. **Analog filter:** Cutoff 70, Env 2 Amount +20, Env 2 A 120 ms.
4. **Env 3:** A 40 ms, S 100%, R 250 ms.
5. **LFO 1:** Sine 5.5 Hz, Delay 400 ms, Fade 500 ms → route **LFO 1 → All Osc Pitch** at a small depth for delayed vibrato.

## Evolving wavetable pad

**Compare with:** Wave Scanner, Glass Horizon, Tide Scan

1. **Algorithm:** Eight Carriers.
2. **Osc 1:** Odd Soft, Scan Range 6. **Osc 2:** Choir Ah, Scan Range 3, Semitone +12, Level 70.
3. **LFO 4:** Triangle, Free, 0.07 Hz → **Osc 1 Scan** +0.8. **LFO 5:** Sine, Free, 0.11 Hz → **Osc 2 Scan** +0.8.
4. **Env 3:** A 900 ms, S 100%, R 2500 ms. Envelope **Slow** mode if you want longer.
5. **Voice:** Analog Feel 20, Random Phase on.
6. **Effects:** Pre-FX Chorus; Delay Ping-Pong 1/4 20%; Reverb Cloud 35%.

## Morphing pad

**Compare with:** Slow Tide, Morph Bells

1. **Algorithm Mode:** Morph. Slots: **Eight Carriers**, **Four Pairs**, **Tall Tower**, **Bell Tree**.
2. Set up all 8 oscillators (Sine, a mix of ratios 1, 2, 3, 0.5, 1.5) with modest levels.
3. **LFO 4:** Triangle, Free, 0.05 Hz → **Algorithm Morph** +0.8.
4. **Env 3:** long attack and release. Reverb Hall 35%.

## Trance gate / rhythmic chords

**Compare with:** Trance Gate, Gated Pulse

Option A (LFO gate): **LFO 3** Square, BPM Sync 1/16, Trig **Single**; **LFO 3 Amount** (VCA) +64.

Option B (retriggered envelope): **Env 3** triggers *Note On* + *LFO 4 Cycle*; **LFO 4** BPM Sync 1/16, Single. Env 3: A 1 ms, D 110 ms, S 0, R 60 ms. Add ping-pong delay at 1/8D.

## Percussion kit

**Compare with:** Fixed Point Kit

1. **Algorithm:** One Pair (plus free carriers).
2. **Kick:** Osc 1 Sine; Env 4 (D 60 ms, S 0) → All Osc Pitch for a pitch drop; Osc 2 in **Frequency** mode (fixed pitch) for a click.
3. **Noise:** an oscillator with high Feedback and **Direct Out** on.
4. **Digital filter:** **LP Gate**, Env 1 short. VCA Snap on; envelopes **Freerun** so short hits always finish.

## Random-per-note ensemble

**Compare with:** Random Garden, Strata Strings

- **Random per Note** → Osc 1 Fine (±10 ct), Voice Pan, Env 3 Decay, All Osc Scan.
- Or **Voice Mod** (Voice page): give each of the 16 voices its own value and route *Voice Mod* → Osc Fine and Pan for a repeatable ensemble.

---

When a recipe works, give it a couple of macros and **Save** it. See [[Presets and Randomiser|Presets-and-Randomiser]].
