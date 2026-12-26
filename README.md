# Wplayer Drive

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

Test build for **armeabi-v7a**. Android 10+ uses libmpv with MediaCodec and software options. Android 8–9 uses only the platform player. ARM64-only devices cannot install this package. No physical head unit testing has been performed. Host tests cover folder filtering, recursion, shuffle, wraparound and restoring queue order. The supplied APK is signed with a local test certificate. A build signed with a different key requires uninstalling this one first.

## Source and license

GPL-3.0-or-later. The JNI adapter adapts the surface handling and player settings from [rapidrabbit76/Wplayer](https://github.com/rapidrabbit76/Wplayer/tree/v0.1.32/rust/wplayer-core/src). Changes include a dedicated touch interface, USB source discovery, folder picker, playback queue and Android player fallback. This distribution uses the ARMv7 libmpv, FFmpeg and libc++ binaries from that release. See LICENSE, THIRD_PARTY_NOTICES.md and upstream-native for source locations, versions, patches and build scripts. The upstream inventory includes components exclusive to the original app.

## Rebuilding on Linux

Install OpenJDK 21, Android SDK platform 35 and build tools 35.0.0, zip, unzip and binutils. Use Rust 1.85 with the armv7-linux-androideabi target. Set SDK to an absolute working directory containing [ecj.jar 3.38](https://repo.maven.apache.org/maven2/org/eclipse/jdt/ecj/3.38.0/ecj-3.38.0.jar) and [wp.apk](https://github.com/rapidrabbit76/Wplayer/releases/download/v0.1.32/wplayer-v0.1.32.apk). The script checks the release digest before extracting libraries.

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
```

Output is out/Wplayer-Drive-armv7.apk. Keep the signing key outside the repository.
