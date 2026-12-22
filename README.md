# T60 Desk Hub

A single Android app with two screens, made for a spare phone (built for the Wiko T60, Android 13):

- **Desk mode** (opens by default): big clock and date, today's weather, your agenda from the
  calendar already on the phone (Google Calendar included), a task list, a quick note, and battery
  temperature / connection status. Fullscreen, screen stays on, dims at night, shifts a few pixels
  every minute so an LCD never shows a frozen image. Works in portrait and landscape.
- **Drive mode** (tap **Drive**): huge dark buttons for Google Maps, voice assistant, previous /
  play-pause / next, volume, Open Headunit (Android Auto receiver) and Bluetooth settings.

No accounts, no API keys, no ads, no tracking. The only internet use is weather from Open-Meteo.

## What is and is not included (v1.0)

| Wish | Status |
|---|---|
| Clock, date, weekday, fullscreen, dark, landscape + portrait | Included |
| Google Calendar events | Included, read from the phone's synced calendars. Add your Google account in Android Settings and keep Calendar sync on |
| Google Tasks sync | **Not included.** Tasks here are stored only on this phone. Real Google Tasks sync needs a Google sign-in project; use the Tasks.org app next to this one, or ask for a v2 |
| Quick note | Included (local) |
| Reminders / alarms | Not included |
| Weather | Included (Open-Meteo, city set in Settings) |
| Brightness: fixed level or night dimming | Included (Settings) |
| Auto-switch to Drive mode when the car connects | Not included. Switch with the Drive / Desk buttons |
| Now-playing title in Drive mode | Not included. Buttons control whichever music app is active |
| Built-in navigation | No. The Navigate button opens Google Maps |

Voice and Android Auto buttons only launch other apps. They work if those apps are installed
(Google Maps, a voice assistant, and Open Headunit from Google Play, package
`com.andrerinas.headunitrevived`).

## Get the APK (no Android Studio needed)

1. Create a free GitHub account and a **new repository**. Choose **Private** (the signing key
   in this project is public to anyone who can read the repo; fine for personal use).
2. Unzip this project on your computer.
3. In your new repository click **Add file > Upload files** and drag in **everything inside** the
   unzipped folder (not the folder itself). Click **Commit changes**.
4. Check that the file `.github/workflows/build-apk.yml` exists in the repo. Folders that start
   with a dot are hidden on macOS and Linux, so it may not have uploaded. If it is missing:
   **Add file > Create new file**, type the name `.github/workflows/build-apk.yml`, paste the
   contents of `WORKFLOW-COPY.yml`, commit.
5. Open the **Actions** tab. The **Build APK** job starts by itself (or click it, then
   **Run workflow**). Wait for the green tick.
6. Open the finished run, scroll to **Artifacts**, download **T60-DeskHub-apk**. It is a zip with
   `T60-DeskHub.apk` inside.

**Direct APK download link (optional):** on the repo page click **Releases > Create a new
release**, type a tag such as `v1.0`, publish. The workflow runs and attaches `T60-DeskHub.apk` to
that release; the Releases page then has a plain APK download.

Every later build is signed with the same key, so a new APK installs over the old one and keeps
your tasks and notes.

## Install on the T60

1. Copy the APK to the phone (or download it from GitHub in the phone's browser).
2. Open it. Android 13 asks you to allow installs from that app (Chrome or Files). Allow, then Install.
3. Open **Desk Hub** and allow **Calendar** access.
4. Settings > Apps > Desk Hub > Battery > **Unrestricted**.
5. Optional: Settings > Apps > Default apps > Home app > **Desk Hub**, so the phone boots to it.
   You can switch back to the old launcher in the same place.
6. Tap **Settings** in the app to set your city and brightness.

## Using it

- Tap a task to tick it, long-press to delete it. Tap the note to edit it.
- Swipe from the top or bottom edge for the system bars; they hide again.
- Drive mode: the battery line turns amber at 40 °C and red at 45 °C. Unplug and cool the phone
  when it is red.

## If the build fails

This project was written without being compiled (the authoring environment had no Android SDK), so a
small first-build error is possible. Open the failed run in the Actions tab, copy the red error text
and send it to the assistant that gave you this project; it is usually a one-line fix.

If GitHub reports an action version as deprecated, change the number after the `@` in
`.github/workflows/build-apk.yml` to the newest one.

## Project layout

- `app/src/main/java/com/t60/deskhub/` Kotlin: `DeskActivity`, `DriveActivity`, calendar, weather, storage
- `app/src/main/res/` layouts (`layout` = portrait, `layout-land` = landscape), colours, icons
- `.github/workflows/build-apk.yml` the cloud build
- No third-party libraries are used.

Weather data: Open-Meteo.com (free for non-commercial use). Icons are Material-style glyph
shapes (Apache 2.0).
