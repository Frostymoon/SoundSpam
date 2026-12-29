# SoundSpam

A soundboard for Discord and any other voice app on Windows. Play sounds into voice chat with hotkeys or a quick overlay around your mouse, while your friends still hear your voice.

### [⬇ Download the latest version](https://github.com/Frostymoon/SoundSpam/releases/latest)

Get `SoundSpam-Setup-<version>.exe` from the release page and run it. Windows 10 or 11 (64-bit). No admin rights needed.

---

## Setup (once, about 5 minutes)

SoundSpam sends sounds into a free "virtual audio cable". Discord listens to that cable instead of your mic, and SoundSpam mixes your real mic into it, so people hear you *and* the sounds.

1. **Install VB-CABLE** (free): https://vb-audio.com/Cable/. Run its installer as administrator, then restart your PC.
2. **Install SoundSpam** and open it. In **Settings → Audio**, check:
   - **Output to Discord** → `CABLE Input`
   - **Your microphone** → your real mic
   - **Headphones** → your real headphones or speakers
3. **In Discord** → User Settings → Voice & Video:
   - **Input Device** → `CABLE Output`
   - **Noise Suppression** → None, and turn **Automatic Input Sensitivity** off (otherwise Discord can cut sounds off)

Done. Add a sound, double-click it, and everyone in the call hears it.

### Using Voicemeeter instead

If you already route your audio through [Voicemeeter](https://vb-audio.com/Voicemeeter/) (also free, from the same makers), you don't need VB-CABLE. Voicemeeter already sends your mic to Discord, so SoundSpam only adds the sounds.

In SoundSpam, open **Settings → Audio** and pick your Voicemeeter edition under **My audio setup**. SoundSpam fills in the right devices and shows the steps for that edition. For **Banana** and **Potato** they are:

1. **In SoundSpam:** Output to Discord → `Voicemeeter AUX Input`, Your microphone → `(No microphone)` (Voicemeeter already carries your mic; picking it here too would make you sound doubled), Headphones → `Windows default`.
2. **In Windows** → Settings → System → Sound → Output → `Voicemeeter Input`, so all PC audio goes through Voicemeeter.
3. **In Voicemeeter:**
   - **A1** (top right) → your headphones.
   - **Hardware Input 1** → your mic, with **B1** on and **A1** off.
   - **Voicemeeter Input** strip (your PC audio) → **A1** on, **B1** off, or your friends hear your games.
   - **Voicemeeter AUX** strip (SoundSpam) → **B1** on, all **A** buttons off. You still hear the sounds through Windows default → Voicemeeter Input → A1.
4. **In Discord** → Input Device → `Voicemeeter Out B1`, Output Device → Default, and turn off Noise Suppression and Automatic Input Sensitivity as above.

Basic Voicemeeter has only one virtual input, so SoundSpam uses `Voicemeeter Input` and your headphones stay the Windows default output. Older Voicemeeter versions call the Discord device `VoiceMeeter Output` instead of `Voicemeeter Out B1`.

---

## Features

- **Global hotkeys.** Give any sound a hotkey that works while you're in a game. A "stop all" hotkey too. A hotkey can also let its key keep working in other programs, so Numpad 0 can stop your sounds and still type a 0.
- **Spiral overlay.** Press a hotkey and your sounds appear on a spiral around your cursor, or in the middle of your main screen if you prefer. Circle the mouse to pick one, click to play, type to search. Opens straight into a category if you like. Works over windowed and borderless games.
- **Find sounds online.** Search and preview sounds from MyInstants and SoundButtons, and add them with one click.
- **Import from links and videos.** Paste a YouTube, TikTok, Instagram, Reddit or Google Drive link, a direct audio link, or pick a video file on your PC. Keep just the moment you want.
- **Trim and fade editor.** Cut a sound to the exact part you want, with fade in and out.
- **Pitch and speed.** Make any sound faster, slower, higher or lower, and save the result as a new sound if you like.
- **Join sounds.** Trim and pitch-shift several sounds, arrange them on an editing wave, pick the transitions and save the result as one sound.
- **Even volume.** Optional volume normalization, so quiet clips and loud clips play at the same level. Each sound also has its own slider, which can make it louder than the original.
- **Categories and icons.** Organize sounds into categories and subcategories, with emoji or your own pictures as icons.
- **Hear it yourself.** Sounds also play in your headphones, and previews play only for you.
- **Starts with Windows** (optional), quietly in the tray, so your hotkeys are always ready.
- **Updates itself.** SoundSpam tells you when a new version is out and installs it with one click. See what changed in the What's new window.
- **Crash reports.** If SoundSpam ever closes unexpectedly, it saves a report on your PC and shows it the next time you open it, ready to copy into a bug report. Nothing is sent anywhere.

---

## Coming later

Ideas we're working towards (no promises on dates):

- **Phone remote:** scan a QR code and play your sounds from your phone over your Wi-Fi.
- **Game profiles:** different overlay looks, categories and hotkeys depending on which game you're playing.
- **Game events:** play sounds automatically on in-game events in games that officially support it (like CS2 and Dota 2).
- **Overlay controls:** steer the overlay with WASD.

---

## FAQ

**Windows says "Windows protected your PC". Is it safe?**
That warning appears because the installer isn't signed with a paid certificate. Click **More info → Run anyway**. Every release has a `.sha256` file next to the installer, and the built-in updater refuses any download that doesn't match it.

**The overlay doesn't show up in my game.**
The overlay can't draw over games running in exclusive fullscreen. Switch the game to **borderless** or **windowed** mode. Hotkeys work either way.

**My friends can't hear the sounds.**
Check that Discord's Input Device is `CABLE Output` and SoundSpam's "Output to Discord" is `CABLE Input` (with Voicemeeter: `Voicemeeter Out B1` and `Voicemeeter AUX Input`, with B1 on for the AUX strip; the steps for your edition are in Settings → Audio). If sounds get cut off, turn off Discord's Noise Suppression and Automatic Input Sensitivity.

**Does SoundSpam collect any data?**
No. Your sounds, settings and crash reports stay on your PC, and nothing is uploaded. SoundSpam only goes online to check for updates and to download sounds you ask for.

**Which audio files work?**
MP3, WAV, M4A, AAC, WMA, FLAC and AIFF out of the box. For MKV, WebM, OGG and Opus, SoundSpam can download the free ffmpeg tool for you (it asks first).

**How do I uninstall?**
Windows Settings → Apps → SoundSpam → Uninstall. At the end it asks whether to also delete your library and settings (No keeps them, handy if you plan to reinstall). Sounds in a folder you picked yourself are never deleted.

---

## Found a bug or have an idea?

[Open an issue](https://github.com/Frostymoon/SoundSpam/issues) and include your SoundSpam version (Settings → Updates) and your Windows version. If SoundSpam crashed, click **Copy report** in the window that appears when you open it again and paste the report into the issue. Older reports are in `%AppData%\SoundSpam\crash-reports`.

---

SoundSpam is free for personal, non-commercial use. You're responsible for the sounds you download and play: respect copyright and the rules of the sites and voice chats you use. VB-CABLE is a separate program by VB-Audio. Emoji icons use [Twemoji](https://github.com/twitter/twemoji) (CC-BY 4.0).
