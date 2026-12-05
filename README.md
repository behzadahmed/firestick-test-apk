# Fire Stick test APK

Temporary **Lite debug** build for testing remux buffers, IEC DTS-HD MA / DTS:X, and DV7 / dual-meta HDR10 strip on Fire Stick (Fire OS **32-bit ABI**).

Login is configured with the same public Nuvio project URL/key as the official 2.0.8 release, so QR / email sign-in should work.

## Download (use armv7 on Fire Stick)

Fire TV Stick models (including 4K Max 2nd gen `AFTKRT`) use a **32-bit** application ABI. Install the **armv7** APK, not arm64.

- [APK armv7 (Fire Stick)](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-armv7-firestick-debug.apk)
- [ZIP armv7](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-armv7-firestick-debug.zip)

## After install

1. Open **Nuvio Legacy**
2. Scan the QR with your phone, or use email/password
3. Uninstall the old test APK first if install fails (same package: `space.nuvio.nativelegacy.strictdebug`)

Optional (phones / 64-bit Android TV boxes only):

- [APK arm64](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-arm64-firestick-debug.apk)
- [ZIP arm64](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-arm64-firestick-debug.zip)

## Notes

- Lite = no P2P motor
- Built without libcurl/libjpeg/libwebp — some posters may be blank; focus on remux / DTS / DV playback
- Source branch: `cursor/firestick-remux-dv7-dts-6bfa` in nuvio-native-legacy
