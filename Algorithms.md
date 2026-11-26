# Algorithms

An **algorithm** decides how the eight oscillators of a voice are wired: which ones are **carriers** (you hear them) and which are **modulators** (they reshape another oscillator instead of being heard). Read [[Signal Flow|Signal-Flow]] and [[Oscillators]] first if these words are new.

![Algorithm page](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/algorithm.png)

## Algorithm modes

| Mode | What it does |
|---|---|
| **Single** | Use one of the 148 preset algorithms below (*Preset Algorithm*). |
| **Morph** | Crossfade between up to 8 *morph slots*, each holding a preset algorithm, *Silence* or *Off*. **Morph Position** picks where you are, from 1.00 to the number of enabled slots (the knob's range follows the slots you turn on); connection weights blend smoothly between neighbouring slots. The Morph knob and slots are greyed out unless Mode is Morph, and *Preset Algorithm* is greyed out unless Mode is Single. *Algorithm Morph* is a mod destination, so an LFO, envelope, macro or the mod wheel can sweep it (see **Slow Tide** and **Morph Bells** in the [Sound Library](Sound-Library)). |
| **Custom** | Wire your own in the 8×8 matrix. Clicking any matrix cell switches the patch to Custom. |

## Reading the notation

- `2>1` means *Osc 2 modulates Osc 1*.
- **Carriers** are the oscillators that reach the audio path.
- An oscillator that is neither a carrier nor a modulator is idle in that algorithm, unless you switch on its **Direct Out** (Osc 2–8), which adds it to the output on top of the algorithm.
- Oscillators are evaluated 8 → 1. A modulator with a **higher** number is read from the current sample. A modulator with a **lower** number (a back edge, e.g. `1>8` in *Ring of Eight*) is read from the previous sample, which forms a feedback loop.

## Choosing one

| If you want… | Try |
|---|---|
| The simplest FM voice | One Pair |
| Two or four independent FM voices layered (body + attack) | Two Pairs, Four Free · Four Pairs |
| Brighter, more complex, harsher spectra | Stack Three, Five Free · Stack Four · Tall Tower |
| Several modulators on one carrier, each with its own ratio and envelope | Many Into One · Comb |
| Electric pianos | Keys · Two Pairs, Four Free |
| Bells and metal | Bell Tree · Bright Bell · Twin Bells |
| Brass | Horns |
| Additive / drawbar organs, layered wavetables (no FM at all) | Eight Carriers |
| Organ with a little FM shimmer | Organ Plus Mod |
| One modulator shared by many carriers (chorus-like sidebands) | Fan Out · Shared Bus · Sideband Trio |
| Feedback loops and chaos | Ring of Three · Ring of Four · Ring of Eight · Mutual Pairs · Reverse Tower |

## All 148 preset algorithms

| # | Name | Connections | Carriers | Notes |
|---:|---|---|---|---|
| 1 | **Eight Carriers** | — | 1, 2, 3, 4, 5, 6, 7, 8 | no modulation |
| 2 | **One Pair** | `2>1` | 1, 3, 4, 5, 6, 7, 8 |  |
| 3 | **Four Pairs** | `2>1` `4>3` `6>5` `8>7` | 1, 3, 5, 7 |  |
| 4 | **Two Towers** | `4>3` `3>2` `2>1` `8>7` `7>6` `6>5` | 1, 5 |  |
| 5 | **Tall Tower** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1 |  |
| 6 | **Six Stack Plus Two** | `6>5` `5>4` `4>3` `3>2` `2>1` | 1, 7, 8 |  |
| 7 | **Three Voices** | `3>2` `2>1` `6>5` `5>4` `8>7` | 1, 4, 7 |  |
| 8 | **Many Into One** | `2>1` `3>1` `4>1` `5>1` `6>1` `7>1` `8>1` | 1 |  |
| 9 | **Fan Out** | `8>1` `8>2` `8>3` `8>4` `8>5` `8>6` `8>7` | 1, 2, 3, 4, 5, 6, 7 |  |
| 10 | **Twin Forks** | `3>2` `4>2` `2>1` `7>6` `8>6` `6>5` | 1, 5 |  |
| 11 | **Keys** | `2>1` `5>4` `4>3` `6>3` `8>7` | 1, 3, 7 |  |
| 12 | **Bell Tree** | `3>1` `3>2` `6>4` `6>5` `8>7` `7>1` | 1, 2, 4, 5 |  |
| 13 | **Horns** | `3>2` `2>1` `4>1` `5>1` `8>7` `7>6` | 1, 6 |  |
| 14 | **Double Diamond** | `4>2` `4>3` `2>1` `3>1` `8>6` `8>7` `6>5` `7>5` | 1, 5 |  |
| 15 | **Comb** | `2>1` `3>1` `4>3` `5>1` `6>5` `7>1` `8>7` | 1 |  |
| 16 | **Cross Pairs** | `2>1` `3>2` `4>1` `6>5` `7>6` `8>5` | 1, 5 |  |
| 17 | **Sub Layers** | `5>1` `6>2` `7>3` `8>4` | 1, 2, 3, 4 |  |
| 18 | **Twin Stacks Plus Two** | `3>2` `2>1` `6>5` `5>4` | 1, 4, 7, 8 |  |
| 19 | **Branching Cascade** | `8>6` `7>6` `6>4` `5>4` `4>2` `3>2` `2>1` | 1 |  |
| 20 | **Shared Bus** | `7>1` `7>2` `7>3` `8>4` `8>5` `8>6` | 1, 2, 3, 4, 5, 6 |  |
| 21 | **Organ Plus Mod** | `8>1` `8>2` `8>3` | 1, 2, 3, 4, 5, 6, 7 |  |
| 22 | **Stack Three, Five Free** | `3>2` `2>1` | 1, 4, 5, 6, 7, 8 |  |
| 23 | **Stack Four, Four Free** | `4>3` `3>2` `2>1` | 1, 5, 6, 7, 8 |  |
| 24 | **Stack Five, Three Free** | `5>4` `4>3` `3>2` `2>1` | 1, 6, 7, 8 |  |
| 25 | **Seven Stack** | `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1, 8 |  |
| 26 | **Two Into One Twice** | `2>1` `3>1` `5>4` `6>4` | 1, 4, 7, 8 |  |
| 27 | **Three Into One Twice** | `2>1` `3>1` `4>1` `6>5` `7>5` `8>5` | 1, 5 |  |
| 28 | **Pair Chains** | `2>1` `4>3` `3>1` `6>5` `8>7` `7>5` | 1, 5 |  |
| 29 | **Alternating Pairs** | `2>1` `4>3` `6>5` `8>7` `2>3` `4>5` `6>7` | 1, 3, 5, 7 | contains a back edge (feedback loop) |
| 30 | **Split Buses** | `8>6` `8>7` `6>1` `6>2` `6>3` `7>4` `7>5` | 1, 2, 3, 4, 5 |  |
| 31 | **Deep Pair** | `3>2` `2>1` `4>2` `5>1` | 1, 6, 7, 8 |  |
| 32 | **Bright Bell** | `2>1` `3>1` `4>3` `6>5` `7>5` `8>5` | 1, 5 |  |
| 33 | **Wide Fan** | `5>1` `5>2` `5>3` `5>4` `8>7` `7>6` | 1, 2, 3, 4, 6 |  |
| 34 | **Mirror** | `4>3` `3>1` `2>1` `8>6` `7>6` `6>5` | 1, 5 |  |
| 35 | **Binary Tree** | `2>1` `3>1` `4>2` `5>2` `6>3` `7>3` | 1, 8 |  |
| 36 | **Wide Tree** | `2>1` `3>1` `4>1` `5>2` `6>3` `7>4` | 1, 8 |  |
| 37 | **Long Arm** | `2>1` `3>1` `4>1` `8>7` `7>6` `6>5` `5>1` | 1 |  |
| 38 | **Split Choir** | `2>1` `2>3` `2>5` `2>7` `4>3` `6>5` `8>7` | 1, 3, 5, 7 | contains a back edge (feedback loop) |
| 39 | **Shared Top** | `8>1` `8>3` `8>5` `8>7` `2>1` `4>3` `6>5` | 1, 3, 5, 7 |  |
| 40 | **Crossed Threes** | `3>2` `2>1` `6>5` `5>4` `3>5` `8>7` | 1, 4, 7 | contains a back edge (feedback loop) |
| 41 | **Two Pairs, Four Free** | `2>1` `4>3` | 1, 3, 5, 6, 7, 8 |  |
| 42 | **Pyramid** | `5>2` `5>3` `6>3` `6>4` `2>1` `3>1` `4>1` | 1, 7, 8 |  |
| 43 | **Twin Bells** | `3>1` `3>2` `4>2` `7>5` `7>6` `8>6` | 1, 2, 5, 6 |  |
| 44 | **Zigzag** | `2>1` `3>2` `3>4` `5>4` `5>6` `7>6` `7>8` | 1, 4, 6, 8 | contains a back edge (feedback loop) |
| 45 | **Ring of Four** | `2>1` `3>2` `4>3` `1>4` | 1, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 46 | **Ring of Eight** | `2>1` `3>2` `4>3` `5>4` `6>5` `7>6` `8>7` `1>8` | 1 | contains a back edge (feedback loop) |
| 47 | **Mutual Pairs** | `2>1` `1>2` `4>3` `3>4` | 1, 3, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 48 | **Bass and Lead** | `3>2` `2>1` `4>1` `8>7` `7>6` `6>5` | 1, 5 |  |
| 49 | **Pad Layers** | `5>1` `6>2` `7>3` `8>4` `5>2` `6>3` `7>4` | 1, 2, 3, 4 |  |
| 50 | **Master Modulator** | `7>1` `7>2` `7>3` `7>4` `7>5` `7>6` `8>7` | 1, 2, 3, 4, 5, 6 |  |
| 51 | **Six Plus Tower** | `8>7` `7>1` | 1, 2, 3, 4, 5, 6 |  |
| 52 | **Two Fans** | `4>1` `4>2` `4>3` `8>5` `8>6` `8>7` | 1, 2, 3, 5, 6, 7 |  |
| 53 | **Dense Four** | `2>1` `3>1` `3>2` `4>2` `4>3` | 1, 5, 6, 7, 8 |  |
| 54 | **Full Cascade** | every higher osc → every lower osc (28 edges) | 1 |  |
| 55 | **Dense Fours Twice** | every higher osc → every lower osc (12 edges) | 1, 5 |  |
| 56 | **Modulated Modulators** | `3>2` `4>2` `2>1` `5>1` `6>5` `7>5` `8>5` | 1 |  |
| 57 | **Choir of Six** | `7>1` `7>3` `7>5` `8>2` `8>4` `8>6` | 1, 2, 3, 4, 5, 6 |  |
| 58 | **Leaning Tower** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` `8>1` | 1 |  |
| 59 | **Mixed Pairs** | `2>1` `4>3` `6>5` `8>7` `8>5` `4>1` | 1, 3, 5, 7 |  |
| 60 | **Sideband Trio** | `4>1` `4>2` `4>3` | 1, 2, 3, 5, 6, 7, 8 |  |
| 61 | **Formant Banks** | `2>1` `3>1` `5>4` `6>4` `8>7` | 1, 4, 7 |  |
| 62 | **Twin Cascades Crossed** | `4>3` `3>2` `2>1` `8>7` `7>6` `6>5` `4>5` `8>1` | 1, 5 | contains a back edge (feedback loop) |
| 63 | **Reverse Tower** | `1>2` `2>3` `3>4` `4>5` `5>6` `6>7` `7>8` | 1, 8 | contains a back edge (feedback loop) |
| 64 | **Four Carrier Web** | `5>1` `5>2` `6>2` `6>3` `7>3` `7>4` `8>4` `8>1` | 1, 2, 3, 4 |  |
| 65 | **Ring of Three** | `2>1` `3>2` `1>3` | 1, 4, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 66 | **Ring of Five** | `2>1` `3>2` `4>3` `5>4` `1>5` | 1, 6, 7, 8 | contains a back edge (feedback loop) |
| 67 | **Ring of Six** | `2>1` `3>2` `4>3` `5>4` `6>5` `1>6` | 1, 7, 8 | contains a back edge (feedback loop) |
| 68 | **Two Rings of Four** | `2>1` `3>2` `4>3` `1>4` `6>5` `7>6` `8>7` `5>8` | 1, 5 | contains a back edge (feedback loop) |
| 69 | **Ring Feeds Carrier** | `3>2` `4>3` `2>4` `2>1` | 1, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 70 | **Mutual Pair Into One** | `2>3` `3>2` `2>1` `3>1` | 1, 4, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 71 | **Two Mutual Pairs** | `2>3` `3>2` `3>1` `5>6` `6>5` `6>4` | 1, 4, 7, 8 | contains a back edge (feedback loop) |
| 72 | **Triangle Loops** | `1>2` `2>3` `3>1` `4>5` `5>6` `6>4` | 1, 4, 7, 8 | contains a back edge (feedback loop) |
| 73 | **Ring Over Stack** | `6>7` `7>8` `8>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1 | contains a back edge (feedback loop) |
| 74 | **Cross-Modulated Pairs** | `1>2` `2>1` `3>4` `4>3` `5>6` `6>5` `7>8` `8>7` | 1, 2, 3, 4, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 75 | **Feedback Fan** | `8>1` `8>2` `8>3` `8>4` `1>8` | 1, 2, 3, 4, 5, 6, 7 | contains a back edge (feedback loop) |
| 76 | **Ring Into Fan** | `6>7` `7>8` `8>6` `8>1` `8>2` `8>3` `8>4` `8>5` | 1, 2, 3, 4, 5 | contains a back edge (feedback loop) |
| 77 | **Quad Ring** | `2>1` `4>3` `6>5` `8>7` `1>3` `3>5` `5>7` `7>1` | 1, 3, 5, 7 | contains a back edge (feedback loop) |
| 78 | **Carrier Cross** | `2>1` `4>3` `1>3` `3>1` | 1, 3, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 79 | **Tower Top Loop** | `8>7` `7>8` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1 | contains a back edge (feedback loop) |
| 80 | **Two-Way Chain** | `2>1` `1>2` `3>2` `2>3` `4>3` `3>4` | 1, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 81 | **Star Loop** | `8>1` `1>8` `8>2` `2>8` `8>3` `3>8` | 1, 2, 3, 4, 5, 6, 7 | contains a back edge (feedback loop) |
| 82 | **Skip Tower** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` `8>6` `6>4` `4>2` | 1 |  |
| 83 | **Odd and Even Chains** | `3>1` `5>3` `7>5` `2>1` `4>2` `6>4` `8>6` | 1 |  |
| 84 | **Leaning Pairs** | `2>1` `4>3` `6>5` `8>7` `3>1` `5>3` `7>5` | 1 |  |
| 85 | **Ladder** | `2>1` `4>3` `6>5` `8>7` `4>2` `6>4` `8>6` | 1, 3, 5, 7 |  |
| 86 | **Double Ladder** | `2>1` `4>3` `6>5` `8>7` `3>1` `5>3` `7>5` `4>2` `6>4` `8>6` | 1 |  |
| 87 | **Twin Leaning Towers** | `4>3` `3>2` `2>1` `4>1` `8>7` `7>6` `6>5` `8>5` | 1, 5 |  |
| 88 | **Shortcut Tower** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` `5>1` | 1 |  |
| 89 | **Express Tower** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` `8>1` `7>1` `6>1` | 1 |  |
| 90 | **Cascade Steps** | `3>2` `2>1` `3>1` `6>5` `5>4` `6>4` `8>7` | 1, 4, 7 |  |
| 91 | **Stack Six, Pair** | `6>5` `5>4` `4>3` `3>2` `2>1` `8>7` | 1, 7 |  |
| 92 | **Stack Five, Three** | `5>4` `4>3` `3>2` `2>1` `8>7` `7>6` | 1, 6 |  |
| 93 | **Four, Three, One** | `4>3` `3>2` `2>1` `7>6` `6>5` | 1, 5, 8 |  |
| 94 | **Tower, Every Other Heard** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1, 3, 5, 7 |  |
| 95 | **Tower, Middle Heard** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1, 5 |  |
| 96 | **Tower, All Heard** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1, 2, 3, 4, 5, 6, 7, 8 |  |
| 97 | **Twin Towers Crossed Top** | `4>3` `3>2` `2>1` `8>7` `7>6` `6>5` `4>7` `8>3` | 1, 5 | contains a back edge (feedback loop) |
| 98 | **Two Into Three** | `7>1` `7>2` `7>3` `8>1` `8>2` `8>3` | 1, 2, 3, 4, 5, 6 |  |
| 99 | **Three Into Two** | `3>1` `4>1` `5>1` `3>2` `4>2` `5>2` | 1, 2, 6, 7, 8 |  |
| 100 | **Four By Four** | every higher osc → every lower osc (16 edges) | 1, 2, 3, 4 |  |
| 101 | **Braid** | `3>1` `3>2` `4>1` `4>2` `5>3` `5>4` `6>3` `6>4` `7>5` `8>6` | 1, 2 |  |
| 102 | **Lattice** | every higher osc → every lower osc (12 edges) | 1, 2 |  |
| 103 | **Diamond Stack** | `2>1` `3>1` `4>2` `4>3` `5>4` `6>5` `7>5` `8>6` | 1 |  |
| 104 | **Hourglass** | `5>4` `6>4` `7>4` `4>2` `4>3` `2>1` `3>1` | 1, 8 |  |
| 105 | **Wide Diamond** | `5>2` `5>3` `5>4` `2>1` `3>1` `4>1` `8>7` `7>6` `6>5` | 1 |  |
| 106 | **Two Webs** | `3>1` `4>1` `3>2` `4>2` `7>5` `8>5` `7>6` `8>6` | 1, 2, 5, 6 |  |
| 107 | **Full Ternary** | `2>1` `3>1` `4>1` `5>2` `6>3` `7>4` `8>2` | 1 |  |
| 108 | **Root Fan Stack** | `3>2` `2>1` `4>1` `5>1` `6>1` `7>6` `8>7` | 1 |  |
| 109 | **Broom** | `2>1` `3>2` `4>3` `5>4` `6>4` `7>4` `8>4` | 1 |  |
| 110 | **Cascade Into Pairs** | `8>7` `7>2` `7>4` `7>6` `2>1` `4>3` `6>5` | 1, 3, 5 |  |
| 111 | **Organ With Two Mods** | `7>1` `7>2` `8>3` `8>4` | 1, 2, 3, 4, 5, 6 |  |
| 112 | **Five Carriers, Three Mods** | `6>1` `6>2` `6>3` `7>4` `8>5` | 1, 2, 3, 4, 5 |  |
| 113 | **Pairs With Shared Top** | `2>1` `4>3` `6>5` `8>1` `8>3` `8>5` | 1, 3, 5, 7 |  |
| 114 | **Fan, All Heard** | `8>1` `8>2` `8>3` `8>4` `8>5` `8>6` `8>7` | 1, 2, 3, 4, 5, 6, 7, 8 |  |
| 115 | **Pairs, All Heard** | `2>1` `4>3` `6>5` `8>7` | 1, 2, 3, 4, 5, 6, 7, 8 |  |
| 116 | **One Mod, Four Carriers** | `2>1` `2>3` `2>4` `2>5` | 1, 3, 4, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 117 | **Upward Pairs** | `1>2` `3>4` `5>6` `7>8` | 1, 2, 4, 6, 8 | contains a back edge (feedback loop) |
| 118 | **Stack Over Three** | `8>7` `7>1` `7>2` `7>3` | 1, 2, 3, 4, 5, 6 |  |
| 119 | **Linked Fans** | `4>1` `4>2` `4>3` `8>5` `8>6` `8>7` `4>8` | 1, 2, 3, 5, 6, 7 | contains a back edge (feedback loop) |
| 120 | **Dense Six** | every higher osc → every lower osc (15 edges) | 1, 7, 8 |  |
| 121 | **Full Mesh Four** | every higher osc → every lower osc (12 edges) | 1, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 122 | **Dense Top** | `6>5` `7>5` `8>5` `7>6` `8>6` `8>7` `5>4` `4>3` `3>2` `2>1` | 1 |  |
| 123 | **Gong** | `4>3` `3>1` `4>2` `2>1` `6>5` `8>7` `7>5` | 1, 5 |  |
| 124 | **Chimes** | `3>1` `3>2` `5>4` `6>4` `8>7` | 1, 2, 4, 7 |  |
| 125 | **Glass** | `2>1` `3>1` `4>1` `6>5` | 1, 5, 7, 8 |  |
| 126 | **Kalimba** | `2>1` `3>1` `5>4` `7>6` | 1, 4, 6, 8 |  |
| 127 | **Lead Stack Plus Sub** | `4>3` `3>2` `2>1` `5>1` `8>7` | 1, 6, 7 |  |
| 128 | **Bass Fork** | `3>2` `4>2` `2>1` `5>1` `6>5` | 1, 7, 8 |  |
| 129 | **Sync Lead** | `2>1` `3>2` `4>3` `6>5` `7>5` `8>5` | 1, 5 |  |
| 130 | **String Section** | `5>1` `5>2` `6>3` `6>4` `7>5` `8>6` | 1, 2, 3, 4 |  |
| 131 | **Pentagon** | `2>1` `3>1` `4>2` `4>3` `5>4` | 1, 6, 7, 8 |  |
| 132 | **Long and Short** | `8>7` `7>6` `6>5` `5>1` `3>2` `2>1` `4>1` | 1 |  |
| 133 | **Two Into Tower** | `7>6` `8>6` `6>5` `5>4` `4>3` `3>2` `2>1` | 1 |  |
| 134 | **Tower Into Two** | `8>7` `7>6` `6>5` `5>4` `4>3` `3>1` `3>2` | 1, 2 |  |
| 135 | **Split Ends** | `8>7` `7>6` `6>5` `5>4` `4>2` `4>3` `2>1` `3>1` | 1 |  |
| 136 | **Chain Into Fan** | `8>7` `7>6` `6>1` `6>2` `6>3` `6>4` `6>5` | 1, 2, 3, 4, 5 |  |
| 137 | **Mirrored Fans** | `2>1` `3>1` `4>1` `8>5` `8>6` `8>7` | 1, 5, 6, 7 |  |
| 138 | **Loop Atop Pairs** | `7>8` `8>7` `8>2` `8>4` `8>6` `2>1` `4>3` `6>5` | 1, 3, 5 | contains a back edge (feedback loop) |
| 139 | **Ring of Seven** | `2>1` `3>2` `4>3` `5>4` `6>5` `7>6` `1>7` | 1, 8 | contains a back edge (feedback loop) |
| 140 | **Ring of Four, Fan** | `2>1` `3>2` `4>3` `1>4` `4>5` `4>6` `4>7` `4>8` | 1, 5, 6, 7, 8 | contains a back edge (feedback loop) |
| 141 | **Twin Triangles** | `2>1` `3>1` `3>2` `5>4` `6>4` `6>5` | 1, 4, 7, 8 |  |
| 142 | **Bell Ladder** | `2>1` `4>3` `6>5` `4>1` `6>3` `7>5` `8>5` | 1, 3, 5 |  |
| 143 | **Gamelan** | `3>1` `3>2` `4>1` `4>2` `5>3` `5>4` | 1, 2, 6, 7, 8 |  |
| 144 | **Electric Piano** | `2>1` `4>3` `5>4` `6>3` | 1, 3, 7, 8 |  |
| 145 | **Clav** | `2>1` `3>2` `4>2` `6>5` | 1, 5, 7, 8 |  |
| 146 | **Brass Stack** | `2>1` `3>1` `4>3` `5>1` | 1, 6, 7, 8 |  |
| 147 | **Breathy Lead** | `2>1` `3>1` `4>2` `4>3` | 1, 5, 6, 7, 8 |  |
| 148 | **Bass Pair Stack** | `4>3` `3>2` `2>1` `6>5` | 1, 5, 7, 8 |  |

## Building a custom algorithm

1. Pick the preset (or morph) algorithm that is closest to what you want. The first matrix click copies it into the Custom slot and switches the patch to **Custom** (morphed weights snap to on/off).
2. Rows modulate columns: the cell at row *m*, column *c* means *Osc m modulates Osc c*. Click to toggle it.
3. Click the **OUT** row to send an oscillator to the audio output (make it a carrier). Osc 1 is always a carrier.
4. Watch the diagram: the OUT bar is at the bottom, carriers sit on it, modulators are drawn above the oscillator they feed.
5. The section titles on the [[Oscillators]] page update too (*Carrier*, or *modulates Osc N using Mode*).

Custom wiring is saved with the patch.
