# Audio Scout - User Guide

**Audio Scout makes sure Microsoft Teams uses the right speaker, microphone and camera - the speakerbar, not the
monitor.** By Dialsoft LLC. Windows 10 and 11.

*(The pictures in this guide come from a test PC whose only sound devices are virtual cables, so the device names
look like "CABLE In 16 Ch (VB-Audio Virtual Cable)", and it has no camera. On a real desk you'll see names like
"Speakers (Dell AC511 USB SoundBar)", "Microphone (Logitech BRIO)" and "DELL P2422H (NVIDIA High Definition Audio)".)*

- [The problem it solves](#the-problem-it-solves)
- [For the person at the desk](#for-the-person-at-the-desk)
- [Hands Off - when you want Audio Scout out of the way](#hands-off)
- [Setting up a PC (for the technician)](#setting-up-a-pc)
- [The microphone](#the-microphone)
- [The camera](#the-camera)
- [Diagnostics - testing and troubleshooting](#diagnostics)
- [Settings](#settings)
- [Rolling it out with an RMM tool](#rolling-it-out-with-an-rmm-tool)
- [Questions and answers](#questions-and-answers)

---

## The problem it solves

Most monitors have small built-in speakers, and their sound travels over the HDMI or DisplayPort video cable.
When a monitor wakes up, is turned on, or is plugged in, Windows often decides that **it** is the new
place for sound to go. The next Teams call then comes out of a monitor that may be muted, turned all the way down,
or has no speakers worth hearing - and the person at the desk has no idea why. Microphones get mixed up the same way
(a headset plugged in once, a webcam swapped), and Windows' privacy switches can quietly block the camera or the
microphone altogether.

Audio Scout fixes this on its own:

1. It sits quietly near the clock (the "system tray").
2. When Teams starts, it makes the **speakerbar** Windows' default speaker, and the chosen **microphone** Windows'
   default microphone - both the *Default Device* and the *Default Communications Device*, which is the one Teams
   often uses.
3. It turns their mute off and makes sure the speaker volume (20%) and microphone level (50%) aren't too low.
4. It checks the chosen **camera** is plugged in and working, and turns Windows' camera and microphone privacy
   switches back on if they're off.
5. While Teams stays open, if anything moves the sound or the microphone elsewhere, Audio Scout moves it back within
   a couple of seconds.

When Teams is closed, Audio Scout leaves things alone (you can change that in [Settings](#settings)).

---

## For the person at the desk

You don't need to do anything - Audio Scout works by itself. If you want to look at it, double-click its icon near
the clock, or open **Audio Scout** from the Start menu.

![The main window when everything is right](img/03_teams_open.png)

The big line at the top tells you how things are:

| Color | What it means |
|---|---|
| **Green** check | The speakerbar (and microphone and camera, if chosen) are ready. All good. |
| **Blue** note | Teams is closed. Audio Scout is waiting, and will switch when Teams opens. |
| **Orange** ! | Something needs attention - the speakerbar, microphone or camera is unplugged, or Windows is blocking the camera or microphone. |
| **Gray** pause | Hands Off is on - Audio Scout isn't changing anything. |

The icon near the clock uses the same colors.

The four big buttons:

- **Fix My Sound** - puts everything right, now: speakerbar and microphone as Windows' defaults, unmuted, loud
  enough, and Windows' camera / microphone privacy switches back on. Use it any time Teams can't be heard, can't
  hear you, or shows no picture.
- **Test Speaker** - plays a short "ding-dong" on the speakerbar so you can check that you hear it.
- **Test Microphone** - when the button says **Speak now...**, say something for a few seconds. Audio Scout then
  plays it back on the speakerbar so you hear how you sound.
- **Hands Off** - see the next section.

![Test Microphone: speak now](img/09_mic_test.png)

If the microphone test hears nothing, Audio Scout says so. Many headsets, webcams and speakerbars have their own
mute button or light - no program can change that one, so check it first.

![The microphone test heard nothing](img/10_mic_silent.png)

Closing the window (the X) doesn't stop Audio Scout; it keeps working near the clock.

---

## Hands Off

**Hands Off** tells Audio Scout to stop changing *any* settings - speaker, microphone or privacy switches. Use it if
something isn't right and you want Audio Scout out of the way - for example while a technician works on the PC, or if
you're using headphones on purpose.

![Hands Off is on](img/04_hands_off.png)

- Click **Hands Off** in the window, or right-click the icon near the clock and choose **Hands Off**.
- The status turns gray and the icon near the clock turns gray.
- It **stays off** - even after the PC restarts - until someone clicks **Turn Back On**.
- If you'd rather it turn itself back on after a while, set *"Hands Off ends by itself after (hours)"* in Settings.
- **Fix My Sound** still works while Hands Off is on (just that once - you asked for it). The tests always work.

---

## Setting up a PC

1. Download **AudioScout.exe** and double-click it. (Windows may show "Windows protected your PC" the first time:
   click **More info**, then **Run anyway**.)
2. In the **Setup** box, choose the **speakerbar** from the list - or click **Guess for Me**. Devices marked
   *(monitor / TV)* are the monitors' own speakers: those are the ones to avoid.
3. Choose the **microphone** (optional) - or click **Guess for Me**.
4. Choose the **camera** (optional) - or click **Guess**.
5. Click **Test Speaker**, **Test Microphone** and **Test Camera**.
6. Click **Keep Audio Scout Running on This PC**. That's it.

![First run - not set up yet](img/01_first_run.png)

"Keep Audio Scout Running on This PC" copies the program into the person's own programs folder
(`%LOCALAPPDATA%\Programs\Audio Scout`), starts it quietly at every sign-in, adds it to the Start menu and to Windows'
**Installed apps** list. It doesn't need administrator rights. It's set up *per Windows user*: on a PC that several
people sign in to, set it up for each of them (or use the RMM command below at each sign-in).

**Removing it:** click **Remove from This PC** in the Setup box, or use Windows' Installed apps list. Windows' settings
are left exactly as they are.

**One thing to check in Teams.** Teams has its own device choices: *Teams > Settings (…) > Settings > Devices*.
Set **Speaker** and **Microphone** to **Default** (or to the speakerbar and microphone chosen in Audio Scout), and pick
the **camera** chosen in Audio Scout. If Teams is set to a monitor, it will use the monitor no matter what Windows - or
Audio Scout - says.

**Guess for Me** (speakerbar) skips monitor / TV speakers (HDMI or DisplayPort) and "pretend" devices like Remote
Desktop audio and virtual cables, and prefers USB devices and names containing "soundbar" or "speaker". If nothing
looks like a speakerbar it says so:

![Nothing looks like a speakerbar](img/08_no_guess.png)

---

## The microphone

Windows has a default microphone just like it has a default speaker - two of them, in fact: the *Default Device* and the
*Default Communications Device* (Teams usually uses the second). Audio Scout looks after the microphone exactly the way it
looks after the speakerbar:

- When Teams starts it makes the chosen microphone both defaults, turns its mute off (in Windows) and raises its level to
  at least 50% if it's lower. It's never turned down.
- While Teams is open, if the microphone gets switched elsewhere, it's switched back.
- **Guess for Me** prefers the microphone built into the webcam or the speakerbar, then other USB microphones. It never
  picks **Stereo Mix** (marked *"not a microphone"* - it records what the PC is playing), Line In, or virtual devices.
- Leave the microphone *not chosen* and Audio Scout doesn't touch it at all.

---

## The camera

**Windows has no "default camera".** Unlike speakers and microphones, every program - Teams included - remembers its
own camera choice, and nothing outside Teams can change it. So for the camera, Audio Scout:

- **Knows which camera is the right one** - choose it, or click **Guess**: a USB webcam beats a built-in one (a docked
  laptop with its lid closed), and it never picks a face sign-in (Windows Hello **IR**) camera or a virtual camera.
- **Checks it's there and working** when Teams starts - unplugged, or turned off in Device Manager - and tells you.
- **Turns Windows' privacy switches back on.** *Settings > Privacy & security > Camera* (and *Microphone*) have switches
  that, when off, give Teams a black picture or no microphone. Audio Scout turns this person's switches back on (a
  Settings option, on by default). The switch for *the whole PC* needs an administrator, so Audio Scout only reports it.
- **Test Camera** opens Windows' Camera app so you can see the picture. Close Teams first - a camera can only be used by
  one program at a time. Diagnostics shows which program is using the camera right now.

Then make sure Teams itself is set to that camera (*Teams > Settings > Devices > Camera*).

---

## Diagnostics

Click **Diagnostics...** for everything a technician needs to test a PC or answer a support call.

![Diagnostics](img/05_diagnostics.png)

- **The summary** at the top (scroll it): Hands Off, how Audio Scout is set, and for the speakerbar, microphone and
  camera - which one was chosen, whether it's connected right now, and what Windows is using. Also Windows' camera
  and microphone **privacy switches**, which programs are **using the camera or microphone right now**, whether Teams
  is running, and whether Windows' audio service is working. It notices Remote Desktop sessions too.
- **The list**: every speaker, microphone and camera Windows knows about, including unplugged and turned-off ones.
  The ★ marks the ones Audio Scout looks after. *Connection* says how it's connected (USB, Bluetooth, built-in jack,
  or **Monitor / TV (HDMI or DisplayPort)**). *Windows default for* shows which one Windows is using: *Default* is for
  most programs, *Communications* is for calls. *Guess score* is how likely Audio Scout thinks each one is the right one.
- **Test Selected** (or double-click): a speaker plays the "ding-dong"; a microphone records 4 seconds and plays it
  back; a camera opens the Camera app. Nothing is changed. Test each one to find out which is which.
- **Use Selected**: makes it the speakerbar, microphone or camera Audio Scout looks after.
- **Make Default Now**: switches Windows to that speaker or microphone, the way the Sound settings page would. Handy to
  test that Audio Scout switches back - if Teams is open, it will.
- **Pretend Teams Started**: runs exactly what happens when Teams starts, without needing Teams.
- **Events**: a timed list of everything Audio Scout noticed and did, and why - for example
  *"Teams started: switched the sound from 'DELL P2422H' to 'Speakers (Dell AC511 USB SoundBar)'."*
  The same list is saved in **AudioScout.log** (**Open Log Folder**).
- **Copy Report** / **Save Report...**: everything above as text, ready for an email or a ticket.
- **Windows Sound Settings**, **Privacy Settings**, **Device Manager**: open those Windows pages.

---

## Settings

Click **Settings...**. Every change takes effect immediately - there's no OK or Apply button, and nothing to restart.
Every box explains itself when you rest the mouse on it.

![Settings](img/06_settings.png)

| Setting | What it does | Normally |
|---|---|---|
| Speakerbar / Microphone / Camera | the devices Audio Scout looks after | chosen at setup |
| Also any ... named like | e.g. `AC511`, `BRIO`. Good for many PCs with the same model. Never matches a monitor, Stereo Mix or an IR camera. | empty |
| Microphone: Default / Default Communications Device | which of Windows' two microphone defaults to set | both |
| Microphone: unmute, raise its level to at least | %; it's never turned down; 0 = leave the level alone | on, 50 |
| Turn Windows' camera & microphone privacy switches back on | this person's switches only | on |
| Notice when the camera or mic isn't available | | on |
| When to switch | Only when Teams starts / When Teams starts **and keep them while Teams is open** / All the time | keep them |
| Programs that count as Teams | `ms-teams.exe` (new Teams), `Teams.exe` (classic). Add others, e.g. `zoom.exe` | both Teams |
| Wait after Teams starts | seconds before switching | 2 |
| Check every | seconds between checks (it also checks instantly when something is plugged in) | 2 |
| Speakerbar: Windows' Default Device / Default Communications Device | which of Windows' two defaults to set | both |
| Speakerbar: unmute, raise its volume to at least | %; never turned down; 0 = leave the volume alone | on, 20 |
| Soft chime after switching | lets people know where the sound is now | off |
| Notices | small pop-ups near the clock when the sound is moved, or the speakerbar is missing | on |
| Hands Off ends by itself after | hours; 0 = only by hand | 0 |
| Show the icon near the clock / Allow Exit | turn Exit off so people can't close it by accident | on / on |
| Events to keep / Log limit | | 500 / 1024 KB |
| Check for updates / install without asking | updates are checked twice a day at most and verified (SHA-256) before use | on / on |

**Reset to Defaults** puts everything back except the chosen devices.

![Every control explains itself](img/07_tooltip.png)

---

## Rolling it out with an RMM tool

Run these **as the signed-in user** (not as SYSTEM - Audio Scout is set up per user):

| Command | What it does |
|---|---|
| `AudioScout.exe /install /silent` | set up for this user and start it in the tray (replaces an older copy) |
| `AudioScout.exe /uninstall /silent` | remove it (`/keepsettings` keeps the chosen devices) |
| `AudioScout.exe /handsoff` / `/handson` | turn Hands Off on / off on the running copy |
| `AudioScout.exe /fix` | Fix My Sound, now |
| `AudioScout.exe /report C:\Temp\audio.txt` | write the Diagnostics report to a file |
| `AudioScout.exe /diagnostics`, `/settings` | open those windows |

Settings live in `HKEY_CURRENT_USER\Software\Dialsoft\Audio Scout`. To pre-set many PCs with the same models, set the
string values **MatchText** (speakerbar, e.g. `AC511`), **MicMatchText** (e.g. `BRIO`) and **CamMatchText** (e.g. `BRIO`)
before installing - each PC then finds its own devices.

---

## Questions and answers

**Teams still plays through the monitor.** Check Teams' own setting (*Settings > Devices > Speaker*): it must be
**Default** or the speakerbar. Then click **Fix My Sound**.

**People can't hear me.** Click **Test Microphone**. If it hears nothing, check the microphone's own mute button or light.
Check Teams' *Settings > Devices > Microphone* is **Default** or the chosen microphone. Click **Fix My Sound** - it turns
Windows' microphone mute and privacy switch back on.

**Teams shows a black picture.** Click **Fix My Sound** (privacy switches), then close and reopen Teams. Diagnostics shows
whether another program is using the camera, and whether the camera is unplugged or turned off in Device Manager. Check
Teams' *Settings > Devices > Camera* is the right camera.

**The status says something "isn't connected".** It's unplugged, turned off, or on a USB port that lost power. Plug it
in - Audio Scout notices within a couple of seconds, even if it's moved to a different USB port.

**Will it fight with someone who changes things on purpose?** Only while Teams is open (with the recommended setting).
Use **Hands Off**, or choose "Only when Teams starts" in Settings.

**Does it work over Remote Desktop?** In a Remote Desktop session the sound goes to the remote PC, so there's
nothing to switch; Diagnostics says so. On terminal servers it only watches the signed-in person's own Teams.

**Is it safe?** It's one program file with no drivers, no services and no administrator rights. It changes the default
devices the same way Windows' own Sound settings page does, and the privacy switches the same way Windows' Settings page
does (only this person's, never the whole PC's). Updates come only from github.com/Dialsoft/audioscout-releases and are
checked (size, SHA-256 checksum, version) before they're used.

© 2026 Dialsoft LLC, Marc Frega, Wharton NJ. Built with Claude by Anthropic.
