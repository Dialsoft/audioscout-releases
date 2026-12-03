## 1.1.0 (December 2026)
- Microphone: choose the microphone Teams should use (or click Guess for Me - it prefers the webcam's or speakerbar's microphone and never picks Stereo Mix). When Teams starts, Audio Scout makes it Windows' default and default communications microphone, unmutes it and raises its level to at least 50% - and keeps it while Teams is open.
- Test Microphone: say something, and Audio Scout plays it back on the speakerbar. If it heard nothing, it tells you to check the microphone's own mute button.
- Camera: choose the right camera (Guess for Me prefers a USB webcam and never picks the face sign-in IR camera). Windows has no default camera - Teams keeps its own choice - so Audio Scout warns when the chosen camera is unplugged or turned off, and Test Camera opens Windows' Camera app.
- Windows' camera and microphone privacy switches: if this person's switches are off, Teams gets a black picture or no microphone. Audio Scout turns them back on (a Settings option) and reports the whole-PC switch that needs an administrator.
- Diagnostics now lists speakers, microphones and cameras together, with privacy switches and which programs are using the camera or microphone right now.
- Hands Off covers everything: speaker, microphone and privacy switches.

## 1.0.0 (December 2026)
- First release: keeps Microsoft Teams' sound on the speakerbar instead of the monitor's speakers.
- Watches for Teams (new Teams and classic Teams) and switches Windows' Default Device and Default Communications Device to the speakerbar when Teams starts - and, by default, keeps it there while Teams is open, so a monitor waking up can't steal the sound mid-meeting.
- Unmutes the speakerbar and makes sure its volume isn't too low when Teams starts.
- Simple window for people who don't like computers: one status line, Fix My Sound, Play Test Sound and a big Hands Off button that stops Audio Scout changing anything until it's turned back on.
- Diagnostics window for testing and support: every playback device with its connection, kind, state, volume and defaults; test sound per device; Pretend Teams Just Started; a timed event list; Copy / Save Report.
- One file, no installer: "Keep Audio Scout Running on This PC" sets it up to start at every sign-in (no admin needed). AudioScout.exe /install /silent for RMM roll-outs.
- Every setting takes effect immediately; every button and box has a detailed tooltip. Keeps itself up to date from GitHub.
