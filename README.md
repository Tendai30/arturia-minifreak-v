<h1 align="center">Arturia Minifreak V - Hybrid Synth Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Arturia Minifreak V - FM synthesis, virtual analog oscillators, 16-step sequencer, DAW plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Minifreak V on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://tendai30.github.io/arturia-minifreak-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a sixth FM operator mode and a dedicated Operator Mix control in the Oscillator panel for stacked six-operator patches.
* Fixed step jumps and note-off glitches in the 16-step sequencer when the host tempo changes mid-pattern.
* Improved voice allocation during arpeggiator runs, lowering CPU load by roughly 12% at high polyphony settings.
* Redesigned the preset browser with a search field, tag filters, and drag-to-reorder on favorite lists.
* Updated the VST3 wrapper and in-app welcome dialog to version 7.4 of the bundled UI framework.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.1.4 | 2025-06-18 | Six-operator FM mode, sequencer timing fixes, preset browser filters |
| 2.1.2 | 2025-04-02 | Arpeggiator CPU tuning, VST3 wrapper update, minor UI fixes |
| 2.1.0 | 2025-02-11 | New virtual analog oscillator waveforms, MIDI learn rewrite |
| 2.0.7 | 2024-12-09 | Host automation fixes, preset compatibility, crash on rare audio devices |
| 2.0.5 | 2024-10-21 | Envelope latch option, smoother wavetable interpolation, localization fixes |

## Core features

* 6-operator FM synthesis with selectable operator routing and feedback amounts.
* Virtual analog oscillators with sawtooth, square, triangle, and pulse waveforms.
* 16-step sequencer with variable step lengths and per-step parameter modulation.
* Standalone application, VST3, and AAX plugin formats for Windows DAWs.
* Analog-style modulation matrix with envelope, LFO, and voice sources.
* Polyphonic 32-voice engine with unison mode and per-voice pitch spread.
* Preset browser with tag filtering, favorites, and MIDI program change support.
* MIDI learn and host automation for every front-panel parameter.

## Migration from previous versions

Version 2.1 keeps the same preset file format (.minifreak) introduced in 2.0, so patches saved in 2.0.x load without conversion. Settings moved from the Documents folder to `%APPDATA%\Arturia\Minifreak V`, and the old location is read once during first launch so existing MIDI mappings and favorites carry over. The legacy 2.0 standalone audio configuration is not imported and must be reselected in the new Settings panel.

To upgrade, quit any open DAW and the standalone app, then run the 2.1.4 installer and allow it to replace the previous installation. Let the first launch finish scanning presets and copying settings from the old folder before opening a DAW project, then confirm your MIDI learn mappings in the Settings panel. If you keep custom presets in a shared folder, back up that folder before reinstalling.

## FAQ
​
### Does the update change how the sequencer syncs to the host?

Sequencer sync now uses the host timeline directly instead of internal clock polling, so patterns stay aligned when the tempo changes. Existing patterns load with the same step values.
​
### Can I run version 2.0 and 2.1 side by side?

No. Both versions register the same VST3 and AAX plugin IDs, so installing 2.1 replaces 2.0. Projects that only reference the 2.0 plugin should be updated before upgrading.

### How do I move my MIDI mappings to another Windows machine?

Copy the `%APPDATA%\Arturia\Minifreak V` folder from the source machine to the same path on the target machine, then start Minifreak V once. User presets stored elsewhere need to be copied separately.

### What happens to presets that use removed oscillator types?

No factory oscillator types were removed in 2.1, and all previously shipped presets are included with the update. User presets referencing custom wavetables continue to load from the original folder.

## Notes
​
Arturia and Minifreak V are trademarks of Arturia. This page describes the Windows release and is not affiliated with or endorsed by the manufacturer. Version details and dates reflect the shipped installer.

<!-- m:c1db6c100e -->

