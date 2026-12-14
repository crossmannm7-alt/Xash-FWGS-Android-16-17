# Xash FWGS (Andr16+) — Half-Life on Android 16 & 17

A compatibility port of [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs) — the open-source Half-Life (GoldSrc) engine — for **Android 16** (API 36) and **Android 17** (API 37) devices.

Play Half-Life and its mods on modern Android phones. Built from the latest FWGS master with all game libraries bundled.

## Fixed in this port
- **Crash on launch fixed** — the old "dlopen failed: library `libclient_android_arm64.so` not found" error is gone; client, server and menu libraries are now bundled inside the APK
- **Predictive back gesture** — the back gesture now opens the in-game menu instead of closing the app (Android 13+/16+ behavior)
- **Android 16 edge-to-edge** — enforced full-screen layout handled correctly
- **16 KB page-size support** — compatible with modern devices

## Download
Grab the latest APK from the [Releases](../../releases) page (arm64, ~15 MB).

## Install
1. Download and install the APK
2. Copy your game files (`valve/` folder) into the `xash` folder on your device
3. Launch **Xash FWGS (Andr16+)** and play

> You need your own copy of the game data (e.g. from Half-Life on Steam).

## Technical details
- compileSdk 37 / targetSdk 36 / minSdk 21
- Gradle 9.3.1, AGP 9.1.1, NDK r29
- All ABIs supported in the universal build: arm64-v8a, armeabi-v7a, x86

## Build from source
```bash
cd android
./gradlew.bat :app:assembleRelease   # Windows
```
Requires JDK 25, Android SDK + NDK r29, Python 3 with `pip install cmake ninja`, and the submodules checked out.

## Credits
- [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs) — Flying With Gauss, GPLv3
- This port: crossmanm7-alt

## License
GPLv3, same as upstream. Game assets are not included.
