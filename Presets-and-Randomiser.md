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

Click **Save…** in the header and give the preset a name. If the patch has no author, description or tags yet, the [About Patch](#about-patch) editor opens first so you can fill them in; its **Save…** button then asks for the file name. The preset appears under **User** in the browser. A `.kmip` file stores the whole patch, including data that isn't a knob: the custom algorithm matrix, step-LFO values, sequencer steps, User wavetables, Scala tuning and the About Patch details.

**Not** stored in presets: MIDI-learn mappings (they belong to the host session, so changing presets keeps your controller layout).

### Loading

- Click the **preset name** to open the browser.
- **◀ / ▶** step through the factory presets.
- **Load…** opens a `.kmip` file from anywhere.
- **Init** loads the blank starting patch.

**Init** and factory presets clear the User wavetable slots.

## About Patch

Every patch carries a few details about itself, saved inside its `.kmip` file:

| Field | What to put |
|---|---|
| **Author** | Your name or handle |
| **Description** | What the sound is and how to play it: *"Warm FM keys; velocity brings in the bark, the mod wheel adds tine."* |
| **Tags** | Comma-separated words for search and the tag filter: `keys, fm, soft` |

KMISynth also records the date the patch was first saved and the version that saved it. Factory presets show *KMISynth* as their author along with their built-in description.

Click **About…** in the header to see the current patch's details. It opens read-only; click **Edit** to change them, then **Apply** (or **Cancel**). Tick **Use this name for my new patches** and your name is filled in automatically next time. Saving a copy of a factory preset always asks for your own details, since the factory description describes the factory sound.

## The preset browser

![Preset browser](https://github.com/KellyMurphy/KMISynth/raw/main/docs/images/preset-browser.png)

- **Search** matches name, folder, tags, description and author; every word must match (`fm bell` finds FM bells).
- **Tag filter** narrows the list to one tag.
- **Folder tree:** *Factory* and its categories, plus *User* with your own subfolders. **New Folder** creates one.
- **Double-click** or **Enter** loads a preset and closes the browser. **Esc** closes it without loading.
- **Right-click a user preset** to **Edit info…** (author, description and tags, rewritten in the `.kmip` file), show it in Explorer, or delete it (to the Recycle Bin).
- The line under the list shows the selected preset's description and, for user presets, its author.
- **Community…** downloads the [community patch library](#community-patches).

## Community patches

The [KMISynth-UserPatches](https://github.com/KellyMurphy/KMISynth-UserPatches) repository is a shared library of patches made by users (CC BY 4.0).

Click **Community…** in the preset browser, then **Download**. KMISynth fetches the library from GitHub (no account needed, nothing about you is sent) and installs it into `Documents/KMISynth/Presets/Community/<Category>/`. The patches appear under **User › Community**. Click it again any time to get new and updated patches; files you add to that folder yourself are kept.

Only genuine patch files are installed: `.kmip` files in a category folder, with sensible names and sizes, that are valid KMISynth patches. Anything else in the download is skipped and counted in the summary.

To share your own sounds, fill in the About Patch details, save, and follow the steps in that repository's README (fork, add your `.kmip` to the right category, open a pull request).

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

Copy `.kmip` files between machines into `Documents/KMISynth/Presets` (Windows and macOS). They are self-contained (wavetables, tunings and About Patch details included). To share with everyone, add them to the [community library](#community-patches).
