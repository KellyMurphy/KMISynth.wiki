# Arpeggiator

The arpeggiator is on the **Voice** page (there's also an **Arp** switch on the Home page). Hold a chord and it plays the notes one after another, locked to the host tempo.

## Quick start

1. Load **Rising Plucks** (or any preset), turn **Arp** on.
2. Hold a chord. Change **Mode** and **Octaves** while it plays.
3. Turn on **Latch** to keep it running after you let go; a new chord replaces the latched one.

## Modes

| Mode | Plays |
|---|---|
| **Up** | Low to high |
| **Down** | High to low |
| **Up/Down** | Up then down, without repeating the ends (1 2 3 2) |
| **Down/Up** | Down then up |
| **Up&Down** | Up then down, repeating both ends (1 2 3 3 2 1) |
| **As Played** | In the order you pressed the keys |
| **Random** | Random notes, no immediate repeats |
| **Random Once** | A shuffle that repeats until the chord changes |
| **Chord** | The whole chord on every step (**Chord Stabs**) |
| **Phrase** | One of **64 original phrases** over the held chord: chord tones, octave jumps, rests, ties, accents and chords within the phrase. Pick it with **Phrase**. |

## Octaves

**Octaves** (1–6) sets the range; **Octave Mode** sets how it is walked:

| Octave Mode | Behaviour |
|---|---|
| **Follow** | The mode walks the whole range as one set of notes |
| **Up** / **Down** / **Up/Down** | Play the one-octave pattern, then move up / down / up and down an octave |
| **Alt** | Each note through its octaves before moving on |
| **Alt 2** | The octave changes every step |
| **Random** | A random octave per step |

## Rhythm

| Control | Range | Notes |
|---|---|---|
| **Rate** | 1/64T … 48 bars | Tempo division per step |
| **Gate** | 5–150% | Note length; over 100% notes overlap the next step (legato) |
| **Swing** | 50–75% | Even steps lengthen, odd ones shorten |
| **Length** | Pattern, 1–32 | Restart the pattern after this many steps |
| **Step Offset** | 0–31 | Start further into the pattern |
| **Ratchet** | 0–100% | Chance of repeating a step ×2, ×4 or ×8 inside its length |
| **Chance** | 0–100% | Chance that a step plays at all |
| **Velocity** | As Played, 1–127 | Fixed or played velocity |

## Behaviour

- **Timing:** steps are sample accurate. While the host plays, they lock to its bar grid; a key pressed just after a grid line still catches that step. Otherwise the arp runs free from the first key.
- **Sustain pedal** holds keys.
- **Switching on/off** while holding keys hands them over cleanly.
- **MIDI Out** sends the arp's notes to the host, to record them or play other instruments.

## Presets to study

**Pulse Lattice** (Up/Down, two octaves, swung 16ths), **Glass Stairs** (Random, three octaves), **Rising Plucks**, **Falling Bells** (triplet 8ths), **Chord Stabs**, **Played Order** (swung), **Octave Bass**, **Swing Keys** and **Tempo Machine** (arp + step-LFO filter + synced delay). Listen in the [[Sound Library|Sound-Library#arp]].
