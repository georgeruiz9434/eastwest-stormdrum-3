<h1 align="center">Eastwest Stormdrum 3 - Cinematic Percussion Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Eastwest Stormdrum 3 - taiko ensemble library, cinematic drum samples, film scoring percussion, Kontakt instrument</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eastwest Stormdrum 3 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://georgeruiz9434.github.io/eastwest-stormdrum-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a 24-bit/96 kHz taiko ensemble patch recorded in the new Studio B room with six microphone positions.
* Fixed a voice-stealing bug that cut off low taiko hits during dense 16th-note ostinatos in the Performance menu.
* Improved disk streaming so multi-mic kits load from an SSD in roughly half the previous time.
* Added native support for the OPUS engine and re-authored all .ewi instruments to the new container format.
* Removed the legacy 32-bit VST2 build and the old Play 5 authorization panel from the installer.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Studio B taiko patches, OPUS engine support, faster SSD streaming |
| 2026.1 | 2026-01-14 | 96 kHz sample sets, ostinato voice fix, VST3 default |
| 2025.4 | 2025-11-06 | New frame drum round robins, mic mixer presets, installer cleanup |
| 2025.3 | 2025-09-22 | Repaired gong tails, MIDI learn mapping, library browser search |
| 2025.2 | 2025-07-30 | Bass drum velocity layers, purge unused samples, AU wrapper fix |

## Core features

* Ships with taiko ensembles, frame drums, gongs, and big cinematic hits mapped across velocity layers and round robins.
* Runs as a VST3, VST2, and standalone Windows application through the OPUS sample engine.
* Provides a multi-microphone mixer with per-position level, pan, and room reverb sends.
* Includes built-in articulation switching for center, rim, stick, and mallet hits per kit.
* Supports MIDI learn and host automation for every mixer channel and articulation slot.
* Streams samples from disk with a configurable preload buffer for low memory footprints.
* Bundles ready-made ostinato patterns and tempo-synced performance loops in the Performance menu.

## Migration from previous versions

Version 2026.2 moves the library to the OPUS engine, so older Play 5 .ewi instruments are no longer loaded directly and the legacy 32-bit VST2 plug-in is gone. Existing projects that reference the old plug-in ID will need the instrument reinserted, and saved mixer settings from Play 5 are not read by OPUS. The standalone settings file also moved from the Documents folder to `%APPDATA%\Eastwest\Stormdrum3`.
​
Before upgrading, open the old standalone and export any custom mixer presets, then back up the `Documents\Eastwest\Stormdrum3` folder to a safe location. Run the 2026.2 installer, point it at the same sample drive, and use the Import Legacy Presets option in the OPUS settings panel to bring over mixer and articulation mappings. Reopen each project, replace the old plug-in instance, and reselect your patches.

## FAQ

### Does Stormdrum 3 still work inside older Play 5 projects?
No. Projects saved with the Play 5 plug-in will show a missing plug-in warning, so reinsert the OPUS version of Stormdrum 3 and reload your patches and mixer settings manually.

### Can I keep the 32-bit VST2 build alongside the new version?
The 2026.2 installer removes it. If you need 32-bit hosts, stay on 2025.4 and do not run the newer installer on that machine.

### Where are my custom mixer presets stored after the upgrade?
They live in `%APPDATA%\Eastwest\Stormdrum3\Presets`. Copy any exported Play 5 presets there, or use Import Legacy Presets in the OPUS settings panel.
​
### Does the new Studio B taiko kit require an extra download?
Yes. It ships as a separate content package through the Eastwest Installation Center and adds roughly 9 GB to the library size.

## Notes

Eastwest, Stormdrum, OPUS, and Play are trademarks of Eastwest Sounds, Inc. Windows is a trademark of Microsoft Corporation. This page documents release history for the Windows edition and is not affiliated with or endorsed by Eastwest Sounds.

<!-- m:256addf015 -->
