<h1 align="center">Spitfire Audio Originals Cinematic Soft Piano - Felt Grand Plug-in for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Spitfire Audio Originals Cinematic Soft Piano - felt piano VST, cinematic piano plug-in, soft grand library, film scoring piano</i></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Originals Cinematic Soft Piano on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install on Windows 10/11</h2>

<p align="center">
  <a href="https://yuan-goel07.github.io/spitfire-audio-originals-cinematic-soft-piano/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a second room mic position with independent level and stereo width controls in the Mixer panel.
* Fixed a noise layer pop that occurred when switching mic positions during playback.
* Improved sample streaming so the first note after loading the instrument plays without a delay.
* Lowered the disk footprint of the installed library by recompressing the release samples.
* Removed the legacy 32-bit VST2 build from the installer package.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.4.0 | 2026-02-18 | Room mic position, noise layer fix, faster first note |
| 2.3.1 | 2025-11-04 | Pedal noise level, installer repair, crash on close |
| 2.3.0 | 2025-08-22 | Adjustable noise layer, close mic tweaks, UI scaling |
| 2.2.0 | 2025-05-13 | VST3 support, undo for mic levels, smoother fades |
| 2.1.2 | 2025-01-29 | Round-robin fix, HiDPI meters, smaller library |

## Core features

* Felt-damped grand piano samples recorded with close and room microphone positions.
* Adjustable noise layer that blends mechanical key and pedal noise into the signal.
* Two mic positions mixable in real time with independent level and pan controls.
* Velocity response mapped across soft to moderately loud playing, tuned for quiet film cues.
* Runs as a VST3 plug-in inside any Windows 10 or 11 host that supports VST3.
* Built-in reverb with size, decay and mix controls for matching score room tone.
* Sample library installs to a user-selectable drive through the Spitfire Audio app.
* MIDI CC mapping for expression, dynamics and mic mix stored per project.

## Migration from previous versions

Version 2.4 keeps the same library folder structure and preset format as 2.3, so existing projects open without reloading samples. The one breaking change is the removal of the 32-bit VST2 build, which means any host still running 32-bit plug-ins must switch to the 64-bit VST3. Mic position settings saved in 2.2 and earlier are read and converted automatically on first load.

Before upgrading, back up your presets folder under Documents\Spitfire Audio\Originals Cinematic Soft Piano and note any custom mic levels you rely on. Run the new installer from the Spitfire Audio app, let it verify the library, then open one existing project to confirm the mic mix carried over. If you kept a copy of the old library on a second drive, remove it after the first successful session to avoid duplicate entries in the plug-in browser.

## FAQ

### Can I load the felt grand on more than one computer?

The library license covers installation on two machines owned by the same user, managed through the Spitfire Audio app login.

### Does the noise layer follow MIDI velocity?

Yes, key noise scales with velocity by default, and the Noise knob sets the overall ceiling for both key and pedal noise.

### Which host formats are supported on Windows?
​
The installer ships a 64-bit VST3 only. It loads in Cubase, Nuendo, Reaper, Studio One, Ableton Live, FL Studio and other VST3 hosts.

### Can I move the sample library to another drive after installation?

Use the relocate option in the Spitfire Audio app, point it at the new folder, and the plug-in will find the samples on next launch.

## Notes

Spitfire Audio and Originals are trademarks of Spitfire Audio Holdings Ltd. This page describes the Windows plug-in release and is not affiliated with or endorsed by the vendor. Sample library content remains subject to the Spitfire Audio end user license agreement.

<!-- m:867b28444d -->

