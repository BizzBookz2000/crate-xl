# Crate XL

Copyright © ILLAHTAINMENT. All rights reserved.

Crate XL is a pad sampler, sequencer and mixer for Windows and macOS. It's built around the classic pad-production workflow: **Performance → Editor → Sequencer → Mixer**, with 128 banks of 128 pads, multi-layer sampling, a song / scenes / pattern sequencer, a full mixer with unlimited effects, VST3 hosting (and Audio Units on macOS), and MIDI learn.

Crate XL starts with a blank session. The starter kit (an original drum kit plus keys and bass sounds) is saved in `Samples/Crate Starter Kit`, ready to drag onto the pads. **Load demo session** in the main menu sets up the kit with a groove to play straight away.

---

## Building it

### Windows: `build.bat`

1. Install **Visual Studio** (Community is free; 2019, 2022 and 2026 all work) and tick the **Desktop development with C++** workload.
2. Install **Git** (https://git-scm.com/download/win).
3. Double-click **`build.bat`**.

The script finds your Visual Studio automatically and uses its CMake and Ninja. If CMake is missing, add "C++ CMake tools for Windows" in the Visual Studio Installer. The first build downloads JUCE and takes 10–20 minutes. When it's done, the app is in `dist\`.

For ASIO drivers, set `ASIO_SDK=C:\path\to\asiosdk` before running the script. The ASIO SDK from Steinberg is a free download.

### macOS: `build.command`

1. Install the **Xcode Command Line Tools**: `xcode-select --install`.
2. Install **CMake**: `brew install cmake`, or download it from cmake.org.
3. Double-click **`build.command`**. If macOS won't open it, right-click it and choose **Open**.

You get a universal app (Apple Silicon + Intel) in `dist/` that runs on macOS 10.13 or newer. It is ad-hoc signed, so the first time you open it, right-click it and choose Open.

### Android: `build-android.bat` (Windows) or `build-android.sh` (Mac / Linux)

1. Install **Android Studio** (https://developer.android.com/studio) and open it once, so it sets up the Android SDK.
2. Install **Git**.
3. Run `build-android.bat` (Windows) or `build-android.sh` (Mac / Linux).

The script downloads JUCE into `JUCE/`. Gradle then downloads the Android NDK and its own tools. The first build takes 15-30 minutes. The APK ends up in `dist/Crate XL.apk`. Copy it to the device and open it to install, or use `adb install -r "dist/Crate XL.apk"`.

You can also open `Builds/Android` in Android Studio (after the script has downloaded JUCE once) and use **Build → Build APK(s)**, or run it on a connected device.

About the Android version:

- It's built for tablets in landscape. On phones the whole layout is scaled down to fit.
- Plugin hosting (VST3 / AU) is desktop-only.
- Audio uses Oboe (low latency). USB and Bluetooth MIDI controllers work.
- Files live in the app's own `Crate XL` folder. Use the built-in file browser to load audio from Music / Downloads.
- `CrateXL.jucer` is the source of the Android project. If you add source files, re-save it in the Projucer (it comes with JUCE) to update `Builds/Android`.

### Renaming the app

The name is set in one place, at the top of `CMakeLists.txt`:

```cmake
set(CRATE_PRODUCT_NAME "Crate XL" CACHE STRING "Application name")
```

You can also pass `-DCRATE_PRODUCT_NAME="My Name"` when configuring. The build scripts copy the newest app they find.

---

## What's in it

### Performance view

- 16-pad and 64-pad grids, eight pages to reach all 128 pads, and the **Station** layout: eight big pads, eight volume faders, quick sound knobs (tune, decay, cutoff, reso, attack, saturate, pan, gain, lo-fi, filter type) and a 16-step sequencer for the selected pad. Use the ◀ ▶ arrows beside the steps to move between bars. On the last bar, ▶ adds a bar to the pattern (Undo takes it back). Setting a step makes the bank loop its pattern, so Play plays your steps. The song view marks the bank **Looping**; tap the icon at the right of its track to go back to the song. A step you turn on plays once so you hear it.
- Bank tabs A–H across 16 bank groups (128 banks).
- Left panel:
  - **Velocity**: fixed velocity, pad Y-axis velocity, fixed MIDI velocity.
  - **Roll**: hold and slide to change the roll rate; height sets velocity.
  - **Wheels**: pitch, mod, aftertouch and sustain.
  - **X/Y**: four X/Y macro pads.
- Note repeat with six programmable rates (straight, triplets, swing).
- **Keys** mode turns the pads into a chromatic keyboard for the selected pad. It follows the scale and root, with octave shifting. There's also a 128-key on-screen keyboard.
- **Select** mode with copy / paste / cut / clear / colour / rename for pads. **Mute** and **Solo** modes. **Scene** mode turns the pads into scene launchers.
- Chords & Scales: 15 scales and 16 chord types.
- Computer keyboard: `Z X C V / A S D F / Q W E R / 1 2 3 4` play the 16 pads.

### Editor view

- **Pad layout per bank**: 16, 64 or Station is remembered for each bank and saved with the session. Switching banks switches to that bank's layout.
- **Duplicate bank**: right-click a bank tab (or press and hold it on a touch screen), or use the Banks menu in the Editor. There are two choices:
  - **Duplicate bank**: copies the sounds (every pad, sample and setting) into the next free bank, with one empty pattern.
  - **Duplicate bank with performance**: also copies the patterns, the bank's clips in the song, its scene slots and its song automation.
- **Kits**:
  - Drag a sample folder (or a `.crbank`) from the browser onto a pad. The whole kit loads onto that pad and the ones after it. Drop it on a bank letter to load it into that bank.
  - Folders dragged in from Finder or Explorer work the same way.
  - The browser's item menu has **Load kit** options, including into a new bank.
- **Press and hold** works like right-click on touch screens: on bank tabs, in the song timeline (clips, empty space, track names) and on browser items.
- The **Banks** button (the pads icon next to the bank name) picks a bank (any of the 128). It also makes a new bank, duplicates the current one, copies a bank and pastes it over another or into a new one, renames, clears or deletes.

- Pad selector, channel settings (volume, pan, sends, choke group, link group, pad note, keys mode, output, MIDI setup), and the layers & samples list.
- **Sampler** page:
  - Zoomable waveform with start / end / loop markers, zero-crossing snap and loop crossfade.
  - Loop modes: off / forward / alternate. Layer trigger: one shot / hold / on release.
  - Disk streaming, live stretch to tempo, reverse, polyphony, legato and glide.
  - Tune, fine tune, gain, pan, saturation and lo-fi modes (12-bit 26 kHz, 12-bit 32 kHz, 8-bit 22 kHz).
  - AHD / AHDSR amplitude envelope.
  - Filters: low-pass 12/24, high-pass 12/24, band-pass, notch.
- **Slicing**: slice mode (click the ruler to add slices, drag to move, right-click to remove). Auto-slice by equal parts, by beat grid or by transients. Save slices to pads (with choke group and an auto-generated pattern), to one layer across keys, to multiple layers, or to files.
- **Audio Editor**: select, cut, copy, paste, delete, trim, normalize, gain, fade in/out, reverse, silence, remove DC, time-stretch, pitch-shift, stretch to tempo, set start/end and loop from the selection, and undo.
- **Recorder**: pick the input device (CoreAudio / WASAPI / DirectSound; with ASIO the input follows the driver), then sample from any stereo pair or mono channel by its real name, or resample the main output, a bank or an AUX. Threshold start, and "move to next pad" for quick multi-sampling.
- **Layer FX**: four effects per layer.
- **Modulations**: a modulation matrix with two LFOs (six shapes, Hz or tempo-synced, mono or poly), a mod envelope, a 32-step modulator, velocity, key track, wheels, aftertouch, random and the 16 macros. Destinations are pitch, cutoff, resonance, volume, pan, sample start, saturation and LFO rates.
- **Mapping**: key × velocity zone map with drag-to-edit, root key learn and spread keys.
- **Plugin**: host a VST3 (or AU on macOS) instrument on a pad, with generic parameter knobs and recording of its output to a pad.

### Sequencer view

- **Song**: arranger with bank tracks and audio tracks, plus loop markers in the ruler. Draw, move, resize, split, duplicate and repeat clips. Drag the pattern chip onto the timeline. Each track can follow the song or play its own pattern. There are track automation lanes, and you can drop audio files onto the timeline.
- **Scenes**: a pattern grid per track; launches quantised to 1 beat, or 1/2/4/8 bars. Capture, duplicate, rename, reorder, and paste a scene to the end of the song.
- **Loop button**: with Loop on, playback repeats between the loop markers, and a pattern playing on its own repeats. With Loop off, nothing repeats. A pattern plays once, and recording keeps running forward, so the pattern grows a bar at a time as you play past its end.
- **Recording puts the pattern in place**: as soon as you record, what you've recorded appears (and grows while you record) on the bank's song track, at the spot where you recorded it and as long as it played (in whole loops). It also goes into the scene grid (the last scene you launched, or the next free one). The pattern chip at the bottom still works for dragging copies anywhere. Turning Record off while playing keeps the loop going, so you can keep overdubbing.
- **Patterns vs the song**:
  - Recording switches a bank to loop its pattern, and Stop puts it back on the song. That also happens after you turn Record off while playing, or record nothing.
  - A bank that's looping a pattern rather than following the song is highlighted in the song view with a **Looping ...** label. Tap the icon at the right of its track to make it follow the song again.
- **Recording several things at once**:
  - Any record-armed bank records when you play it, not just the selected one. A bank joins in at the start of the loop pass you play it in, and banks you don't play keep following the song.
  - Pads record while audio tracks are armed, so you can record audio and MIDI together.
  - Note repeat records every hit.
- **Audio track recording**:
  - Recording opens the hardware inputs the armed tracks use.
  - Takes are shifted by the audio interface's input + output latency, so they line up with what you heard.
  - A new take replaces whatever it overlaps (the old clip is trimmed or split), instead of playing on top of it.
  - With Loop on, each pass becomes its own take. The newest pass plays where it was recorded, and nothing runs past the loop end.
- **Selecting clips**:
  - Drag a box over empty space (or below the tracks) to select several clips at once.
  - Shift/Cmd-click adds a clip to the selection or takes it out.
  - Selected clips light up.
  - Drag any selected clip to move them all together.
  - Shortcuts: Ctrl/Cmd + C copy, + V paste at the playhead, + D duplicate, + A select all. Delete removes the selection.
  - Right-click an empty spot to **Paste here**.
- **Copy a sequence**: right-click song clips → Copy (sequence + patterns), then Paste at playhead. The pasted clips get their own copies of the patterns, so editing them doesn't change the originals. "Paste onto <bank>" puts them on the selected bank's track. The pattern menu also has Copy pattern / Paste pattern, which works across banks.
- **Pattern**: piano roll for pads and for keys-mode pads (128 keys). Notes recorded by tapping a keys-mode pad show on the pad's own note, so they can always be seen and deleted. Tools: select, draw and paint. Quantize with swing, a velocity lane, copy/paste, double the pattern, and pattern automation lanes.

### Mixer view

- Channel strips for the main out, banks, audio tracks and AUX returns (up to 8). **Show pads** switches to per-pad channels.
- Every channel has the same strip, in this signal order: **Trim** (-24 to +24 dB) and **phase invert (Ø)** → unlimited **inserts** (built-in or plugin, with latency compensation) → **HPF / LPF** → **4-band EQ** → **stereo width** (0-200%) → fader and pan → sends.
- Sends: each send has its own **PRE / POST** switch.
- Meters show peak (light) and RMS (solid). The **clip light** stays lit until you click it (or right-click the strip header → Reset clip light).
- **Channel EQ** (click the little curve on any strip, or the Channel EQ button):
  - HPF and LPF: 12 / 24 / 48 dB per octave.
  - LF and HF: shelf or bell. LMF and HMF: bell with Q 0.1-10.
  - Band colours: LF purple, LMF green, HMF orange, HF light blue, HPF red, LPF yellow.
  - The graph has a log frequency axis (20 Hz-20 kHz) and ±24 dB gain.
  - Drag a node to set frequency and gain (dragging a node that's off turns it on). The mouse wheel sets Q (with Shift, gain). Double-click resets a band. Right-click for on/off, shelf/bell and slope.
  - Spectrum analyzer behind the curve: post-EQ, pre-EQ or both, with an average and a peak-hold line.
  - The 6-Band EQ and Filter insert effects draw their curves on the same graph (dashed). The amber line is the total response.
  - Bypass buttons for the inserts, EQ and filters (bypass doesn't mute).
  - Every EQ, trim and width control can be MIDI-learned, assigned to a macro or automated.
- I/O view: audio-track inputs (hardware stereo/mono, or internal resampling sources), input gain, noise gate, arm/monitor, and outputs to any hardware pair.

### Importing audio

- Drop files from Explorer or Finder (desktop, external drives, network and cloud folders all work).
  - Several files dropped on the Song timeline become **one track per file**, named after the file and lined up sample-accurately from bar 1.
  - **Broadcast WAV** stems keep their timestamps relative to each other: the earliest one lands on bar 1 and the rest keep their exact distance.
  - Imports run in the background with a progress window. WAV and AIFF stems stream from disk, so large sessions don't fill the memory. Up to 256 audio tracks.
- Formats:
  - Everywhere: WAV / BWF, AIFF, FLAC, OGG Vorbis, MP3.
  - macOS also reads CAF, M4A and AAC, plus the soundtrack of MP4, MOV and M4V videos.
  - Windows also reads M4A, AAC and WMA (through Media Foundation), plus the soundtrack of MP4, MOV, MKV and AVI videos.
- A video's soundtrack is saved as a WAV in `Recordings/Extracted` and goes on a new track. The video itself isn't touched.
- Files at any sample rate play at the right speed and pitch. They're converted on the fly and the originals are never changed.

### Resampling

- Right-click a mixer strip header or a song track → **Resample**:
  - **Bounce to a new audio track**: renders the channel as you hear it (inserts, EQ, fader, automation) and mutes the source.
  - **Bounce with sends printed**: same, plus the AUX returns it feeds.
  - **Bounce and remove this track**: for audio tracks.
  - **Freeze / Unfreeze**: for banks (including plugin instruments), audio tracks and AUX returns. Freeze renders the channel and hands its fader and sends to the frozen track. The original stops using CPU until you unfreeze.
- **Live resampling**: an audio track (or the sample recorder) can record the main out, any bank, AUX return, other audio track, or any pad / instrument output in real time.
- Right-click an **audio clip** in the song for: Convert to sample, Convert to sampler instrument (keys mode), Slice to pads, Slice to pads + MIDI pattern, and Export as WAV.

### Stem separation

Splits a song or loop into **Vocals, Drums, Bass and Other**. It runs in the app, with no download or internet needed. A 3-minute song takes a few seconds on a computer, and longer on a phone.

- Where to start it:
  - Right-click a pad, or open the pad menu in the Editor, and choose **Separate stems to a new bank**.
  - Right-click an audio clip in the song.
  - Choose **Separate stems from a song...** in the main menu.
- Where the stems go: they land on pads 1–4 of a new bank, and the original goes on pad 5 (**Full mix**). The WAV files are saved in `Samples/Stems/<name>` in the library folder.
- Songs longer than a minute stream from disk.
- How it works: harmonic/percussive median filtering, a stereo-centre cue for vocals and a low-band crossover for bass. The four stems always add back up to the original exactly.
- Quality: expect some bleed between stems, especially on mono recordings, where vocals and centred instruments share the Vocals stem.

### Built-in effects

6-band EQ, Compressor (compress / limit / expand), Delay, Stereo Delay, Reverb, Chorus / Flanger (with vibrato), Overdrive, Bit Crusher, Filter, Auto-Pan, Stereo Widener, Slicer, Noise Gate and **XL-950**.

**XL-950** is the ILLAHTAINMENT sampler filter / tape processor. It appears in the insert card as a grey rack faceplate:

| Control | What it does |
|---|---|
| Low Pass | 24 dB/oct transistor-style 4-pole, 150 Hz to 20 kHz (10 = open) |
| Band Pass | Resonant sweep, 120 Hz to 6 kHz (0 = off) |
| High Pass | 12 dB/oct, 20 Hz to 8 kHz (0 = off) |
| Tape | 7½ ips portastudio: wow and flutter, saturation, head bump, HF loss |
| CLEAN / 12-BIT | 12-bit converter clocked at 26 kHz in front of the filters (click the switch) |

The VU meter shows the output level (0 VU = −18 dBFS). The signal runs through the 12-bit stage, then the low pass, high pass, band pass and tape, at 2× oversampling. Double-click a dial to reset it, and right-click it for MIDI learn. Its curve also shows on the channel EQ.

### Plugin scanning

Settings → Plugins → **Scan for plugins**. Each plugin is loaded in a separate helper process (the app starts a copy of itself in the background). If a plugin crashes or stops responding for 90 seconds, it's marked **Failed** with the reason, and the scan moves on to the next one. The app itself never goes down. You can stop a scan part-way, and **Retry failed plugins** clears the failed list so the next scan tries them again.

### MIDI

- **MIDI map mode**: press the **MIDI** button in the top bar (or Ctrl/Cmd + Shift + M).
  - Every control you can map lights up and shows its current mapping. That covers knobs and faders, pads, mode buttons, note-repeat buttons, the view buttons, and the transport: play, stop, record, previous/next bar, loop, undo and redo.
  - Click one, then move or press the control on your keyboard or controller.
  - Right-click a control to remove its mapping. Esc or the MIDI button finishes.
  - Mappings are saved: knob mappings with the session, button mappings with the app settings.
- Effect cards for the Filter and 6-Band EQ show their frequency response, live as you turn them, and the channel EQ graph shows them too.

- MIDI learn on any knob: right-click it. You can also assign any knob to one of the 16 macros or add an automation lane for it.
- **MIDI focus actions**: map a controller's pads to the on-screen pads (or notes in keys mode), and its buttons and knobs to modes, banks, bank groups, octave, note repeat, macros and transport.
- OMNI mode, or per-bank and per-pad MIDI input and output setups (single-channel or multi-channel).
- MIDI out per bank or pad, MIDI clock out, and pitch bend / mod / aftertouch / sustain.

### Files

Sessions (`.crsession`), bank presets (`.crbank`, with their samples), packs (`.crpack`), and MIDI export. MIDI import handles Type 1 files (each track goes to its own pad) and Type 0 files (each channel goes to its own pad), with note-number or General MIDI drum mapping. It also picks up the file's tempo.

Audio export covers the main mix or stems (one file per track), song / loop / custom range, 16/24/32-bit float or 12-bit vintage, normalize, and effect tails. Edited samples are saved with the session.

Everything lives in `Documents/Crate XL` (Samples, Banks, Sessions, Packs, Recordings, Exports). A `Documents/Crate` folder from an earlier version is renamed automatically. On Android the folder is `Android/data/com.illahtainment.cratexl/files/Crate XL`, which is the app's own storage, so it keeps working after a reinstall. The session auto-saves every two minutes. To get it back, use the menu → Restore auto-saved session.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / stop |
| Home or Enter | Back to the start |
| R | Record |
| L | Loop on/off |
| C | Metronome |
| T | Tap tempo |
| F1–F4, Tab | Switch views |
| B / X / M / K | Browser / Effects / Macros / Keyboard panels |
| Ctrl/Cmd + Z, Y | Undo, redo |
| Ctrl/Cmd + S, O, N, E | Save, open, new, export |

---

## Engine tests

```
cmake -S . -B build -DCRATE_BUILD_TESTS=ON
cmake --build build --target CrateTests
build/CrateTests_artefacts/Release/CrateTests
```

The tests run the engine headless: voices, pattern and song playback, scenes, recording, note repeat, automation, macros, effects, sample editing, slicing, streaming, stretching, undo, and file round-trips.
