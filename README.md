<h1 align="center">Arturia V Collection 11 - Virtual Analog Synth Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7c3aed?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Arturia V Collection 11 - virtual synthesizer suite, analog emulation plugins, DAW instruments, VST3 synthesizer</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia V Collection 11 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Open Install Guide</h2>

<p align="center">
  <a href="https://peoliveira5720.github.io/arturia-v-collection-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added Augmented Yangtze and Augmented Mallets expansion patches to the Analog Lab preset browser within Collection 11.
* Fixed MIDI Learn mappings not persisting after reopening a project in Ableton Live 12 on Windows 11.
* Improved multi-core audio thread scheduling, reducing voice-stealing dropouts during 16-voice polyphonic patches.
* Removed the legacy 32-bit VST2 wrapper installer from the standalone package.
* Updated the Arturia Software Center dependency to version 2.9.1 with offline license activation support.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 11.2.1 | 2026-02-11 | MIDI Learn persistence fix, thread scheduling improvements, ASC 2.9.1 |
| 11.2.0 | 2026-01-07 | Augmented Yangtze and Mallets patches, preset browser filter rewrite |
| 11.1.2 | 2025-11-19 | Windows 11 24H2 audio driver fix, VST3 scanner stability |
| 11.1.1 | 2025-10-22 | Crash fix on project reload, CPU meter accuracy, 32-bit wrapper removal |
| 11.1.0 | 2025-09-30 | New Jun-6 V filter update, MIDI controller template refresh |
​
## Core features

* Ships with 30+ instrument emulations including Prophet V, Jupiter-8 V, and CS-80 V.
* Runs as VST3, AU, and AAX plugins inside major DAWs on Windows.
* Browse and layer all instruments through the Analog Lab standalone and plugin interface.
* Store and recall presets across projects with the in-app preset browser and tag filters.
* Assign hardware controllers through MIDI Learn with per-knob mapping and saving.
* Use standalone mode for live keys without a host DAW.
* Manage downloads, updates, and offline license activation through Arturia Software Center.

## Migration from previous versions

Version 11 drops the legacy 32-bit VST2 wrapper, so any project that references 32-bit instrument entries will need to reopen with the VST3 version. Settings and preset folders moved from the shared Arturia directory into a versioned `V Collection 11` subfolder, and the old shared location is no longer read on startup.
​
Run Arturia Software Center and let it update to 2.9.1 before upgrading, then install over the existing V Collection 10 installation. Your V Collection 10 presets are imported automatically on first launch; back up the `Documents\Arturia\Presets` folder beforehand, and confirm each instrument loads in your DAW after migration.

## FAQ

### Can I keep V Collection 10 installed alongside version 11?

Yes. Version 11 installs into its own program and plugin directories and uses a versioned settings folder, so both versions can be present on the same Windows machine. Your DAW plugin scanner will list them as separate entries.

### Which preset formats does the preset browser read?

The browser imports `.vcp` and `.lab` preset files and reads user tags stored in the Arturia preset database. Exported folders can be dropped into the user preset location and are scanned on the next browser refresh.

### Does MIDI Learn survive a project save and reopen?

Starting with 11.2.1, per-instrument MIDI assignments are written into the project state and restored when the DAW reopens the session. Assignments made in standalone mode are saved to the controller template instead.

### How are licenses activated without internet access?

Arturia Software Center 2.9.1 generates an offline request file that you transfer to a machine with internet access, then import the returned activation file back on the target PC. The procedure works for both single and multi-seat licenses.

## Notes

Arturia, V Collection, Analog Lab, and the instrument names referenced here are trademarks of Arturia SAS. Windows is a trademark of Microsoft Corporation. This page describes release information for the official Arturia product and is not affiliated with or endorsed by Arturia.

<!-- m:89e076f36d -->

