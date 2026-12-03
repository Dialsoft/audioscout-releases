## 1.0.0 (December 2026)
- First release: keeps Microsoft Teams' sound on the speakerbar instead of the monitor's speakers.
- Watches for Teams (new Teams and classic Teams) and switches Windows' Default Device and Default Communications Device to the speakerbar when Teams starts - and, by default, keeps it there while Teams is open, so a monitor waking up can't steal the sound mid-meeting.
- Unmutes the speakerbar and makes sure its volume isn't too low when Teams starts.
- Simple window for people who don't like computers: one status line, Fix My Sound, Play Test Sound and a big Hands Off button that stops Audio Scout changing anything until it's turned back on.
- Diagnostics window for testing and support: every playback device with its connection, kind, state, volume and defaults; test sound per device; Pretend Teams Just Started; a timed event list; Copy / Save Report.
- One file, no installer: "Keep Audio Scout Running on This PC" sets it up to start at every sign-in (no admin needed). AudioScout.exe /install /silent for RMM roll-outs.
- Every setting takes effect immediately; every button and box has a detailed tooltip. Keeps itself up to date from GitHub.
