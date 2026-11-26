# Getting Started

## 1. Install

Download the latest release from the [Releases page](https://github.com/KellyMurphy/KMISynth/releases). Each zip has an `INSTALL.txt` with the same steps.

### Windows

Run `KMISynth-<version>-Windows-Setup.exe`. It installs:

- the **VST3** bundle into `C:\Program Files\Common Files\VST3`, and
- optionally the **standalone app** into `Program Files\KMISynth`, with a Start-menu entry.

The builds are not code-signed yet, so SmartScreen may warn: choose **More info**, then **Run anyway**. The installer never touches your presets in `Documents\KMISynth`, including when you uninstall. Prefer to install by hand? `KMISynth-<version>-Windows.zip` has the same files.

### macOS (11 or later, Apple Silicon or Intel)

Unzip `KMISynth-<version>-macOS.zip`, then copy:

- `KMISynth.component` to `~/Library/Audio/Plug-Ins/Components` (Logic, GarageBand, MainStage and other Audio Unit hosts),
- `KMISynth.vst3` to `~/Library/Audio/Plug-Ins/VST3`,
- `KMISynth.app` to `Applications`.

The builds are not signed with an Apple Developer ID yet, so macOS blocks them until you clear the download flag once. In Terminal:

```sh
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/KMISynth.component
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/KMISynth.vst3
xattr -dr com.apple.quarantine /Applications/KMISynth.app
```

If a host doesn't list the Audio Unit, run `killall -9 AudioComponentRegistrar` (or log out and back in) and rescan.

### From a build

If you built it yourself, see [[Building from Source|Building-from-Source]] for where the outputs are and where to copy them.

## 2. Load it

- **In a DAW:** rescan plugins if needed, then insert **KMISynth** on an instrument track.
- **Standalone:** open `KMISynth.exe` (Windows) or `KMISynth.app` (macOS) and pick your audio device and MIDI input in its settings.

No keyboard? The [[User Interface|User-Interface]] has an on-screen keyboard.

## 3. Play the factory sounds

1. Click the **preset name** in the header to open the browser, or use the **◀ / ▶** buttons to step through the factory presets.
2. Try one of each category: **Velvet Tines** (Keys), **Glass Carillon** (Bells), **Drawbar Chapel** (Organ), **Acid Line** (Bass), **Sync Sweeper** (Lead), **Slow Tide** (Pad).
3. Move the **mod wheel**: most presets use it (vibrato, rotary speed, filter opening).
4. Turn **Macro 1** and **Macro 2** on the Home page. Every factory preset assigns them to something useful.
5. Presets in the **Sequence** and **Arp** categories need you to **hold a note or chord**.

You can listen to every factory preset in the browser first: [[Sound Library|Sound-Library]].

## 4. Make a change

Load **Velvet Tines** and try these:

| Do this | Where | What you hear |
|---|---|---|
| Raise Osc 2 **Initial Level** | Oscillators › Osc 2 | A brighter, barkier tine (more FM) |
| Change Osc 2 **Ratio** from 1 to 3.5 | Oscillators › Osc 2 | The piano turns into a bell |
| Lengthen **Release** of *Env 3 (VCA)* | Envelopes | Notes ring on after you let go |
| Set the **Pre-FX** slot to Chorus | Effects | A wider, shimmering sound |
| Raise **Reverb Mix** | Effects | More room |

Use **Undo** in the header to step back, or reload the preset.

## 5. Build your own

Click **Init** and follow [[Making a Patch|Making-a-Patch]]. It takes about ten minutes and covers algorithms, carriers, modulators, envelopes, filters, modulation, effects, macros and saving.

## Key ideas in one paragraph

Each voice has 8 oscillators. The **[[algorithm|Algorithms]]** decides which oscillators are **carriers** (heard) and which are **modulators** (they bend a carrier's waveform). A modulator's **level** sets *how much* it changes the carrier, its **ratio** sets *what kind* of change (harmonic or bell-like), and its **mode** sets *how* it acts (FM, sync, phase distortion…). Carriers are summed, filtered by the **digital** and then the **analog** filter, shaped by the **VCA** (Env 3), and sent through the **effects**. Almost every knob can be moved by **envelopes, LFOs, MIDI, macros** or the **sequencer** through the [[mod matrix|Modulation]]. See [[Signal Flow|Signal-Flow]] for the full picture.
