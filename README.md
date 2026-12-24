<img src="assets/icon.png" width="96" height="96" alt="Mi Camera launcher icon" align="right">

# Mi Camera for evergo

Standalone Xiaomi Camera port for the **Redmi Note 11T 5G (evergo)** running ZeroOne on Android 17. This is an unofficial community build. Compatibility with other devices and ROMs is unverified.

[**Download the APK**](https://github.com/parthibanxd/MiCamera-evergo/releases/latest/download/MiCamera-Evergo-Adaptive.apk) · [Releases and checksums](https://github.com/parthibanxd/MiCamera-evergo/releases)

## Install

1. Download `MiCamera-Evergo-Adaptive.apk` from Releases and open it on the phone.
2. Follow Android’s installation prompts and allow camera access when you open the app. The standalone build needs no root or ROM flash.
3. Open **Photo → Beautify → Filters** on the rear camera. Tap **Normal** to restore the original colours.

This build uses `com.android.camera` and can coexist with Aperture. If Android reports a package conflict, check whether another camera uses the same package name and a different signing key. Leave the system camera installed.

## Colour profiles

![Four custom colour profiles applied to a generated test scene](assets/profiles.png)

| Profile | Look |
| --- | --- |
| Authentic | Warm highlights, cool shadows and gentle contrast |
| Vibrant | Brighter midtones and richer colour |
| Mono | Soft black and white with lifted shadows |
| Noir | High-contrast black and white with deeper shadows |

The illustration uses a generated scene. These are original colour profiles. To try the optional device badge, enable **Settings → Watermark → Device watermark** and enter `EVERGO FRAME` as the custom text.

## Test results

| On the Redmi Note 11T 5G | Result |
| --- | --- |
| Rear Photo | Live preview at 0.6×, 1× and 2× |
| Front Photo | Live preview and switching back to rear worked |
| Portrait, Night and Pro | Each mode opened with live frames |
| Video | Front and rear previews worked, including rear 1080p |
| Filters | All four profiles loaded in the live renderer |
| Saved media | Photo saving, recorded video, audio, watermark and portrait blur still need testing |

The port uses standard Camera2 capabilities. Xiaomi parallel processing, separate portrait depth output and electronic video stabilization are disabled. Some accessibility labels can show the previous selection. Android may block temporary brightness adjustments. Flash, HDR, 50 MP and other specialized modes are unverified.

## Verify the download

Download the APK and its matching `.sha256` file into the same directory. On Linux, run the following command.

```sh
sha256sum -c MiCamera-Evergo-Adaptive.apk.sha256
```

| Build detail | Value |
| --- | --- |
| App version | 4.5.003090.0 (450030900) |
| Signing certificate SHA-256 | `61ba5ac42c60faf99e8463c33d097dedde38cb5acfc9731174181875a5268ab6` |

## Credits

Based on Xiaomi Camera from the [everpal community HyperOS camera port](https://github.com/miuicamera-everpal/vendor_xiaomi_miuicamera-everpal/tree/bbc8a58358d038ab44a8e376a22bcc6e58961641). Xiaomi retains its rights in the original camera software and branding. This repository hosts release documentation and artwork. The installable APK is attached to GitHub Releases.
