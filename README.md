# OrangeFox Recovery for the Samsung Galaxy M32 4G

Unofficial OrangeFox Recovery R12.0 builds for the Galaxy M32 4G with separate packages per model:

- **SM-M325FV (EU):** `OrangeFox-*-EU-*` — current build 2026-12-14, verified on device
- **SM-M325F (India):** `OrangeFox-*-IN-*` — current build 2026-12-18, rebuilt from the current source with the India recovery DTBO; on-device validation pending tester confirmation

Both models share the recovery kernel and ramdisk, but use model-specific recovery DTBOs (`-EU-` vs. `-IN-`). The current builds include the runtime Android security-patch reader needed for December 2026 and newer ROMs; older builds up to 2026-12-10 use a baked patch level and may not show the PIN prompt on those ROMs. Always download the recovery package and LineageOS ROM ZIP matching your exact model.

## Download and install

- [Latest OrangeFox release](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest): model-specific Odin AP tars (`-EU-` / `-IN-`), raw recovery images, `SHA256SUMS`, and per-build provenance files.
- [Installation guide](INSTALL.md): flash OrangeFox from Samsung Download Mode.
- LineageOS installation: [SM-M325FV (EU)](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/blob/main/INSTALL.md) · [SM-M325F (India)](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/blob/main/INSTALL.md).

Back up your data off-device first. This port requires an unlocked bootloader. Never relock the bootloader while custom firmware is installed.

## Credits

[OrangeFox Recovery Project](https://gitlab.com/OrangeFox), [TeamWin](https://github.com/TeamWin), and [samsung-mt6768-aosp](https://github.com/samsung-mt6768-aosp). The kernel is based on the [Galaxy M32 Linux kernel tree](https://github.com/InkAssists/android_kernel_samsung_mt6768/tree/m32-development-20261129).
