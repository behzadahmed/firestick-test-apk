# Fire Stick test APK

Temporary **Lite debug** build for testing remux buffers, IEC DTS-HD MA / DTS:X, and DV7 / dual-meta HDR10 strip on Fire Stick (Fire OS **32-bit ABI**).

Login uses the same public Nuvio project config as official 2.0.8.

## Arc with the Legacy look (armv7, Fire Stick)

Nuvio Arc with Legacy colours/font/poster focus. Launcher name: **Nuvio Legacy Arc**. Package: `com.nuvio.tv.test.legacyarc` (installs next to Arc and native Legacy).

- [APK](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-Legacy-Arc-armv7-firestick.apk)
- [ZIP](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-Legacy-Arc-armv7-firestick.zip)
- Source changes: [`patches/arc-legacy-look.patch`](patches/arc-legacy-look.patch)

**If install failed before:** that build had a bad signature. Use this new file. Uninstall any failed "Nuvio Legacy"/"Nuvio Legacy Arc" first, then install the ZIP or APK above.

## Legacy native build (armv7 for Fire Stick)

- [APK armv7 (Fire Stick)](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-armv7-firestick-debug.apk)
- [ZIP armv7](https://github.com/behzadahmed/firestick-test-apk/raw/main/Nuvio-2.0.8-android-lite-armv7-firestick-debug.zip)

## Latest fix

Fire Stick advertises native DTS-HD but it freezes. This build **forces IEC 61937** for DTS/DTS-HD/DTS:X instead of native passthrough. If IEC cannot open, it falls back to FFmpeg decode (not the broken native path).

After install, open **Nuvio Legacy**, play a DTS remux. You may still see “Áudio DTS nativo” (toast wording), but playback should move and audio should reach eARC.

## Notes

- Package: `space.nuvio.nativelegacy.strictdebug`
- Uninstall the previous test APK before installing if needed
- Lite = no P2P; posters may be blank without libcurl/libjpeg
