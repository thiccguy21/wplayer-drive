# Wplayer Drive 1.3.0

[Download the ARMv7 APK](https://github.com/thiccguy21/wplayer-drive/releases/download/v1.3.0/Wplayer-Drive-1.3.0-armv7.apk) · [Release notes](https://github.com/thiccguy21/wplayer-drive/releases/tag/v1.3.0) · [Buildable source](Wplayer-Drive-source.zip)

This version updates Drive 1.2.0 and 1.2 Test in place and installs separately from 1.0.
A standalone, unofficial Android USB video player for landscape ARMv7 head units. The Java interface and Rust JNI adapter use playback libraries from [Wplayer v0.1.32](https://github.com/rapidrabbit76/Wplayer/releases/tag/v0.1.32). This package installs alongside the original app.

## First drive

1. Park before setting up playback. Use video only while parked or on a passenger display.
2. Insert the USB drive and open **Wplayer Drive**. Choose **Pick folder** for access to just one directory. For the root, tap **USB drives**, grant direct storage access if prompted, select the drive and choose **Play this folder**. Android must mount the drive and expose it to apps.
3. Shuffle is on by default. Tap the video to see the queue, decoder, seek bar and transport controls. Turn on **Settings → Include subfolders** for nested libraries.
4. For a black screen or stutter, try **Settings → Decoder → Compatibility** or **Android player**. Hardware support varies by video profile and firmware.

## Startup and permissions

The app remembers the folder, video, shuffle seed and position locally. While open it watches for storage mount events and retries a missing folder for about 30 seconds at startup. For ignition resume, configure the head unit to open the app on startup. Android media sessions support next, previous and play/pause when the firmware routes the controls. Playback stops when the app leaves the foreground.

The app requests no internet access. The system folder picker is the narrower permission option. Direct drive browsing uses All files access on Android 11+ or read permission on older systems. The app never edits your videos. To revoke direct access use Android Settings. Clearing history in the app clears saved preferences and releases folder grants.

## Status

Release for **armeabi-v7a**. Android 10+ uses libmpv with MediaCodec and software options. Android 8–9 uses only the platform player. ARM64-only devices cannot install this package. No physical head unit testing has been performed. Host tests cover folder filtering, recursion, shuffle, wraparound and restoring queue order. The supplied APK is signed with a local test certificate. A build signed with a different key requires uninstalling this one first.

## Source and license

GPL-3.0-or-later. The JNI adapter adapts the surface handling and player settings from [rapidrabbit76/Wplayer](https://github.com/rapidrabbit76/Wplayer/tree/v0.1.32/rust/wplayer-core/src). Changes include a dedicated touch interface, USB source discovery, folder picker, playback queue and Android player fallback. This distribution uses the ARMv7 libmpv, FFmpeg and libc++ binaries from that release. See LICENSE, THIRD_PARTY_NOTICES.md and upstream-native for source locations, versions, patches and build scripts. The upstream inventory includes components exclusive to the original app.

## Rebuilding on Linux

Install OpenJDK 21, Android SDK platform 35 and build tools 35.0.0, zip, unzip and binutils. Install Python 3 and the Rust llvm-tools-preview component. Use Rust 1.85 with the armv7-linux-androideabi target. Set SDK to an absolute working directory containing [ecj.jar 3.38](https://repo.maven.apache.org/maven2/org/eclipse/jdt/ecj/3.38.0/ecj-3.38.0.jar) and [wp.apk](https://github.com/thiccguy21/wplayer-drive/releases/download/v1.0.0-test/Wplayer-Drive-armv7.apk). The script checks the release digest before extracting libraries.

```bash
export SDK="$HOME/drive-deps"
export BT="$ANDROID_HOME/build-tools/35.0.0"
export ANDROID_JAR="$ANDROID_HOME/platforms/android-35/android.jar"
export RUSTC="$(rustup which rustc)"
export LLD="$(rustc --print sysroot)/lib/rustlib/x86_64-unknown-linux-gnu/bin/rust-lld"
export KEYSTORE="$HOME/drive-test.jks"
read -rs -p 'Test keystore password: ' KPASS
export KPASS
# Run this once to create a new local test key
keytool -genkeypair -keystore "$KEYSTORE" -storepass:env KPASS -alias drive -keyalg RSA -keysize 3072 -validity 9000 -dname 'CN=Drive Test'
bash tests/run.sh
bash build.sh
python3 tests/package.py
```

Output is out/Wplayer-Drive-1.3.0-armv7.apk. Keep the signing key outside the repository.

## Playback in 1.3.0

For 720p30 HEVC start with **Settings → Performance and cache → Low-power preset**. This selects Auto on Android 10+, adaptive catch-up, automatic thread count and no thumbnails. Switch Previews back to Adaptive to see the grid images again. The Android player is the only backend on Android 8–9. CPU thread, catch-up and read-ahead settings apply to mpv only.

In Auto, mpv tries MediaCodec with GPU output and can fall back to software. If startup fails, Drive can retry the same video using Direct, Compatibility, Android player and Software. Manual settings pin the selected mode. Direct and Android output fit the video to the screen. Firmware may still report successful playback on a blank screen. Try Compatibility in that case. No setting adds hardware HEVC support to an unsupported chip.

The HEVC decoder report includes Android's advertised 720p30 capabilities and a playback snapshot. D and V count decoder and video output drops separately. Filter fps estimates filter throughput. A/V offset and buffered time are shown when available. The Android player lacks mpv counters. The startup watchdog can report a blocked native open but cannot forcibly unwind a frozen driver.

Compatible mpv sessions can stay open at normal end of file. The player checks for stalled playback clocks and delays expensive preview work during startup or playback pressure. Auto can enable decoder frame dropping after repeated overload and restore normal output after recovery. This trades some video frames for closer sync. For USB troubleshooting, compare the same video on internal storage before enabling read-ahead.

A readable saved video can start while the directory refreshes. New shuffle each cycle is optional. The local SQLite index reuses tags for unchanged files and stores history separately from resume checkpoints. Previews use a memory cache and a disk cache pruned at 64 MiB or 4,000 entries. Files without dependable size and modification data get session-only previews.

## Library

Choose a USB folder first. Use Library on the player or home screen to switch between a thumbnail grid and a list. A tap plays the selected video. Hold a tile to star it and use Favorites to filter. The search box checks words across file name, tags, year and folder, with case and accent folding. Clear removes the search words. The current folder is the library. Turn on Include subfolders to cover the full drive.

Choose Sort and toggle ascending or descending. The 17 choices are file name, title, artist, album, track number, year, duration, modified date, file size, pixel count, folder, extension, last played, play count, favorites, queue order and random. Sorting and filtering affect browsing only. The player follows its existing queue. Select Random again for another order. Play counts measure starts with a reported position rather than completed plays.

The browser reads tags on one low-priority worker, generates visible previews and caches them locally. Adaptive previews on Android 10+ can use a silent mpv frame when the Android retriever fails. Pause software playback to allow the fallback. Missing tags fall back to file names, with a placeholder for unavailable images. Android Settings → Apps → Wplayer Drive 1.3 → Storage → Clear storage removes all local data. Host tests do not cover screen layout, Android storage, on-device thumbnail decoding or the speed of real hardware.
