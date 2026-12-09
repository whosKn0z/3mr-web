# 3MR — MaxxECU dashboard

A live dashboard for cars running a **MaxxECU** engine controller. Use it as an Android app that talks to the ECU over Bluetooth, or as a web app on any phone, tablet or laptop.

**[Open the web app](https://whoskn0z.github.io/3mr-web/)** · **[Download for Android (3MR.apk)](https://whoskn0z.github.io/3mr-web/3MR.apk)** · Version **1.1.8**

---

## Contents
- [Ways to use 3MR](#ways-to-use-3mr)
- [Install on Android](#install-on-android)
- [Updating](#updating)
- [Connect to your MaxxECU](#connect-to-your-maxxecu)
- [Bridge mode: one phone in the car, any screen](#bridge-mode-one-phone-in-the-car-any-screen)
- [iPhone and iPad](#iphone-and-ipad)
- [Features](#features)
- [What's new](#whats-new-in-118)
- [Permissions and privacy](#permissions-and-privacy)
- [Check your download](#check-your-download)
- [BlackBerry 10](#blackberry-10)
- [Known limits](#known-limits)
- [Files in this repository](#files-in-this-repository)

---

## Ways to use 3MR

| Setup | What you need | What you get |
|---|---|---|
| **Android app, direct** | An Android phone or tablet (Android 6.0 or newer) paired with the ECU | Live ECU data over Bluetooth, GPS speed, switches, logging and diagnostics |
| **Bridge** | One Android phone in the car running 3MR, plus any phone, tablet or laptop on the same WiFi or hotspot | The same live dashboard in the browser of every device on that network |
| **Web only** | Any modern browser, at [whoskn0z.github.io/3mr-web](https://whoskn0z.github.io/3mr-web/) | GPS speedometer (Setup → Connect → "No ECU (GPS only)") and a demo ECU to try every screen |

## Install on Android

1. On the phone, open **[3MR.apk](https://whoskn0z.github.io/3mr-web/3MR.apk)**. You can also open the web app and go to Setup → Device → **Download 3MR for Android (APK)**.
2. Open the downloaded file. If Android asks, allow your browser or file manager to **install unknown apps** (asked once).
3. Play Protect may say it doesn't recognise the app, because 3MR isn't from the Play Store. Choose **More details → Install anyway**.
4. Open 3MR. It asks for location (GPS speed) and nearby devices (Bluetooth to the ECU).

A new version installs over the old one and keeps your layouts and settings. Every version is signed with the same key (see [Check your download](#check-your-download)).

## Updating

- **From the app:** when 3MR starts, it checks this site for a newer version. If one is out, you'll see a message, and Setup → Device shows **Update to x.y.z**. Tap it, let the browser download the file, then open it to install. No update? The same place has **Check for updates**.
- **By hand:** download [3MR.apk](https://whoskn0z.github.io/3mr-web/3MR.apk) again and install it over the old one.
- **Web app:** always the newest version. Reload the page.

The app reads [`version.json`](version.json) to see the latest version. The app never installs anything on its own: Android's installer always asks you.

## Connect to your MaxxECU

1. Pair the MaxxECU in Android's Bluetooth settings, or use Setup → Connect → Bluetooth settings → **Search devices** → **Pair**.
2. In Setup → Connect, choose **MaxxECU** as the car type, then tap **Connect** next to your ECU.
3. Tick **Auto-connect** and press **Save auto-connect**, so 3MR reconnects every time it starts.

The top bar shows the link status. Setup → Device shows your ECU firmware next to the recommended firmware.

## Bridge mode: one phone in the car, any screen

1. On the car phone, connect to the ECU as above, then turn on Setup → Connect → **Bridge mode**.
2. Put the car phone and the viewing devices on the same WiFi, or turn on the car phone's hotspot.
3. On each viewing device, open the address shown on the bridge screen, e.g. `http://192.168.43.1:8080`.
4. If Android's battery saver stops the bridge, set 3MR's battery use to **Unrestricted**.

The bridge phone also shares its GPS speed with every browser. Anyone on that WiFi or hotspot can see the data and use the ECU switches, so protect the hotspot with a password only you know.

## iPhone and iPad

- Open the bridge address (or this site) in Safari, then use Share → **Add to Home Screen** for a near full-screen app.
- Set Settings → Display & Brightness → **Auto-Lock → Never** while driving. The page shows a reminder.
- Safari limits web pages to 60 frames per second, even on 120 Hz iPhones.

## Features

**Dashboards**
- **Display 1, 2 and 3**: three pages you lay out yourself, with separate layouts for landscape and portrait. Swipe or tap the tabs to switch.
- Long-press to add, edit, move or delete an item: value readouts, gauges, small and linear gauges, symbols, warning and shift lights, clock, switches and the live car.
- Shift lights inside the needle, glow on lit lights, smooth needles that glide between updates at the screen's full refresh rate.
- Preset and saved layouts, background picture per display, and export/import of all settings in one `.mecu` file.

**Drive tab**
- The Nissan Patrol drawn live, with turning wheels, motion blur, exhaust smoke and backfire flames. It tilts with the slope (can be turned off).
- Pages: Home, Drift, Handling, Shift, Clutch, Throttle, Engine, Dyno, Bus and Settings.
- Drift scoring, rev-match and clutch-kick counters, G-forces, recorder and scores.
- Gear shown from the ECU, or guessed from rpm and speed with ratios you can set or capture while driving.
- Adjustable rev limit (default 6000 rpm), car size, weight and air drag (Patrol defaults included).

**Full-screen gauges and themes**
- Full-screen gauge and dash themes, picked from live previews. Swipe for the next gauge, tap for the next look, long-press to exit.
- A theme editor, plus a free community marketplace to share and install themes and layouts.

**Look**
- 12 high-contrast palettes made to read well in sun and at night, plus the classic and colour board palettes, or your own colours.
- Fonts: Eurostile, Exo, Exo 2, Lambo and the Drive tab fonts.
- Units: km/h or mph, °C or °F, kPa, Bar or PSI.

**Android app only**
- Direct Bluetooth to the ECU, phone GPS sent to the ECU, data log and ECU error codes (Log and Diag. tabs), bridge mode.

## What's new in 1.1.8

- Smooth, springy animations: the top-bar highlight glides between tabs, pages slide in, menus and dialogs pop in, and the tyre pad pops up. Live values never wait on them.

## What's new in 1.1.7

- Tyre pressures on the Drive tab start at 35 PSI; tap a tyre to type any value (ALL 4 sets every tyre).
- App icon fits every Android launcher shape, with a themed icon on Android 13+. New, clearer favicon.

## What's new in 1.1.6

- New brand art: the 3mr' monkey in the top bar, as the app icon and on this site.

## What's new in 1.1.5

**New**
- Drive tab car with turning wheels, blur, smoke and backfire flames, plus a rear view on the Drift page.
- Gear from speed, set in Setup → Connect or the Drive tab (the two stay in sync).
- Rev limit and car size settings; Patrol defaults for weight and air drag; tilt on or off; glass panels style.
- 12 new high-contrast palettes, shown a page at a time in Setup.
- Update check in the app, and the APK is always downloadable from this site.

**Changed**
- Setup and every long-press menu now use the Drive tab look, in your palette's colours.
- The APK is about half the size: 14 MB instead of 29 MB.

**Removed**
- The Drag tab, the TOP/AUTO view buttons, and the map, navigation and search screens.

## Permissions and privacy

| Permission | Why |
|---|---|
| Nearby devices / Bluetooth | Find and connect to your MaxxECU |
| Location | GPS speed, shown on the dash and sent to the ECU |
| Internet, WiFi state | Bridge mode, the marketplace and the update check |
| Foreground service, notifications, wake lock | Keep the bridge running with the screen off, and show that it is on |

- GPS and ECU data stay on your own devices. In bridge mode, browsers on your WiFi or hotspot see them.
- The marketplace only sends what you choose to share. Signing in uses an email code.
- No ads, no analytics, no tracking.

## Check your download

- Signing certificate: `CN=3MR, O=3MR`, SHA-256 `b689f3081c1ae23798ddd7610c10c50d297be27e94111f9883ffee117dd3e135`
- `3MR.apk` (1.1.8) SHA-256: `f15c8d7d20acf9ef40f21f6c043fd3e938877403248a27273310ce3eb4f7d9d8`

```bash
shasum -a 256 3MR.apk
```

## BlackBerry 10

BlackBerry 10 runs Android apps as Android 4.3, which is too old for the main app. **[3MR-BB.apk](3MR-BB.apk)** (short link: [bb.apk](bb.apk)) is a small separate app, "3MR BB", made for the square screen (Porsche Design P9983, Q10, Passport, or any Android 4.3+ device).

1. Copy the APK to the phone and open it in File Manager to install.
2. Pair the MaxxECU in BlackBerry's Bluetooth settings.
3. Open 3MR BB, tap the dash → Setup → tap your ECU. If it isn't listed, tap **Search for ECU**, then **Connect**.
4. If it doesn't connect, Setup → **Connection log** shows each attempt and its error.

It shows RPM, GPS speed, gear, coolant, oil temperature and pressure, AFR, boost and battery. It doesn't have the editable layouts, themes, bridge or Drive tab. It hasn't been tested on a real BlackBerry yet.

`3MR-BB.apk` SHA-256: `598ed53ccecb79cea348641d1e614d73b0acf6346a21b794079cce02a441d9f5`

## Known limits

- GPS speed updates only as fast as the phone's GPS chip (most give one fix a second). The needle glides between fixes.
- 120 FPS needs a 120 Hz screen.
- On the car WiFi (plain `http://`), browsers can't use their own GPS, so they use the bridge phone's. This site (`https://`) uses the browser's own GPS and asks for location.
- Check gauge readings against real speed and rpm in your car.

## Files in this repository

| File | What |
|---|---|
| `index.html`, `threemr.js`, `*.wasm`, `composeResources/` | The web app (Kotlin Compose for web) |
| `3MR.apk` | The Android app, latest version |
| `version.json` | Latest version, read by the app's update check |
| `3MR-BB.apk`, `bb.apk` | The BlackBerry 10 app |
| `site.webmanifest`, icons | Home-screen app icons |

---

3MR is an independent app. MaxxECU is a trademark of its owner; 3MR is not made or endorsed by them.
