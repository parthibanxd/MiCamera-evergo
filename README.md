# MiCamera-evergo

Xiaomi Camera **4.5.003090.0** from HyperOS 1 for AOSP ROMs on the Redmi Note 11T 5G (`evergo`).

The APK installs alongside Aperture without root. It adds four filters to the rear camera and an optional Redmi Note 11T 5G watermark.

![Filter comparison on an illustrated scene, with the optional device watermark below](assets/profiles.png)

## Install

1. [Download the APK](https://github.com/parthibanxd/MiCamera-evergo/releases/latest/download/MiCamera-Evergo-Adaptive.apk) and open it on your phone.
2. Tap **Install**, then open Mi Camera and allow camera access.

If your ROM ships `com.android.camera` with a different signing key, Android will block the install.

[Release notes and SHA-256 checksum](https://github.com/parthibanxd/MiCamera-evergo/releases/latest)

## Filters and watermark

- **Filters** — In rear **Photo** mode, open **Beautify → Filters**. Choose Authentic, Vibrant, Mono or Noir. Select **Normal** to reset.
- **Watermark** — In **Settings → Watermark**, enable **Device watermark** and set the custom text to `EVERGO FRAME`.

## Tested on

Redmi Note 11T 5G (`evergo`), ZeroOne OS, Android 17.

| Mode | Verified in live preview |
| --- | --- |
| Photo | Front camera, rear 0.6×, 1× and 2×, all four filters |
| Portrait, Night and Pro | Rear camera |
| Video | Front camera and rear 1080p |

## Known limitations

- Electronic video stabilization, Xiaomi’s parallel processing and the separate portrait depth stream are disabled.
- Saved photos, video with audio, portrait blur and the watermark are unverified.

## Credits

Based on the [everpal MiuiCamera port](https://github.com/miuicamera-everpal/vendor_xiaomi_miuicamera-everpal/tree/bbc8a58358d038ab44a8e376a22bcc6e58961641).
