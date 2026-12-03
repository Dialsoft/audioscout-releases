# Audio Scout - User Guide

**Audio Scout keeps Microsoft Teams' sound on your speakerbar instead of your monitor's speakers.**
By Dialsoft LLC. Windows 10 and 11.

*(The pictures in this guide come from a test PC whose only sound devices are virtual cables, so the device names
look like "CABLE In 16 Ch (VB-Audio Virtual Cable)". On a real desk you'll see names like "Speakers (Dell AC511 USB
SoundBar)" and "DELL P2422H (NVIDIA High Definition Audio)".)*

- [The problem it solves](#the-problem-it-solves)
- [For the person at the desk](#for-the-person-at-the-desk)
- [Hands Off - when you want Audio Scout out of the way](#hands-off)
- [Setting up a PC (for the technician)](#setting-up-a-pc)
- [Diagnostics - testing and troubleshooting](#diagnostics)
- [Settings](#settings)
- [Rolling it out with an RMM tool](#rolling-it-out-with-an-rmm-tool)
- [Questions and answers](#questions-and-answers)

---

## The problem it solves

Most monitors have small built-in speakers, and their sound travels over the HDMI or DisplayPort video cable.
When a monitor wakes up, is turned on, or is plugged in, Windows often decides that **it** is the new
place for sound to go. The next Teams call then comes out of a monitor that may be muted, turned all the way down,
or has no speakers worth hearing - and the person at the desk has no idea why.

Audio Scout fixes this on its own:

1. It sits quietly near the clock (the "system tray").
2. When Teams starts, it makes the **speakerbar** Windows' default speaker - both the *Default Device* and the
   *Default Communications Device*, which is the one Teams often uses.
3. It turns the speakerbar's mute off and makes sure the volume isn't too low (20% by default).
4. While Teams stays open, if anything moves the sound elsewhere, Audio Scout moves it back within a couple of seconds.

When Teams is closed, Audio Scout leaves the sound alone (you can change that in [Settings](#settings)).

---

## For the person at the desk

You don't need to do anything - Audio Scout works by itself. If you want to look at it, double-click its icon near
the clock, or open **Audio Scout** from the Start menu.

![The main window when everything is right](img/03_teams_open.png)

The big line at the top tells you how things are:

| Color | What it means |
|---|---|
| **Green** check | Sound is coming from your speakerbar. All good. |
| **Blue** note | Teams is closed. Audio Scout is waiting, and will switch to the speakerbar when Teams opens. |
| **Orange** ! | Something needs attention - usually the speakerbar is unplugged or turned off. |
| **Gray** pause | Hands Off is on - Audio Scout isn't changing anything. |

The icon near the clock uses the same colors.

The three big buttons:

- **Fix My Sound** - puts the sound on the speakerbar right now, unmutes it and makes sure it's loud enough. Use it
  any time you can't hear Teams.
- **Play Test Sound** - plays a short "ding-dong" on the speakerbar so you can check that you hear it.
- **Hands Off** - see the next section.

Closing the window (the X) doesn't stop Audio Scout; it keeps working near the clock.

---

## Hands Off

**Hands Off** tells Audio Scout to stop changing *any* sound settings. Use it if something isn't right and you want
Audio Scout out of the way - for example while a technician works on the PC, or if you're using headphones on purpose.

![Hands Off is on](img/04_hands_off.png)

- Click **Hands Off** in the window, or right-click the icon near the clock and choose **Hands Off**.
- The status turns gray and the icon near the clock turns gray.
- It **stays off** - even after the PC restarts - until someone clicks **Turn Back On**.
- If you'd rather it turn itself back on after a while, set *"Hands Off turns itself off after (hours)"* in Settings.
- **Fix My Sound** still works while Hands Off is on (just that once - you asked for it).

---

## Setting up a PC

1. Download **AudioScout.exe** and double-click it. (Windows may show "Windows protected your PC" the first time:
   click **More info**, then **Run anyway**.)
2. In the **Setup** box, choose the speakerbar from the list - or click **Guess for Me**. Devices marked
   *(monitor / TV)* are the monitors' own speakers: those are the ones to avoid.
3. Click **Play Test Sound** and listen.
4. Click **Keep Audio Scout Running on This PC**. That's it.

![First run - not set up yet](img/01_first_run.png)

"Keep Audio Scout Running on This PC" copies the program into the person's own programs folder
(`%LOCALAPPDATA%\Programs\Audio Scout`), starts it quietly at every sign-in, adds it to the Start menu and to Windows'
**Installed apps** list. It doesn't need administrator rights. It's set up *per Windows user*: on a PC that several
people sign in to, set it up for each of them (or use the RMM command below at each sign-in).

**Removing it:** click **Remove from This PC** in the Setup box, or use Windows' Installed apps list. Sound settings
are left exactly as they are.

**One thing to check in Teams.** Teams has its own speaker choice: *Teams > Settings (…) > Settings > Devices >
Speaker*. Set it to **Default** (or to the speakerbar). If it's set to a monitor, Teams will use the monitor no
matter what Windows - or Audio Scout - says.

**Guess for Me** skips monitor / TV speakers (HDMI or DisplayPort) and "pretend" devices like Remote Desktop audio and
virtual cables, and prefers USB devices and names containing "soundbar" or "speaker". If nothing looks like a
speakerbar it says so:

![Nothing looks like a speakerbar](img/08_no_guess.png)

---

## Diagnostics

Click **Diagnostics...** for everything a technician needs to test a PC or answer a support call.

![Diagnostics](img/05_diagnostics.png)

- **The summary** at the top: whether Hands Off is on, how Audio Scout is set, which device is the speakerbar and
  whether it's connected right now, what Windows is using, whether Teams is running, and whether Windows' audio
  service is working. It also notices Remote Desktop sessions (where the sound goes to the remote PC).
- **Playback devices**: every device Windows knows about, including unplugged and turned-off ones.
  The ★ marks the speakerbar. *Connection* says how it's connected (USB, Bluetooth, built-in jack, or
  **Monitor / TV (HDMI or DisplayPort)**). *Windows default for* shows which one Windows is using: *Default* is
  for most programs, *Communications* is for calls. *Guess score* is how speakerbar-like Audio Scout thinks it is.
- **Test Sound on Selected** (or double-click a device): plays the "ding-dong" on that device only, without changing
  anything. Play each device in turn to find out which is which.
- **Use Selected as Speakerbar**: makes that device the speakerbar.
- **Make Selected the Default Now**: switches Windows to that device, the way the Sound settings page would. Handy to
  test that Audio Scout switches back - if Teams is open, it will.
- **Pretend Teams Just Started**: runs exactly what happens when Teams starts, without needing Teams.
- **Events**: a timed list of everything Audio Scout noticed and did, and why - for example
  *"Teams started: switched sound from 'DELL P2422H' to the speakerbar 'Dell AC511 USB SoundBar'."*
  The same list is saved in **AudioScout.log** (**Open Log Folder**).
- **Copy Report** / **Save Report...**: everything above as text, ready for an email or a ticket.
- **Windows Sound Settings**: opens Windows' classic Sound box.

---

## Settings

Click **Settings...**. Every change takes effect immediately - there's no OK or Apply button, and nothing to restart.
Every box explains itself when you rest the mouse on it.

![Settings](img/06_settings.png)

| Setting | What it does | Normally |
|---|---|---|
| Speakerbar | The device to switch to | chosen at setup |
| Also use any device whose name contains | e.g. `AC511` or `SoundBar`. Good for many PCs with the same model. Never matches a monitor. | empty |
| When to switch | Only when Teams starts / When Teams starts **and keep it there while Teams is open** / All the time | keep it there |
| Programs that count as Teams | `ms-teams.exe` (new Teams), `Teams.exe` (classic). Add others, e.g. `zoom.exe` | both Teams |
| Wait after Teams starts | seconds before switching | 2 |
| Check every | seconds between checks (it also checks instantly when something is plugged in) | 2 |
| Windows' Default Device / Default Communications Device | which of Windows' two defaults to set | both |
| Unmute the speakerbar when Teams starts | | on |
| Raise its volume to at least | %; it's never turned down; 0 = leave the volume alone | 20 |
| Play a soft chime after switching | lets people know where the sound is now | off |
| Notices | small pop-ups near the clock when the sound is moved, or when the speakerbar is missing | on |
| Hands Off turns itself off after | hours; 0 = only by hand | 0 |
| Show the icon near the clock / Allow Exit | turn Exit off so people can't close it by accident | on / on |
| Events to keep / Log file limit | | 500 / 1024 KB |
| Check for updates / install without asking | updates are checked twice a day at most and verified (SHA-256) before use | on / on |

**Reset to Defaults** puts everything back except the chosen speakerbar.

![Every control explains itself](img/07_tooltip.png)

---

## Rolling it out with an RMM tool

Run these **as the signed-in user** (not as SYSTEM - Audio Scout is set up per user):

| Command | What it does |
|---|---|
| `AudioScout.exe /install /silent` | set up for this user and start it in the tray (replaces an older copy) |
| `AudioScout.exe /uninstall /silent` | remove it (`/keepsettings` keeps the speakerbar choice) |
| `AudioScout.exe /handsoff` / `/handson` | turn Hands Off on / off on the running copy |
| `AudioScout.exe /fix` | Fix My Sound, now |
| `AudioScout.exe /report C:\Temp\audio.txt` | write the Diagnostics report to a file |
| `AudioScout.exe /diagnostics`, `/settings` | open those windows |

Settings live in `HKEY_CURRENT_USER\Software\Dialsoft\Audio Scout`. To pre-set many PCs with the same speakerbar
model, set the string value **MatchText** (for example `AC511`) before installing - each PC then finds its own speakerbar.

---

## Questions and answers

**Teams still plays through the monitor.** Check Teams' own setting (*Settings > Devices > Speaker*): it must be
**Default** or the speakerbar. Then click **Fix My Sound**.

**The status says "Your speakerbar isn't connected".** It's unplugged, turned off, or on a USB port that lost power.
Plug it in - Audio Scout notices within a couple of seconds. It finds the speakerbar again even if it's moved to a
different USB port.

**Will it fight with someone who changes the sound on purpose?** Only while Teams is open (with the recommended
setting). Use **Hands Off**, or choose "Only when Teams starts" in Settings.

**Does it work over Remote Desktop?** In a Remote Desktop session the sound goes to the remote PC, so there's
nothing to switch; Diagnostics says so. On terminal servers it only watches the signed-in person's own Teams.

**Is it safe?** It's one program file with no drivers, no services and no administrator rights. It changes the
default device the same way Windows' own Sound settings page does. Updates come only from
github.com/Dialsoft/audioscout-releases and are checked (size, SHA-256 checksum, version) before they're used.

© 2026 Dialsoft LLC, Marc Frega, Wharton NJ. Built with Claude by Anthropic.
