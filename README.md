<img src="icon.png" width="128" alt="">

# Game Sound Monitor

Hear your console in your headphones. It takes the audio from a USB capture card and plays it in the
headphones you choose, with a volume slider and a level meter. For macOS and Windows.

**Sponsored by [mubashirhussain.com](https://mubashirhussain.com) and [Mubashir Gaming](https://www.youtube.com/@mubashirgaming01).**

## Download

| System | File |
|---|---|
| macOS 14 or newer (Apple silicon and Intel) | [GameSoundMonitor-macOS.zip](https://github.com/mubashirhussainkhadim/game-sound-monitor-downloads/releases/latest/download/GameSoundMonitor-macOS.zip) |
| Windows 10 or 11, 64-bit | [GameSoundMonitor-Windows-x64.zip](https://github.com/mubashirhussainkhadim/game-sound-monitor-downloads/releases/latest/download/GameSoundMonitor-Windows-x64.zip) |

### First launch on macOS
1. Unzip and move *Game Sound Monitor* to Applications.
2. The app is not notarized by Apple, so the first launch is blocked. Open *System Settings → Privacy & Security* and choose **Open Anyway**.
3. Allow microphone access (macOS treats a capture card as a microphone).

### First launch on Windows
1. Unzip and run `GameSoundMonitor.exe`. Nothing else to install.
2. The exe is not code-signed, so SmartScreen may warn: **More info → Run anyway**.
3. If there is no sound, allow desktop apps to use the microphone in *Settings → Privacy & security → Microphone*.

The Windows version has not yet been tested with real audio hardware.

## Use

Pick the capture card under **Game sound**, your headset under **Headphones**, and press **Start**.
If the headphones will not start while the capture card and a webcam share one USB hub, plug the
headphones into a different USB port.

Third-party software: see [THIRD-PARTY.md](THIRD-PARTY.md).
