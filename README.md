<h1 align="center">Eastwest Hollywood Solo Cello - Expressive Solo Cello Sampler for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Eastwest Hollywood Solo Cello - solo cello sample library, legato articulation, vibrato control, mic positions</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eastwest Hollywood Solo Cello on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Setup and Launch</h2>

<p align="center">
  <a href="https://dhruvdesign93.github.io/eastwest-hollywood-solo-cello/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-note vibrato depth curves in the Articulation Editor, drawable with the mouse or imported from CSV.
* Fixed a legato transition phase mismatch that appeared when switching between the Close and Main mic positions mid-phrase.
* Improved disk streaming so 24-bit sample sets load in roughly 30 percent less time on the first launch after a cold boot.
* Removed the legacy 32-bit VST2 wrapper from the Windows installer, leaving VST3 and AAX as the supported plugin formats.
* Updated the bundled convolution reverb IR set to version 4.2, adding two scoring-stage presets and correcting a high-frequency rolloff in the Hall tail.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | Vibrato depth curves, legato phase fix, VST2 removal |
| 2026.1 | 2026-01-14 | Mic position crossfade, faster cold-boot sample load |
| 2025.4.1 | 2025-11-03 | Hall IR rolloff fix, CSV articulation import |
| 2025.4 | 2025-10-21 | Added Sordino articulation, reworked browser tags |
| 2025.3.2 | 2025-09-09 | Fixed bow-change release tails, GUI scaling on 4K |
​
## Core features

* Plays a sampled solo cello with a controllable legato engine that responds to note overlap and velocity.
* Provides multiple microphone positions, including Close, Main, and Hall, with independent level and pan per position.
* Offers vibrato control with depth and rate mapped to the mod wheel and assignable MIDI CC.
* Ships sustained, staccato, spiccato, tremolo, and sordino articulations in one instrument patch.
* Supports VST3 and AAX plugin formats on Windows 10 and Windows 11, 64-bit hosts only.
* Includes a built-in convolution reverb with scoring-stage impulse responses and per-mic send levels.
* Allows articulation switching through keyswitches, MIDI CC, or the on-screen Articulation Editor.
* Streams samples from disk with a configurable preload buffer for low-latency playback.

## Migration from previous versions

Version 2026.2 drops the legacy 32-bit VST2 wrapper and moves articulation maps from the old `.hscmap` format to the new `.hscart` format under `Documents\Eastwest\Hollywood Solo Cello\Articulations`. Existing projects that referenced the VST2 plugin will need the VST3 version re-inserted, and any custom keyswitch layouts saved in `.hscmap` files will not load until converted.

Before upgrading, back up the `Documents\Eastwest\Hollywood Solo Cello` folder and export any custom articulation maps. After installing 2026.2, open the Articulation Editor and use File > Import Legacy Map to convert `.hscmap` files to `.hscart`; the converter preserves keyswitch ranges and CC assignments but discards per-note vibrato curves, which must be redrawn or re-imported from CSV.
​
## FAQ

### Can I load my old articulation maps after updating to 2026.2?

Yes, through File > Import Legacy Map in the Articulation Editor. The `.hscmap` to `.hscart` converter keeps keyswitch ranges and CC assignments, but per-note vibrato curves are not carried over.

### Which plugin formats does the current installer register on Windows?
​
Only 64-bit VST3 and AAX. The 32-bit VST2 wrapper was removed in 2026.2, so hosts that still rely on VST2 will need a VST3-capable version or a wrapper bridge.

### How do mic positions affect CPU and memory use?

Each active mic position streams its own sample set, so enabling all three positions increases both disk reads and RAM preload. Disable unused positions in the Mixer panel to reduce load.

### Does the mod wheel still control vibrato by default?

Yes. Depth is mapped to the mod wheel and rate to an assignable CC, and 2026.2 adds drawable per-note depth curves on top of that default mapping.

## Notes

Eastwest, Hollywood Solo Cello, and related marks are trademarks of Eastwest Sounds, Inc. Windows is a trademark of Microsoft Corporation. This page describes the Windows desktop release and is not affiliated with or endorsed by Eastwest Sounds.

<!-- m:b4ff03910f -->

