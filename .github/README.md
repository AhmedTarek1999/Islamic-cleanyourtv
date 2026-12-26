# An Arabic Islamic home screen for Android TV

**English** · [العربية](README.ar.md)

A SHARP TV full of ads, turned into a calm Arabic home screen: prayer times, a Quran verse, and the adhan over whatever
is playing. An AI coding assistant did the work over the home network, step by step, from
[one prompt](#the-prompt).

<p dir="rtl" align="right">شاشة رئيسية عربية لتلفزيون أندرويد: مواقيت الصلاة، وآية أو حديث، وأذان يوقف الفيديو ثم يكمله، بلا إعلانات. <a href="README.ar.md">اقرأ الصفحة بالعربية</a></p>

![The Arabic home screen: clock and Hijri date, five prayer cards, a verse, days until Ramadan and the app row](../docs/arabic-home/home.jpg)

This is a personal fork of [CleanYourTV](https://github.com/Gathin23/cleanyourtv) by Gathin, which does the cleaning and
provides the launcher underneath. **For any other TV, or a home screen in another language, start there**: its guide is
[kept here unchanged](../README.md).

## Before and after

| Before | After |
|---|---|
| ![The original home screen, with rows of promoted films and shows](../docs/arabic-home/before.jpg) | ![The Arabic home screen](../docs/arabic-home/home.jpg) |

| Ten minutes before a prayer | At prayer time |
|---|---|
| ![A green strip: the Fajr adhan is in 10 minutes](../docs/arabic-home/strip.jpg) | ![The full-screen adhan for Fajr](../docs/arabic-home/adhan.jpg) |

| Screensaver | Adhan settings |
|---|---|
| ![A large verse over a mosque at night, with the clock and the next prayer](../docs/arabic-home/screensaver.jpg) | ![The settings: adhan on or off for each prayer, and a separate voice for Fajr](../docs/arabic-home/settings.jpg) |

Screenshots from the real TV. The Wi-Fi name and the account photo are covered.

## What it does

- **Prayer times without internet.** The TV calculates them itself. For Cairo they were compared with 42 official days
  and differed by one minute at most. There are 1,603 cities in 40 countries to choose from.
- **An adhan that waits its turn.** Video pauses for it and continues afterwards. Live channels cannot pause, so they go
  silent and come back. Almost any button on the remote stops it.
- **Your own voices.** One recording for Fajr and another for the other prayers. You can add your own mp3 files.
- **Verses and hadiths copied, never typed.** 59 texts imported unchanged, each with a checksum that a test verifies.
- **A home screen with no internet access.** Only the separate prayer app goes online, and only for the weather.
- **Everything can be undone.** 24 packages are switched off, not deleted: ads,
  background services and the original launcher.

## How it was done

| Step | What happened |
|---|---|
| **1. Connect and back up** | USB debugging on, then a copy of every package and setting before any change |
| **2. Clean** | Ads, tracking and unused services switched off in four small batches, with the TV tested between them |
| **3. Base launcher** | The CleanYourTV launcher installed. The original was switched off only once the new one worked |
| **4. Arabic home** | Right-to-left screen, prayer cards, verses, Ramadan count, backgrounds that follow the time of day |
| **5. Prayer app** | A second app for the times, the ten-minute strip, the adhan and the weather |
| **6. Test and close** | Adhan tried over YouTube, a streaming app and live channels, after a restart and with no internet. Then debugging was switched off |

Three things we learned on the way:

- **Check Live TV after every batch.** We saw "No Signal" once and suspected the cleaning, but
  the same packages stayed off later without trouble.
- **Live TV opened on the wrong tuner** and asked to scan for channels. Naming the satellite input in
  [`config.xml`](../launcher/app/src/main/res/values/config.xml) fixed it.
- **A live channel keeps talking under the adhan.** It has no pause, so the prayer app opens an empty screen behind the
  adhan, and the TV app goes silent by itself.

## The prompt

Copy it into a coding assistant such as Claude Code, on a computer on the same network as the TV. Fill in the setup
lines first. Expect questions along the way: it asks before every change to the TV.

<details>
<summary><b>Show the full prompt</b></summary>

```text
Turn my Android TV into a clean, ad-free Arabic Islamic home screen, working on the real TV over ADB.

MY SETUP
- TV brand/model: <FILL IN>
- TV IP, if known: <FILL IN or "find it">
- City/country: <Cairo, Egypt>
- Prayer method: <Egyptian General Authority of Survey>, Asr: <Shafi>
- Apps for the dock, in order: <YouTube, Shahid, Prime Video, Watch It>

GROUND RULES
- Clone https://github.com/Gathin23/cleanyourtv. Read AGENTS.md, PROMPT.md, docs/TROUBLESHOOTING.md, and any examples/ or docs/devices/ notes for my model or board.
- Phases 1-3: follow PROMPT.md exactly, using the repo's own tools.
- Phases 4-6 are my private fork. There you may edit launcher/ and add apps, but never weaken the safety checks. Do not push, publish or open PRs.
- Work step by step. Ask before every change to the TV. Verify each step with a TV screenshot.
- Disable apps, never uninstall. No root, no flashing. Everything must be reversible.
- Talk to me in simple language. I am not a developer.

PHASE 1: CONNECT AND BACK UP
1. Check the computer has Python 3, JDK 17 and Android SDK 34. Help me install what is missing.
2. Guide me through Developer options and USB/network debugging, then connect.
3. If tapping Build 7 times does nothing, identify the real board and look for a matching repo note. Only suggest a factory menu if a note documents it for this board. Give me the exact buttons and warn me that others there can factory-reset the TV.
4. If this is not Android TV/Google TV, or SDK is below 26, stop and tell me.
5. Back up packages, settings and getprop. Show me the restore command before changing anything.

PHASE 2: CLEAN
1. Group the installed apps: ads/tracking, manufacturer content, screen sharing, streaming, unknown. Explain each group and let me choose.
2. Disable in small batches, checking Home, HDMI, sound, remote and Wi-Fi each time.
3. Reboot and confirm what stayed disabled.

PHASE 3: BASE LAUNCHER
1. Build and install the repo's launcher. Test the Home button, HDMI inputs and a reboot.
2. TRAP: on some boards, especially CVTE, disabling the stock launcher can leave the TV on a black screen. Keep it enabled as a fallback unless the repo has a tested list for my exact board.
3. If the old launcher flashes at boot, read the boot log. Consider making the new launcher direct-boot aware, with no access to locked storage before unlock.

STOP here. Show me the result and get my approval before Phase 4.

PHASE 4: ARABIC ISLAMIC HOME SCREEN
Full RTL Arabic, readable from 3 metres, D-pad friendly, light enough for 1 GB RAM. From top to bottom:
- Top right: large 12-hour clock with ص/م, weekday, Gregorian and Hijri dates (with a +/- day adjustment).
- Top centre: weather and city. Top left: pills for settings, Wi-Fi, inputs (المدخلات) and prayer times (مواقيت الصلاة).
- A row of five prayer cards: الفجر، الظهر، العصر، المغرب، العشاء. The next one is green with the time remaining.
- A wide card with a Quran verse or hadith and its source, changing each time I return Home. Beside it, a days-until-Ramadan card marked as approximate.
- App dock, with more apps below. Long-press an app to move, replace or remove it.
- Backgrounds that change with Fajr, day, Maghrib and night: mosques, the Two Holy Mosques, landscapes. Use a light dark overlay and a small photographer credit.
- A screensaver with a large verse, the clock and the next prayer.

Content rules:
- NEVER write or correct Quran or hadith text from memory. Import it unchanged from a reputable source: Uthmani text from Tanzil, plus the Forty Nawawi and Forty Hadith Qudsi. Keep references, verify verse counts and checksums, and show me samples to review.
- Use a font that renders Uthmani marks correctly. Never truncate a verse; choose shorter ones or resize.
- Use only fonts and photos whose licences allow this use, and record them in CREDITS.md.

PHASE 5: PRAYER TIMES AND ADHAN
Build a separate companion app. Start from addons/prayer-times if useful, but note that it fetches times online and only shows a small card with a chime. Keep network access out of the launcher: the companion fetches weather and shares data with it locally.
- Calculate prayer times ON the TV, offline, with a well-tested library.
- Settings: country/city list with Arabic names, automatic method per country, manual method, Asr school, and minute adjustments per prayer.
- Compare 7 days against an official or trusted timetable for my city, including daylight saving. Show me the differences.
- 10 minutes before each prayer: a small strip over any app, without interrupting it.
- At prayer time: a full-screen adhan that pauses what is playing, then returns to it and resumes. Request audio focus and send a pause to the active media session. Only resume what you paused.
- Any remote button stops the adhan, except volume and play/pause.
- A separate Fajr adhan, a choice of voices, volume, and on/off for each prayer.
- A "test adhan in 30 seconds" button.
- Reschedule after reboot, midnight, and time or timezone changes. Do not wake the TV from standby unless I turn that on.
- Ask me for adhan audio files, or find ones with a clear licence. Never bundle unlicensed recordings in anything I share.
- Tell me honestly which apps or HDMI devices cannot be paused.

PHASE 6: TEST AND FINISH
1. Test the adhan over YouTube, another streaming app, HDMI and the home screen. Then test after a reboot and with Wi-Fi off.
2. Ask me to test with the real remote; simulated presses are not proof.
3. Check memory use, the crash log and every screen for clipped or reversed Arabic.
4. Give me one build/install script, one full restore script, and a short Arabic README.
5. Help me turn ADB off, reboot, and confirm it is closed with tools/adb-closed.py.

START NOW with Phase 1. Check my computer, tell me what is missing, and ask only the questions you need. Change nothing on the TV yet.
```

</details>

The home screen and the prayer app from phases 4 and 5 already exist in this repository. To reuse them instead of
building them again, add this line at the end of the prompt:

```text
For phases 4 and 5, start from https://github.com/AhmedTarek1999/Islamic-cleanyourtv (launcher/ and companion/). Adapt launcher/app/src/main/res/values/config.xml to my TV and my apps, and do not run the scripts or the package lists in sharp/, which are for one SHARP model.
```

## Installing it yourself

**Only for a SHARP 4T-C65DL6EX with Android 11.** The scripts and the package lists were made for that TV; on another
one they can switch off something it needs. For any other TV, use the prompt.

You need Windows, Python 3, JDK 17 and Android SDK 34
([how to install them](../README.md#doing-it-by-hand)), and USB debugging on
([steps in Arabic](../sharp/README.md)). Then, in PowerShell:

```powershell
git clone https://github.com/AhmedTarek1999/Islamic-cleanyourtv
cd Islamic-cleanyourtv
py -3 -m venv tools\venv
tools\venv\Scripts\pip install -r tools\requirements.txt
.\sharp\install.cmd              # both apps; add -Debloat to switch off the ad packages too
.\sharp\restore.cmd              # puts the original home screen and packages back
```

Set the app order and the Live TV input in `config.xml` before installing. When you finish, turn USB debugging off and
restart the TV.

## Good to know

- It has run on one TV. The two scripts were tested in full on an emulator, not on the TV itself.
- HDMI devices were not tested, because none was connected.
- There is no adhan while the TV is off, nor for about a minute and a half after it starts.
- The Ramadan count is approximate, and depends on the sighting of the moon.
- The hadiths were compared with a second digital copy, but no scholar has reviewed them. If you find a mistake in any
  text, please tell us.

## Where things are

| Folder | What it holds |
|---|---|
| [`launcher/`](../launcher) | The home screen and the screensaver |
| [`companion/`](../companion) | The prayer app |
| [`sharp/`](../sharp) | Install and restore scripts for this TV, with the Arabic guide |
| [`.claude/`](../.claude) | Rules and commands for working on this fork with Claude Code |

## Credits and licence

Built on [CleanYourTV](https://github.com/Gathin23/cleanyourtv), MIT licence ([LICENSE](../LICENSE)). The Quran text is
from the [Tanzil Project](https://tanzil.net) and may not be altered. The sources and licences of the hadiths, fonts,
photos, recordings, city names and weather are in [CREDITS.md](../CREDITS.md). The weather service is free for
non-commercial use only. App names and logos in the screenshots belong to their owners.
