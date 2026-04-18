# Upstream / Fork Provenance

This repository was seeded from an existing fork of the original Ankiwear
project, which is no longer maintained. It exists so the app can keep working
on modern Wear OS devices (e.g. Galaxy Watch 2024) paired with current
AnkiDroid builds.

## Lineage

- **Original project** (last active 2017):
  https://github.com/wlky/AnkiDroid-Wear
  Play Store app id: `com.yannik.wear.anki`

- **Maintained fork (baseline for this repo)**:
  https://github.com/JasperD2002/AnkiDroid-Wear
  Imported commit: `f626df8eb1abd68849d2a3ce717319d5b5881b41` (branch
  `master`, "README instructions", Feb 2026).
  Latest release asset: `vJ2k-Fork.2` (Feb 2023 tag, updated APKs since).

- **Known-working AnkiDroid pair (per fork README)**:
  AnkiDroid **2.20.1** (23 Dec 2024, anki 24.11 / c47638ca, fsrs 1.4.3).
  The fork's README marks newer AnkiDroid releases as unsupported; if
  you are on 2.21+, expect to update the AnkiDroid API dependency in
  `mobile/build.gradle` and retest.

## Local changes on top of the fork

- `build.gradle` (root): replaced deprecated `jcenter()` with
  `mavenCentral()` + `google()`; consolidated duplicate Google Maven
  entries; added `jitpack.io` at the `allprojects` level (the AnkiDroid
  API dep `com.github.ankidroid:Anki-Android:api-v1.1.0` is hosted
  there). `jcenter` has been read-only since 2021 and artifacts fail
  to resolve without this change.

## Build

Requires JDK 17 and Android SDK platform 32 installed.

```
./gradlew :mobile:assembleDebug :wear:assembleDebug
```

Outputs:
- Phone APK: `mobile/build/outputs/apk/debug/prefix_debug_<version>.apk`
- Watch APK: `wear/build/outputs/apk/debug/wear-debug.apk`

## Sideloading to a modern Wear OS watch

Wear OS 3+ (Galaxy Watch 4 and newer, Pixel Watch) no longer delivers
watch apps through the phone Play Store automatically, and direct ADB
over Wi-Fi is not exposed in the stock Galaxy Watch UI. The working
path is:

1. Install the phone APK on your Android phone (enable
   "Install unknown apps" for your file manager if needed).
2. Open AnkiDroid and grant the Ankiwear mobile app the
   `com.ichi2.anki.permission.READ_WRITE_DATABASE` permission when
   prompted.
3. On the watch, install **WearInstaller2** from the Play Store:
   https://play.google.com/store/apps/details?id=org.freepoc.wearinstaller2
4. Upload the watch APK to WearInstaller2 (it uses the Wear Data Layer
   to transfer the APK from phone to watch) and install it.
5. Launch Ankiwear on the watch. It should discover the phone app over
   the Data Layer and populate the deck list.

## Known open questions for AnkiDroid 2.21+

If the deck list fails to populate or reviews don't sync back to
AnkiDroid on 2.21+, the most likely culprit is the AnkiDroid API
dependency being pinned to `api-v1.1.0`. Check:

- `mobile/build.gradle` — bump `com.github.ankidroid:Anki-Android`
  coordinate to match the AnkiDroid API release compatible with
  your installed AnkiDroid build.
- `mobile/src/main/java/com/yannik/anki/WearMessageListenerService.java`
  — this is the service that reads AnkiDroid's content provider and
  relays cards to the watch. Any schema change on the AnkiDroid side
  shows up here.
