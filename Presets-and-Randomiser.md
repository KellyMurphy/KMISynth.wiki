# Presets and the Randomiser

## Factory and user presets

| | Factory | User |
|---|---|---|
| Where | Built into the plugin (defined in code; the last 136 generated from specs in `scripts/presets3`) | `Documents\KMISynth\Presets` (subfolders are fine) |
| How many | 256, in 13 categories | As many as you like |
| Editable | Load, change, then save as a user preset | Yes |
| Format | — | `.kmip` (XML) |

Hear every factory preset in the [[Sound Library|Sound-Library]].

### Saving

Click **Save…** in the header and give the preset a name. It appears under **User** in the browser. A `.kmip` file stores the whole patch, including data that isn't a knob: the custom algorithm matrix, step-LFO values, sequencer steps, User wavetables and Scala tuning.

**Not** stored in presets: MIDI-learn mappings (they belong to the host session, so changing presets keeps your controller layout).

### Loading

- Click the **preset name** to open the browser.
- **◀ / ▶** step through the factory presets.
- **Load…** opens a `.kmip` file from anywhere.
- **Init** loads the blank starting patch.

**Init** and factory presets clear the User wavetable slots.

## The preset browser

![Preset browser](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/preset-browser.png)

- **Search** matches name, folder, tags and description; every word must match (`fm bell` finds FM bells).
- **Tag filter** narrows the list to one tag.
- **Folder tree:** *Factory* and its categories, plus *User* with your own subfolders. **New Folder** creates one.
- **Double-click** or **Enter** loads a preset and closes the browser. **Esc** closes it without loading.
- **Right-click a user preset** to edit its tags (stored in the `.kmip` file), show it in Explorer, or delete it (to the Recycle Bin).

## The Randomiser

Click **Random** in the header.

| Control | Effect |
|---|---|
| **Amount** | Low (20–30%) = variations of the current sound. 100% = a brand-new patch. |
| **Algorithm / Oscillators / Envelopes / Filters / LFOs / Effects** | Switches for which parts may change. Untick the parts you like so they stay. |

It aims for playable results: carriers keep a level that suits the algorithm, modulators mostly get harmonic ratios, and filters never close completely. Each press is one **Undo** step, so you can step back through the results.

**Workflow:** load a preset you like → Amount 20% → untick Effects and Envelopes → press Random a few times → Undo to the best one → Save.

## Undo / Redo

The header's **Undo** and **Redo** step through parameter changes, including each Random press.

## Sharing presets

Copy `.kmip` files between machines into `Documents\KMISynth\Presets`. They are self-contained (wavetables and tunings included).
