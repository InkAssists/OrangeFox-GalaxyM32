# Install OrangeFox — Galaxy M32 4G

1. Check your model in Samsung Settings or Download Mode: **SM-M325FV (EU)** or **SM-M325F (India)**. Use stock firmware for your own model. The full EU installation test used `M325FVXXSCDYD1`; do not cross-flash stock firmware or downgrade just to match that baseline.
2. Back up your data off-device and unlock the bootloader before flashing. Unlocking wipes the device. Keep the bootloader unlocked while any custom firmware is installed.
3. Download OrangeFox from [Releases](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest) and compare the file's SHA-256 with `SHA256SUMS` before flashing.
4. Power off. Hold **Volume Up + Volume Down** while connecting the phone to the computer via USB. At the warning screen, press **Volume Up briefly** to enter Download Mode. Confirm the model again.
5. Flash **only the recovery partition** using one of these options:
   - **Odin (Windows):** load the release AP tar (e.g. `OrangeFox-GalaxyM32-EU-20261210-AP.tar`) in **AP**. Disable **Auto Reboot**. Leave the other slots empty and **Re-Partition** off. Wait for **PASS**.
   - **[Samloader](https://github.com/topjohnwu/samloader-rs) (Linux, tested path):** extract `recovery.img` from that tar, then run `samloader flash --no-reboot -f recovery.img`. The exact basename selects the recovery partition.

   Do not add a PIT or flash a separate `vbmeta` disabler or multidisabler for this procedure.
6. With USB still connected, hold **Volume Down + Side key** until the screen goes black, then immediately switch to **Volume Up + Side key** to boot OrangeFox directly. Do not allow Samsung Android to boot first, as it may restore stock recovery. Confirm the OrangeFox main menu appears before proceeding.
7. Flashing OrangeFox alone does not install the ROM. Use the ROM ZIP and release instructions for your model: [EU](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/releases/latest) or [India](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/latest). Both ROM guides use this OrangeFox port; the full installation flow was verified on SM-M325FV (EU) with the 2026-12-10 release, and on-device validation of the 2026-12-10 India OTA is still pending tester confirmation. The ROM release assets include a one-time Download Mode package for `dtbo` and `vbmeta`; both partitions live in a bootloader write-protected region, so flash that package once before the first ROM installation. Afterwards every update installs from this recovery alone. Do not cross-flash the ROM ZIPs between models.
