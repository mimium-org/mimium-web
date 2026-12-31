---
title: Installation
date: 2021-03-08T16:24:07.776Z
weight: 1
description: How to install mimium
draft: false
bookHidden: false
---

# How to Install mimium

## Supported Environments

mimium is currently available for the following environments:

- macOS (x86/arm64)
- Linux (uses ALSA)
- Windows 11 (MIDI plugins do not work on WSL)

## Getting Started with the Visual Studio Code Extension

The easiest and recommended way to install mimium is by using the [Visual Studio Code](https://code.visualstudio.com/) extension for this free text editor/IDE.

1. Install [Visual Studio Code](https://code.visualstudio.com/) from the official website.
2. Launch Visual Studio Code and open the Extensions menu (Cmd+Shift+X).
3. Search for "mimium" in the search bar and install the extension that appears.
4. Create a file named `hello.mmm`, paste the following code, save it, and open the file again.
5. A dialog will appear prompting you to download and install the latest mimium binary[^macOS].
6. Open the command palette with Cmd+Shift+P, search for "mimium," and select "Run currently opening file." A terminal will open and execute the currently opened file.
7. You can stop the sound by pressing Enter or Ctrl+C in the terminal.

[^macOS]: The VSCode extension will automatically try to install a binary for Apple Silicon on macOS. If you are using an Intel-based Mac, you will need to install it manually.

```rust
//hello.mmm
use osc::*
fn dsp(){
  let o = sinwave(440,0)
  (o,o)
}
```

The binary installed through VSCode includes a Language Server Protocol (LSP) compatible server (`mimium-language-server`). After installation, restart VSCode to enable improved syntax highlighting and in-editor reporting of compilation errors.

*The Language Server is in early development and may occasionally hang after crashes. In such cases, please restart VSCode.*

## Using mimium in Your DAW

To write synths and effects with mimium inside your DAW, install **Mimium Audio Plugin** for macOS or Windows. It includes the mimium library, so you do not need to install mimium separately. See the [Audio Plugin](../../audio_plugin/) page for downloads and instructions.

## Manual Installation

You can download the latest binary from the [GitHub Release](https://github.com/mimium-org/mimium-rs/releases) page. Extract the archive and copy all of its contents to an appropriate location (for macOS/Linux, `~/.mimium` is recommended). If you choose another location, copy the `lib` directory to `~/.mimium/lib`, where mimium looks for the standard library.

Keep the plugin files, such as `libmimium_midi` and `libmimium_symphonia` (`mimium_midi.dll` and `mimium_symphonia.dll` on Windows), in the same directory as `mimium-cli`. They provide MIDI input and audio file loading. Do not combine them with `mimium-cli` of another release: plugins built for v4.1.5 or older do not work with v4.2.0.

## Installation Directory

When installed via the VSCode extension, mimium's command-line tools, libraries, and sample files are located in the `.mimium` directory under the user's home directory (on Windows, `%HOME%`; on macOS or Linux, `~`). When including external files, mimium will first look in `~/.mimium/lib`, so make sure your libraries are installed in this location.

## Running from the Terminal

You can also use mimium from the command line by running `mimium-cli`. To use it, ensure that `~/.mimium` is included in your PATH.

For macOS, open the `~/.zshrc` file and add the following line:

```
export PATH="$PATH:$HOME/.mimium"
```

After saving, restart your terminal.

If everything is set up correctly, you can view the help with the following command:

```
mimium-cli --help
```

Create a file named `hello.mmm` in your current directory, copy the code above, and save it.

Now, try running the following command in the terminal (make sure your speaker volume is set appropriately). You should hear a 440Hz sine wave.

```
mimium-cli hello.mmm
```

Proceed to the [What is Sound Programming?](../makingsound/) page for a more detailed explanation of the syntax.