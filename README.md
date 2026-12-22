# openBassSpace

Dual-band stereo field shaper and bass mono-maker audio plugin. Splits incoming audio at an adjustable Linkwitz-Riley crossover so low frequencies can be centered or driven while the upper band is widened, tilted, or decorrelated independently.

[Download latest release](https://github.com/alanmarcero/openBassSpace-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openBassSpace](docs/screenshots/preview.png)

## Features

openBassSpace processes stereo and mono audio with zero latency. It splits the signal with a Linkwitz-Riley crossover (24 dB/oct or 48 dB/oct) or an optional Side-only elliptical split so bass and highs can be shaped separately.

| Feature | Details |
| --- | --- |
| Crossover | 20 Hz to 500 Hz with selectable 24 dB/oct (LR4) or 48 dB/oct (LR8) slope and Side-only split mode |
| Bass width | 0% (mono) to 200% (wide) with automatic mono-sum makeup gain and a 35 Hz side anchor HPF when widened |
| Upper width and Stereoize | 0% to 200% upper-band width plus a 0% to 100% 4-stage allpass decorrelator that keeps bass centered |
| Sub level | -100% (bass cut to full removal) to +100% (mono-locked harmonic saturation and sub-octave reinforcement) |
| Upper tilt and Solo bass | -6.0 dB to +6.0 dB upper-band tilt shelf and low-band solo audition |
| Output and metering | -24.0 dB to +12.0 dB output trim, -0.10 dBFS true-peak ceiling guard, beat-synced stereo field visual, and 300 ms full-band and low-band phase correlation meters |
| Presets and workflow | 9 factory presets, searchable user presets with favorites, Undo/Redo, A/B compare, right-click MIDI CC (0-127), Value menu, and Lock Param |

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install (Windows x64):

1. Download `openBassSpace-VST3-Windows.zip` from the [latest release](https://github.com/alanmarcero/openBassSpace-releases/releases/latest) (an identical legacy alias `openMaster-VST3-Windows.zip` is also attached for older setups).
2. Extract `openBassSpace.vst3` into `C:\Program Files\Common Files\VST3`.
3. Rescan plugins in your DAW.

Standard plugin folders on other platforms (when using custom builds):

- macOS VST3: `~/Library/Audio/Plug-Ins/VST3` or `/Library/Audio/Plug-Ins/VST3`
- macOS AU: `~/Library/Audio/Plug-Ins/Components` or `/Library/Audio/Plug-Ins/Components`
- Linux VST3: `~/.vst3`

## Platform status

All plugins in this collection are in beta and can change significantly between releases. Windows x64 is the current prebuilt release target. Prebuilt macOS and Linux binaries are not kept up to date in GitHub releases yet. Source code is available at [alanmarcero/openBassSpace](https://github.com/alanmarcero/openBassSpace).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
