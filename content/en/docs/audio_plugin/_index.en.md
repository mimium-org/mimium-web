---
title: Audio Plugin
bookCollapseSection: false
date: 2026-12-26
weight: 15
description: Write synths and effects with mimium in your DAW
draft: false
---

# Mimium Audio Plugin

**Mimium Audio Plugin** lets you write your own synths and effects with mimium inside your DAW. Edit the code in the plugin window and hear the change without a gap in the sound.

{{< plugin-download >}}

<img src="https://raw.githubusercontent.com/mimium-org/mimium-audio-plugin/main/docs/images/instrument.png" alt="The plugin window with the code of a synth above eight knobs" width="2360" height="1520" style="height:auto" />

The installer contains two plugins, each as VST3, CLAP and Audio Unit (macOS only):

| Plugin | Use it on | What it does at first |
|---|---|---|
| **Mimium Audio Plugin** | an instrument track | plays a simple synth from MIDI notes |
| **Mimium Audio Plugin FX** | an audio track, as an insert effect | passes the sound through, with a gain knob |

## Features

- **Live coding in your DAW**: when you change the code, oscillators keep their phase and echoes go on.
- **MIDI input**: programs play the notes of your DAW with `midi_note_mono!`.
- **Knobs and automation**: `Control!` connects a value in your code to one of eight knobs, which you can automate in your DAW.
- **Edit with AI**: share the program as a file, so that AI agents and other editors can change it while it runs.
- **Library included**: the [mimium library](../user_guide/library) comes with the plugins.

## Installation

| | Requirements | Installer | To uninstall |
|---|---|---|---|
| **macOS** | macOS 13 or later on Apple silicon | `.pkg` | Run the `Uninstall` package from the same release |
| **Windows** | 64-bit Windows | `.msi` | Settings > Apps |

Download the installer with the buttons above, run it, and rescan the plugins in your DAW. All versions are on the [releases page](https://github.com/mimium-org/mimium-audio-plugin/releases).

> [!WARNING] Intel Macs are not supported
> The plugins only run on Macs with Apple silicon.

## First steps

1. Put **Mimium Audio Plugin** on an instrument track and open its window.
2. Play some notes. You hear the synth whose code is in the editor.
3. Click **☰** and choose another example. Examples that sound by themselves start when your DAW plays.
4. Change the code. While your DAW is stopped, it compiles when you stop typing. While your DAW plays, press **⌘Enter** (**Ctrl+Enter** on Windows) to hear the change.
5. Turn the knobs at the bottom, or automate them in your DAW.

If the code has a mistake, a message appears at the top right and the last working program keeps playing. Your code and knobs are saved with the DAW project.

## Write a synth

`dsp` returns the left and right output. `midi_note_mono!` gives the note that is playing.

```rust
use osc::saw
use env::adsr
use filter::lowpass
use core::midi_to_hz

fn dsp() {
  let cutoff = Control!("Cutoff", 2000.0)
  let release = Control!("Release", 0.3)
  let gain = Control!("Gain", 0.3)

  let note = midi_note_mono!(0.0, 69.0, 0.0)
  let gate = if (note.velocity > 0.0) 1.0 else 0.0
  let amp = adsr(0.01, 0.2, 0.7, release, gate) * gain

  let out = lowpass(saw(midi_to_hz(note.pitch), 0.0), cutoff, 1.0) * amp
  (out, out)
}
```

## Write an effect

In **Mimium Audio Plugin FX**, `dsp` also receives the left and right input.

```rust
fn dsp(input:(float,float)) {
  let gain = Control!("Gain", 0.5)
  let (left, right) = input
  (left * gain, right * gain)
}
```

## Learn more

- [Manual and source code](https://github.com/mimium-org/mimium-audio-plugin): knob ranges, editing with AI and other details
- [Changelog](https://github.com/mimium-org/mimium-audio-plugin/blob/main/CHANGELOG.md)
- [Report a problem](https://github.com/mimium-org/mimium-audio-plugin/issues)
- [mimium syntax](../user_guide/syntax-semantics)
