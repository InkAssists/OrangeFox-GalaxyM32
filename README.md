# OrangeFox Recovery for the Samsung Galaxy M32 4G

Unofficial OrangeFox Recovery port for the Galaxy M32 4G: **SM-M325FV (EU)** and **SM-M325F (India)**. The recovery is shared; LineageOS ROM ZIPs remain model-specific.

## Download and install

- [Latest OrangeFox release](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest): Odin AP tar, raw recovery image, and SHA-256 checksums.
- [Installation guide](INSTALL.md): flash OrangeFox from Samsung Download Mode.
- LineageOS installation: [SM-M325FV (EU)](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/blob/main/INSTALL.md) · [SM-M325F (India)](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/blob/main/INSTALL.md). The full installation flow was verified on SM-M325FV (EU). The India ROM uses the same recovery port; on-device validation of the 20261207 India OTA is pending tester confirmation.

Back up your data off-device first. This port requires an unlocked bootloader. Never relock the bootloader while custom firmware is installed.

## Credits

[OrangeFox Recovery Project](https://gitlab.com/OrangeFox), [TeamWin](https://github.com/TeamWin), and [samsung-mt6768-aosp](https://github.com/samsung-mt6768-aosp). The kernel is based on the [Galaxy M32 Linux kernel tree](https://github.com/InkAssists/android_kernel_samsung_mt6768/tree/m32-development-20261129).
