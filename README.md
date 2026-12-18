# Moth

Chorus, flanger and phaser in one plugin, with moths circling a lantern as its interface: every voice is a moth, and its place on the orbit is that voice's real LFO phase. 1–6 voices, rate 0.02–10 Hz, feedback from −95 to +95 % – push it high and the moths spiral into the flame and burn. Live response panel and 12 factory presets from LANTERN GLOW to DEATHS HEAD.

<img src="docs/screenshot.png" alt="Moth plugin window" width="720">

Free VST3 effect for Windows by [n-f.pro](https://n-f.pro/tools/moth/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 support or the Standalone x64 executable; Built with C++20 & JUCE · DSP unit test (dsp_test) in the repository.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/moth-vst/releases/tag/v0.1.0) (latest) | 2026-11-14 | [Moth-0.1.0-VST3.zip](https://github.com/niobiumface/moth-vst/releases/download/v0.1.0/Moth-0.1.0-VST3.zip) · [Moth-0.1.0-Standalone.exe](https://github.com/niobiumface/moth-vst/releases/download/v0.1.0/Moth-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/moth/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Moth-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Moth.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
