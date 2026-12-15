<h1 align="center">Cinesamples Cineperc Core - Orchestral Percussion Sample Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1f6feb?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>
​
<p align="center"><i>Cinesamples Cineperc Core - orchestral percussion library, film scoring samples, cinematic percussion, Windows sampler library</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cinesamples Cineperc Core on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 One-Click Setup</h2>

<p align="center">
  <a href="https://clientrockworks.github.io/cinesamples-cineperc-core/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added support for the new 32-bit float WAV content set, reducing quantization noise on sustained timpani rolls.
* Fixed an issue where the mallet selector in the Snare & Mallet panel failed to persist between sessions.
* Improved disk streaming performance for the Timpani and Bass Drum patches on NVMe drives.
* Removed the legacy 44.1 kHz content folder from the default library path in favor of the unified 48 kHz set.
* Updated the bundled Kontakt instrument shell to 7.10.5, fixing a crash when reloading mapped keyswitches.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4 | 2026-04-18 | Timpani roll fixes, mallet selector persistence, 48 kHz default path |
| 2026.2 | 2026-02-09 | Bass drum velocity layers, new stereo mic positions, installer cleanup |
| 2026.1 | 2026-01-14 | Additive snare patch, cymbal choke mapping, 44.1 kHz deprecation notice |
| 2025.6 | 2025-11-03 | Tambourine round robins, tom tuning control, content path migration |
| 2025.4 | 2025-09-22 | Initial Cineperc Core content set, articulation browser, mic mixer |

## Core features

* Covers orchestral percussion sections including timpani, bass drum, snare, cymbals, mallet instruments, and accessory percussion.
* Multi-microphone positions per instrument with an in-instrument mixer for blending close and room pairs.
* Velocity-based dynamic layers and round robins for natural repetition behavior across hits.
* Articulation browser for switching strokes, rolls, chokes, and mallet types from a single panel.
* Per-instrument tuning and envelope controls for matching pitch and tail length to a score.
* 48 kHz content set with 32-bit float option for headroom on low-level detail.
* Keyswitch mapping and MIDI learn for controller reassignment without editing instrument files.
​
## Migration from previous versions
​
The 2026.4 release drops support for the legacy 44.1 kHz content folder and the old instrument shell; projects that reference those sample paths will load with missing files until they point at the new 48 kHz set. Any custom keyswitch maps saved under the previous instrument format need to be re-exported, since the mapping file layout changed.

Before upgrading, back up your Cineperc Core content directory and export any saved keyswitch maps to a separate folder on Windows. Run the 2026.4 installer, let it register the new 48 kHz library path, then reopen each project and re-import your keyswitch maps through the instrument's mapping menu. Keep the old content folder until every project loads cleanly.
​
## FAQ

### Can I keep my 44.1 kHz content alongside the 48 kHz set?
Keep it installed outside the default library path if needed for old projects, but the 2026.4 shell will not browse it automatically; load those projects through a manual path override in the instrument.

### Where are custom keyswitch maps stored after the update?
They moved to the user application data folder under the Cinesamples mapping subfolder instead of the library directory, so exported maps survive content reinstalls on Windows.

### Does the new instrument shell load older Cineperc Core patches?
Patches saved with the 2026.1 shell open in 2026.4, but they prompt once to convert the articulation layout; save as a copy before confirming so the original stays usable.

### Will the 48 kHz set increase my disk usage?
Yes, expect roughly 30 percent more space than the 44.1 kHz folder, and the 32-bit float option adds further; use the 16-bit set if space is tight.

## Notes

Cinesamples and Cineperc are trademarks of Cinesamples, Inc. Kontakt is a trademark of Native Instruments GmbH. This page documents the Windows distribution of Cineperc Core; content licensing and activation are handled through Cinesamples accounts.

<!-- m:10e4b0702c -->

