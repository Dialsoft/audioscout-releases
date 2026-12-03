# Audio Scout

**Keeps Microsoft Teams' sound on the speakerbar - not the monitor.** By Dialsoft LLC.

When a monitor wakes up or gets plugged in, Windows often moves the sound to the monitor's speakers, and the next
Teams call comes out of the wrong place (or nowhere). Audio Scout sits quietly near the clock, notices when Teams
starts, and puts the sound back on the speakerbar - unmuted and loud enough to hear. Made for people who don't want
to deal with sound settings, with a Diagnostics window for the technician who sets it up.

![Audio Scout](img/03_teams_open.png)

## Download

**[AudioScout.exe](https://github.com/Dialsoft/audioscout-releases/raw/main/AudioScout.exe)** - version 1.0.0, 0.6 MB, Windows 10 and 11 (64-bit).

Double-click it, pick the speakerbar (or click **Guess for Me**), then click **Keep Audio Scout Running on This PC**.
No administrator rights needed. Windows may show a blue "Windows protected your PC" box the first time: click
**More info**, then **Run anyway**.

For many PCs at once (RMM): `AudioScout.exe /install /silent` - and `AudioScout.exe /uninstall /silent` to remove it.

SHA-256: `0bbed63a88a7b20f93f09951eeec664467ae8aa7a7ab3f3404d74c70f3ceefe7`

- **[User Guide](GUIDE.md)** · **[What's new](CHANGELOG.md)** · **[Explainer video](Audio-Scout-Explainer.mp4)**

© 2026 Dialsoft LLC, Marc Frega, Wharton NJ. Built with Claude by Anthropic.
