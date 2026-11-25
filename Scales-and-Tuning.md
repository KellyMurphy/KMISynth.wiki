# Scales and Tuning

The **Scales** page sets a musical scale (for Key Lock and glissando) and a tuning (the actual pitch of each key).

![Scales page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/scales.png)

The page shows one octave from the root: which notes are in the scale and each key's offset in cents.

## Scale and root

Pick a **Root** (C … B) and a **Scale**. There are 44 named scales plus **Custom**:

| Family | Scales |
|---|---|
| Basic | Chromatic, Major (Ionian), Natural Minor (Aeolian), Harmonic Minor, Melodic Minor |
| Church modes | Dorian, Phrygian, Lydian, Mixolydian, Locrian |
| Pentatonic & blues | Major Pentatonic, Minor Pentatonic, Blues, Major Blues, Suspended Pentatonic |
| Symmetric | Whole Tone, Diminished (Whole-Half), Diminished (Half-Whole), Augmented, Tritone |
| Major/minor variants | Harmonic Major, Double Harmonic, Hungarian Minor, Hungarian Major, Neapolitan Minor, Neapolitan Major |
| Dominant & altered | Phrygian Dominant, Lydian Dominant, Lydian Augmented, Altered (Super Locrian), Dorian #4 |
| Exotic | Persian, Enigmatic, Prometheus |
| Japanese & Indonesian | Hirajoshi, In Sen, Iwato, Kumoi, Pelog |
| Bebop | Bebop Dominant, Bebop Major |
| Chords | Major Triad, Minor Triad, Fifths |
| — | **Custom**: tick any of the 12 notes above the root |

## Key Lock

| Key Lock | What happens |
|---|---|
| **Off** | Keys play normally; the scale only affects glissando |
| **Nearest** | Keys snap to the closest scale note (ties go down) |
| **White Keys** | The white keys play the scale's degrees in order, with middle C = the root. Black keys are silent. Lets you play any scale without knowing it. |

**Glissando** (Voice page) steps through the scale's notes.

## Tunings

All built-in tunings are applied relative to the scale's root (the root keeps its equal-tempered pitch):

- **Equal** (12-TET, default)
- **Just (5-limit)**
- **Pythagorean**
- **Quarter-Comma Meantone**
- **Werckmeister III**
- **Kirnberger III**
- **Vallotti**
- **Scala File**

Historical temperaments make some keys sweeter and others rougher. Try a slow chord pad in Just or Meantone on C, then play the same chord in F♯.

## Scala files

Choose **Scala File** and load a `.scl` scale:

- any number of notes per period, in cents or ratios;
- an optional `.kbm` keyboard mapping (a `.kbm` with the same name as the `.scl` is picked up automatically);
- without a mapping, degree 0 sits on middle C at its equal-tempered pitch;
- keys the mapping leaves out are silent.

The tuning data is saved with the patch, so the preset works on another machine without the files.
