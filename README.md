<h1 align="center">Mcdsp C670 V7 - Multi-Band Dynamics Processor for Windows 10/11</h1>

<p align="center"><i>A vintage-style multi-band compressor and limiter for mixing and mastering engineers working in VST3, AAX, and standalone hosts on Windows. This page documents the requirements, configuration paths, transport and processing modes, keyboard shortcuts, CLI flags, and known Windows 10/11 quirks of the C670 V7 build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Mcdsp C670 V7 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://totaylor90.github.io/mcdsp-c670-v7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Mcdsp C670 V7 is a multi-band dynamics plug-in and standalone host loader that applies vintage-style compression and level control across three frequency bands. It runs inside common Windows DAWs or as a lightweight offline renderer through the supplied helper binary.

### What It Does

The processor splits the incoming signal into low, mid, and high bands with adjustable crossovers, then applies independent threshold, ratio, attack, release, and makeup gain per band before summing back to a single stereo or M/S bus. A program-dependent auto-release curve keeps glue consistent on sustained material.

### Who It Is For

Mixing engineers using VST3/AAX hosts, mastering engineers who need bus-level limiting, and sound designers who prefer a standalone render path. It assumes familiarity with gain staging and crossover interaction.

### What Ships in the Build

The installer deploys the VST3 plug-in, the AAX plug-in, the standalone `c670cli.exe` renderer, factory presets, and the license manager. Presets are grouped by bus type (drum, vocal, mix, master).

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core x64, SSE4.2 | 8-core x64, AVX2 |
| RAM | 8 GB | 16 GB |
| Display | 1280x720, 100% scaling | 1920x1080, 125% scaling |
| Storage | 500 MB free on system drive | 1 GB free SSD |
| Host | VST3 or AAX 64-bit host | Host with sidechain bus support |

## Key Features

* **Three-band split** , divides the signal with Linkwitz-Riley crossovers at 100 Hz to 8 kHz and sums bands phase-coherently.
* **Per-band dynamics** , sets threshold, ratio, attack, release, and makeup independently for each band.
* **Program-dependent release** , adapts recovery time to signal density for steadier bus control.
* **M/S and stereo modes** , processes mid and side channels with separate gain and detector options.
* **Offline render** , exports processed files through the helper binary without opening a DAW.
* **Preset library** , ships with grouped factory presets for drums, vocals, mix bus, and master bus.
* **Sidechain input** , accepts an external key signal on hosts that expose a sidechain bus.
* **A/B compare** , stores two full parameter states for instant switching during sessions.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\McDSP\C670\settings.json` | Global plug-in settings, UI scale, and mode defaults |
| `%APPDATA%\McDSP\C670\keymap.json` | User keyboard shortcut overrides |
| `%LOCALAPPDATA%\McDSP\C670\logs\` | Rolling log files for the standalone and helper binary |
| `%LOCALAPPDATA%\McDSP\C670\Presets\` | User-saved presets, drop-in compatible with factory format |
| `%PROGRAMDATA%\McDSP\C670\License.cfg` | Machine-wide license and activation state |
| `%PROGRAMDATA%\McDSP\C670\Factory\` | Read-only factory presets and crossover tables |

| Setting | Default | Notes |
| --- | --- | --- |
| `ui.scale` | `auto` | Values: `auto`, `100`, `125`, `150`, `200`. |
| `engine.oversampling` | `1x` | Options `1x`, `2x`, `4x`. Higher values add latency. |
| `engine.crossoverMode` | `linkwitzRiley` | Fixed per algorithm; affects band sum only. |
| `updates.channel` | `stable` | Switch to `beta` to opt into preview builds. |
| `telemetry.enabled` | `false` | Anonymous usage counters, opt-in only. |
| `logging.level` | `info` | Values: `error`, `warn`, `info`, `debug`, `trace`. |
| `sidechain.source` | `host` | Set to `none` to disable external key input. |

## Engine Comparison

| Mode | Latency (samples @ 48k) | CPU (8-core, single instance) | Oversampling | Best for |
| --- | --- | --- | --- | --- |
| Real-time VST3 | 0 | 3 to 5 % | 1x | Tracking and mix sessions |
| Real-time VST3 2x | 64 | 7 to 10 % | 2x | Mastering touch-ups |
| Real-time VST3 4x | 128 | 14 to 20 % | 4x | Critical bus limiting |
| Standalone offline | n/a | 40 to 60 % burst | up to 4x | Batch rendering with `c670cli` |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Toggle A/B compare | `Alt` + `B` |
| Copy current band settings to all bands | `Ctrl` + `Shift` + `C` |
| Paste band settings | `Ctrl` + `Shift` + `V` |
| Bypass plug-in (host-permitting) | `Ctrl` + `B` |
| Reset selected band to defaults | `Ctrl` + `R` |
| Link all bands for linked edits | `Alt` + `L` |
| Save preset to user library | `Ctrl` + `S` |
| Open preset browser | `Ctrl` + `P` |
| Show/hide meters overlay | `Ctrl` + `M` |
| Open settings dialog | `Ctrl` + `,` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--input` | file path | Source WAV/AIFF to process offline. |
| `--output` | file path | Destination file for rendered audio. |
| `--preset` | preset name | Loads a factory or user preset by name. |
| `--oversample` | `1`\|`2`\|`4` | Sets oversampling factor for the render. |
| `--sidechain` | file path | Optional external key file for detection. |
| `--format` | `wav`\|`aiff`\|`flac` | Output container format. |
| `--bitdepth` | `16`\|`24`\|`32` | Output bit depth. |
| `--log-level` | `error`\|`info`\|`debug` | Verbosity for the helper binary log. |

```bash
c670cli.exe --input "C:\Mixes\stem_bus.wav" --output "C:\Mixes\stem_bus_c670.wav" --preset "Master Bus Glue" --oversample 2 --format wav --bitdepth 24
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Render completed without warnings. |
| `2` | Input file could not be decoded. |
| `3` | Preset not found in factory or user library. |
| `4` | License or activation check failed. |
| `5` | Output path not writable or disk full. |

## Troubleshooting

### Plug-in not listed in DAW after install

The VST3 scan often finishes before the plug-in file is unlocked by antivirus.

1. Confirm `C670.vst3` exists under `C:\Program Files\Common Files\VST3\McDSP\`.
2. In the host, run a forced rescan from the plug-in manager.
3. Add the McDSP VST3 folder to the host's scan path explicitly.
4. Temporarily exclude the folder in Windows Defender and rescan.

### Crackling or dropouts during playback

Usually caused by 4x oversampling plus a small buffer.

1. Set `engine.oversampling` to `1x` or `2x` in `settings.json`.
2. Raise the host buffer to 256 or 512 samples.
3. Disable sidechain routing if the host is already taxing the CPU.
4. Check `%LOCALAPPDATA%\McDSP\C670\logs\` for dropped-frame warnings.

### UI renders at wrong scale on high-DPI displays

Confirm `ui.scale` is not pinned to an integer that does not match monitor DPI.

1. Set `ui.scale` to `auto` and restart the host.
2. Set Windows per-monitor scaling to 100% for the display running the host.
3. If host is DPI-unaware, enable compatibility override for system scaling.
4. Re-open settings dialog to confirm the new value persisted.

### Offline render fails with exit code 3

The named preset was renamed or is from a newer build.

1. List presets with `c670cli.exe --list-presets` (see build help).
2. Match the exact case-sensitive preset name in `--preset`.
3. Copy the preset into `%LOCALAPPDATA%\McDSP\C670\Presets\` if it is user-made.
4. Re-run with `--log-level debug` and inspect the log for the resolved name.

## FAQ

### Does C670 V7 support Mid/Side processing on the master bus?

Yes. The M/S mode is available in both the VST3 and AAX builds, and the same mode is selectable for offline renders through `--preset` settings that include an M/S flag.

### Can I run the standalone renderer without a DAW open?

Yes. `c670cli.exe` is installed alongside the plug-ins and requires only a valid license entry under `%PROGRAMDATA%\McDSP\C670\License.cfg` to process files.

### Why does CPU usage differ between my two hosts?

Oversampling, sidechain routing, and per-band link settings are stored per host session, not globally. A host that loads 2x oversampling by default will use roughly twice the CPU of one loading 1x.

## Notes

Mcdsp, C670, and the McDSP logo are trademarks of McDSP, Inc. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page documents the C670 V7 build only. Refer to the shipped release notes for behavior changes in later versions.