<p align="center">
  <img src="Captures/Studio_Kozak.png" width="500">
</p>

<h1 align="center">GRISTLEIZER</h1>

LFO-driven dirty tremolo/filter, built to add grit and movement to pretty much anything.

<p align="center">
  <img src="Captures/GRISTLEIZER.png" alt="GRISTLEIZER">
</p>

---

<p align="center">
  <strong>
    <a href="https://github.com/studiokozak/GRISTLEIZER/releases/latest">
      Download Latest Release
    </a>
  </strong>
</p>

## What is it?

The name comes from a very particular piece of gear, **the Gristleizer**. It was a homemade effects unit built by Chris Carter of Throbbing Gristle in the late 1970s, based on a circuit designed by a then-teenage Roy Gwinn and published in *Practical Electronics* magazine. It combined an LFO with a switchable VCA or VCF stage. Throbbing Gristle used it on just about everything, guitars, synths and even vocals, to get sounds ranging from pulsing tremolo to metallic ring-mod-like textures. It became one of the defining tools of early industrial music.

Gristleizer takes your signal and brings it to life with an LFO. It can modulate its **volume** (VCA mode, for a tremolo that has grit and bite rather than a squeaky-clean one), or a **resonant filter** that sweeps across frequencies (VCF mode, for sweeps that breathe).

It's built for guitar, synths, drums and vocals, anywhere you want organic movement instead of overly clean, digital-sounding modulation. The slightly dirty, imperfect character is intentional.

This plugin is a personal, independent reinterpretation of that effect. It's not an emulation of, or affiliated with, any official Gristleizer hardware, Throbbing Gristle, Chris Carter, or Roy Gwinn. Think of it as one more instrument inspired by that idea, built from scratch.

## What's new in version 2.1

- The **SAVE** button is replaced by a **☰** menu with **Overwrite**, **Save As...** and **Preset Manager**, so you can no longer overwrite a preset by accident
- When the plugin is switched off, the display now goes properly dark

## What's new in version 2.0

- **A brand-new interface**, styled like a piece of rack hardware, with a resizable window
- **A RATE display** that shows the speed in Hz or the note value, set with the **◀ ▶** buttons
- **A display that shows the name and value** of each control you touch
- **Input and output meters**, with clip lights
- **A preset manager** with folders, A/B comparison and 8 factory presets
- **A Linux version** (VST3 and LV2)
- The small click you could hear when inserting the plugin or moving the **BIAS** knob is gone

Your songs made with version 1.0 open with all their settings. The **SPEED** knob is gone, and the speed is now set with **RATE**.

## Installation

1. Download the archive for your system.
   - **macOS**: `Gristleizer-2.1.0-macOS.zip` (`Gristleizer.vst3`, and `Gristleizer.component` for AU)
   - **Windows**: `Gristleizer-2.1.0-Windows.zip` (`Gristleizer.vst3`)
   - **Linux**: `Gristleizer-2.1.0-Linux.zip` (`Gristleizer.vst3` and `Gristleizer.lv2`)
2. Unzip the downloaded archive.
3. Copy the files into your system's plugin folder.

   | OS | Format | Folder |
   |---|---|---|
   | macOS | VST3 | `/Library/Audio/Plug-Ins/VST3/` |
   | macOS | AU | `/Library/Audio/Plug-Ins/Components/` |
   | Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
   | Linux | VST3 | `~/.vst3/` |
   | Linux | LV2 | `~/.lv2/` |

4. Restart your DAW and rescan plugins if needed (often automatic).

If you are updating from an earlier version, replace the old files with the new ones in the same folder, so that your DAW does not find two copies.

## macOS Security

Gristleizer is built as a Universal Binary and supports both Intel and Apple Silicon Macs. It is not signed with an Apple developer certificate, so depending on your macOS security settings, you may need to authorize the plugin manually the first time it is loaded, in **System Settings → Privacy & Security → Allow Anyway**.

If macOS blocks the plugin or your DAW doesn't see it, it's likely stuck in quarantine (macOS flags anything downloaded from the internet this way). To clear it, open Terminal and run the line for the format you installed.

```bash
xattr -cr "/Library/Audio/Plug-Ins/VST3/Gristleizer.vst3"
xattr -cr "/Library/Audio/Plug-Ins/Components/Gristleizer.component"
```

Then restart your DAW.

## Controls

All knobs work the same way.
- **Drag up or down** to turn a knob, and **hold Shift** for fine adjustment
- Use the **mouse wheel** over a knob to change it step by step
- **Double-click** a knob to type a value (Enter to confirm, Esc to cancel)
- **Cmd-click** (Mac) or **Ctrl-click** (Windows, Linux) a knob to reset it

When you touch a control, its name and value appear for a moment in the display in the middle of the panel.

**IN / OUT** are the input and output level meters, left and right. The top light turns red if the signal clips and stays on. Click the meter to reset it.

**Mode** chooses what the LFO moves. Click the button, or click directly on the light of the mode you want.
- **VCA** is a tremolo with grit. The volume pulses to the LFO, with asymmetric saturation giving it an organic, germanium-like character rather than a squeaky-clean digital tremolo.
- **VCF** is a filter that breathes. A resonant filter sweeps across frequencies in time with the LFO, for textures that move and evolve.

**Waveform** is the shape of the LFO, the "personality" of the movement. Click one of the four pictures around the knob, or turn the knob. The **LFO** light blinks with the movement.
- **Triangle** gives a smooth, even back-and-forth
- **Ramp** rises gently and drops sharply, for a more rhythmic/percussive feel
- **Pulse** is all-or-nothing, for a gate/chop effect
- **Skew** is an asymmetric triangle, more organic and less predictable

**Rate** is the LFO's speed, from very slow (0.02 Hz, one cycle every 50 seconds) to well into audible frequencies (115 Hz, for ring-mod/robotic-style effects). The display shows the speed in Hz, or the note value when Sync is on.
- Click **◀** or **▶** (ADJUST) to change the speed step by step, and hold the button to go faster and faster
- The **mouse wheel** over the display or the buttons also works
- **Double-click** the display to type a speed in Hz, or **Cmd/Ctrl-click** it to go back to 4 Hz

**Sync** locks the LFO's speed to your track's tempo. **FREE** lets you set the speed in Hz. **BPM** follows the tempo, and ◀ ▶ then choose the rhythmic division, from **1/1** to **1/32T** (T for triplet). Handy for an effect that always stays rhythmically locked in, even when the tempo changes.

**Spread** sets how the two stereo channels move relative to each other.
- **Linked** moves both channels together
- **Stereo** adds a slight offset for a wider effect
- **Ping-Pong** uses a full offset, alternating left and right

**Depth** is the intensity of the modulation. All the way up, it moves a lot (silence on each cycle in VCA mode, full filter sweep in VCF mode). Pulled back, it's more subtle.

**Bias** shifts the effect's behavior. In VCA mode, turning it up keeps the volume from dropping as low and adds more grit and saturation, while turning it down makes the dips deeper and choppier. In VCF mode, it shifts the whole filter sweep lower or higher, by up to two octaves.

**Gain**, **Output** and **Mix** set the input gain from −12 to +24 dB (push harder for more grit), the output level from −24 to +12 dB, and the dry/wet blend.

**Power** turns the effect on or off, to compare with your original sound.

## Presets

<p align="center">
  <img src="Captures/GRISTLEIZER_Presets.png" alt="Preset manager">
</p>

The **preset bar** at the top of the window gives quick access to your presets.
- **◀** and **▶** load the previous or next preset
- Click the **preset name** to open or close the preset manager. An asterisk (**\***) means you changed the settings since loading it.
- The **☰** button opens a small menu. **Overwrite** saves your changes into the current preset and names it, so you always know what you replace (it is greyed out for a factory preset). **Save As...** saves a new preset, and **Preset Manager** opens or closes the manager.
- **A** and **B** hold two sets of settings to compare two ideas, and **A>B** (or **B>A**) copies the current settings to the other side

The **preset manager** opens over the panel.
- **Factory** holds the 8 factory presets (read-only), **Unsorted** the presets you saved outside of any folder, then come your own folders (**New**, **Rename**, **Delete**)
- **Double-click** a preset to load it (or select it and press Enter), and **drag** it onto a folder to move it
- **Save**, **Save As...**, **Rename** and **Delete** manage the selected preset (click Delete twice to confirm)
- **Show in Finder** (Show in Explorer on Windows, Show Folder on Linux) opens your preset folder
- **Esc** or **✕** closes the manager

The **Output** level and the **Power** button are not saved in presets, so your levels stay the same while you browse.

| Factory preset | What it does |
|---|---|
| **Init** | The starting point, a classic tremolo at 4 Hz |
| **Slow Tremolo** | A gentle, steady tremolo |
| **Ping-Pong Pulse** | Choppy pulses bouncing between left and right |
| **Gated 1/16** | A hard rhythmic gate in 16th notes, locked to the tempo |
| **Filter Sweep** | A slow, wide filter sweep that breathes |
| **Synced Wah 1/8** | A wah-like filter in 8th notes, locked to the tempo |
| **Grit Drive** | A driven, gritty sound with a light, uneven wobble |
| **Ring Buzz** | A fast, buzzing modulation for metallic, robotic tones |

The factory presets also appear in your DAW's own preset menu.

Each preset is a small file and each folder a real folder on your computer, easy to back up or share.
- **macOS**: `~/Library/Audio/Presets/Studio Kozak/GRISTLEIZER`
- **Windows**: `%APPDATA%\Studio Kozak\GRISTLEIZER\Presets`
- **Linux**: `~/.config/Studio Kozak/GRISTLEIZER/Presets`

In Reaper, your keys may go to Reaper instead of Gristleizer when you type a value or a preset name. To fix this, click the **+** button at the top of the plugin window and choose **Send all keyboard input to plug-in**.

## Window size

Drag the bottom-right corner of the window to resize it, from 60 % to 200 %. Gristleizer remembers the size in your project.

## A few ways to use it

- **Guitar** in VCA mode with some Depth and a positive Bias → vintage tremolo with some bite
- **Synth/pad** in VCF mode, slow Rate, tempo-synced → a filter that breathes with the track
- **Drum bus** in VCA mode, Pulse waveform, Sync on → rhythmic gating effect
- **Guitar/synth in stereo**, Ping-Pong mode → movement that travels across the stereo field
- **High Rate** (into audible range) → stranger textures, ring-mod-like modulation

At high speeds, especially in VCF mode with a strong Depth, the sound can become harsh. Lower Depth or Mix to tame it.

## Requirements

- macOS 11+, Windows 10/11 (64-bit) or 64-bit Linux (built on Ubuntu 22.04)
- A DAW that supports VST3 (macOS, Windows, Linux), Audio Unit (macOS) or LV2 (Linux)
- Universal binary on macOS (Intel & Apple Silicon)

## License

Gristleizer is **free** for personal and commercial use. Please don't sell it, include it in another product or share the download elsewhere without asking first. The full terms are in `LICENSE.txt`, inside the download.

VST is a registered trademark of Steinberg Media Technologies GmbH.
