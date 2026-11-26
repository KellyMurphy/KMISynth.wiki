# FAQ and Troubleshooting

### Why is a control greyed out?

Another setting means it would do nothing right now: for example the delay knobs while the Delay is off, Loop Stages while Loop is Off, or an oscillator's Mode when it modulates nothing. Change that setting and the control comes back. The full list is in [[User Interface|User-Interface#greyed-out-controls]].

### I changed an oscillator's Mode and nothing happened.

Mode only affects **modulators**, so it is greyed out for carriers. In **Init** (Eight Carriers) every oscillator is a carrier. Pick an algorithm where that oscillator modulates something (e.g. One Pair for Osc 2). The section title on the Oscillators page tells you the role.

### I raised a modulator's level and the sound got brighter, not louder. Is that right?

Yes. On a modulator, **Initial Level** is modulation depth. Only carriers (and oscillators with **Direct Out** on) are heard directly. See [[Signal Flow|Signal-Flow#why-carrier-and-modulator-matter]].

### An oscillator is silent.

Check that it's a carrier in the current algorithm (or has Direct Out on), that **Initial Level** (or Env Level with a running envelope) is above 0, that **Mute** is off, and that **Keyscale** isn't fading it out in that key range.

### Notes don't sound at all.

- Is the VCA envelope (**Env 3**) waiting for a trigger? If Env 3 has no *Note On* trigger it stays silent until another trigger (LFO cycle, sustain, CC, Tap) fires.
- With a **Scala** tuning and keyboard mapping, keys the mapping leaves out are silent.
- With **Key Lock › White Keys**, the black keys are silent.
- Check *VCA Level*, *Patch Level* and *OSCs Level*.

### The Sequence or Arp preset only plays one note.

Hold the note or chord: these presets run while keys are held. Sequencer patches set to **Host Transport** need the DAW to be playing.

### My preset sounds different on another computer.

`.kmip` files include wavetables and tunings, but **MIDI-learn mappings** are stored with the host session, not the preset. Effects that sync to tempo follow the host's BPM.

### It sounds harsh in the high register.

Use **Keyscale** on the bright modulators (High Depth), lower their ratio, or add a gentle low-pass with keytracking.

### It's distorting.

Too many loud carriers can overload the filters. Lower **OSCs Level**, the carrier levels, or the digital filter *Drive*, and set **Patch Level** so the patch sits around −18 to −24 dB RMS like the factory bank.

### CPU is high.

- Lower **Voice Limit** or Unison **Density**.
- Set **Oversampling** to 1×.
- Osc Stereo uses two voices per note.
- Mute or zero oscillators you don't need. Unused envelopes and LFOs already pause automatically.

### Does it support MPE / Note Expression?

MPE (lower zone): yes. VST3 Note Expression: not yet (JUCE's VST3 wrapper doesn't implement it). See [[Voice and Performance|Voice-and-Performance#mpe]].

### Mac / Linux / AU / CLAP?

Windows: VST3 and Standalone. macOS 11+: Audio Unit, VST3 and Standalone, as one universal build for Apple Silicon and Intel. Linux and CLAP builds aren't available yet.

### macOS says the plugin "is damaged" or "can't be opened".

The builds aren't signed with an Apple Developer ID yet, so macOS quarantines them. Run the `xattr` commands in [[Getting Started|Getting-Started#macos-11-or-later-apple-silicon-or-intel]] (also in the zip's `INSTALL.txt`) once after copying.

### Windows SmartScreen warns about the installer.

The installer isn't code-signed yet. Choose **More info**, then **Run anyway**.

### On Apple Silicon the CPU use is higher than on Intel.

The engine's vectorised code path is SSE (Intel); Apple Silicon uses the portable path for now.

### Where are my presets?

`Documents\KMISynth\Presets` on Windows, `~/Documents/KMISynth/Presets` on macOS. The installer and uninstaller never touch this folder. Community patches go into its `Community` subfolder.

### How do I credit myself on a patch I share?

Fill in **Author** in [[About Patch|Presets-and-Randomiser#about-patch]] (the **About…** button, or the panel Save shows). It is saved in the `.kmip` file and shown in the preset browser.

### Can I load my own waveforms?

Yes: **Load WAV…** on the Oscillators page. See [[Waveforms#user-waves]].

### How do I report a bug?

Open an issue on [GitHub](https://github.com/KellyMurphy/KMISynth/issues) with the preset (`.kmip`), your DAW and steps to reproduce.
