# Fire Stick test APK

Temporary **Lite debug** build for testing remux buffers, IEC DTS-HD MA / DTS:X, and DV7 / dual-meta HDR10 strip on Fire Stick (Fire OS **32-bit ABI**).

## Download (use armv7 on Fire Stick)

Fire TV Stick models (including 4K Max 2nd gen `AFTKRT`) use a **32-bit** application ABI. Install the **armv7** APK, not arm64.

- [APK armv7 (Fire Stick)](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-armv7-firestick-debug.apk)
- [ZIP armv7](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-armv7-firestick-debug.zip)

Optional (phones / 64-bit Android TV boxes only):

- [APK arm64](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-arm64-firestick-debug.apk)
- [ZIP arm64](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-arm64-firestick-debug.zip)

## Install notes

- After install the launcher name is **Nuvio Legacy**
- Package id: `space.nuvio.nativelegacy.strictdebug` (does not overwrite a release install)
- Lite = no P2P motor
- Built without libcurl/libjpeg/libwebp — some posters may be blank; focus on remux / DTS / DV playback

Source branch (not pushable from this agent): `cursor/firestick-remux-dv7-dts-6bfa` in nuvio-native-legacy.
