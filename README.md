# Fire Stick test APK

Temporary **Lite debug** build for testing remux buffers, IEC DTS-HD MA / DTS:X, and DV7 / dual-meta HDR10 strip on Fire Stick 4K Max (arm64).

## Download

- [APK](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-arm64-firestick-debug.apk)
- [ZIP](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-arm64-firestick-debug.zip)

## Install notes

- Package id: `space.nuvio.nativelegacy.strictdebug` (does not overwrite a release install)
- Lite = no P2P motor
- Built without libcurl/libjpeg/libwebp — some posters may be blank; focus on remux / DTS / DV playback

Source branch (not pushable from this agent): `cursor/firestick-remux-dv7-dts-6bfa` in nuvio-native-legacy.
