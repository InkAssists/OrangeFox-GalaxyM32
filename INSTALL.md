# Install OrangeFox — Galaxy M32 4G

1. Check your model in Samsung Settings or Download Mode: **SM-M325FV (EU)** or **SM-M325F (India)**. Download the recovery package matching your exact model (`-EU-` for SM-M325FV, `-IN-` for SM-M325F). Use stock firmware for your own model; do not cross-flash stock firmware or downgrade.
2. Back up your data off-device and unlock the bootloader before flashing. Unlocking wipes the device. Keep the bootloader unlocked while any custom firmware is installed.
3. Download the matching OrangeFox build from [Releases](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest) and verify its SHA-256 against `SHA256SUMS` before flashing:
   - **SM-M325FV (EU):** `OrangeFox-GalaxyM32-EU-*-AP.tar` / `OrangeFox-R12.0-Unofficial-m32-EU-*.img`
   - **SM-M325F (India):** `OrangeFox-GalaxyM32-IN-*-AP.tar` / `OrangeFox-R12.0-Unofficial-m32-IN-*.img`

   Use the latest release for December 2026 and newer ROMs; older OrangeFox builds (up to 2026-12-10) use a baked security-patch level and may not show the PIN prompt on those ROMs.
4. Power off. Hold **Volume Up + Volume Down** while connecting the phone to the computer via USB. At the warning screen, press **Volume Up briefly** to enter Download Mode. Confirm the model again.
5. Flash **only the recovery partition** using one of these options:
   - **Odin (Windows):** load your model's AP tar (`OrangeFox-GalaxyM32-EU-...-AP.tar` or `OrangeFox-GalaxyM32-IN-...-AP.tar`) in **AP**. Disable **Auto Reboot**. Leave the other slots empty and **Re-Partition** off. Wait for **PASS**.
   - **[Samloader](https://github.com/topjohnwu/samloader-rs) (Linux, tested path):** extract `recovery.img` from your model's AP tar, then run `samloader flash --no-reboot -f recovery.img`. The exact basename selects the recovery partition.

   Do not add a PIT or flash a separate `vbmeta` disabler or multidisabler for this procedure.
6. With USB still connected, hold **Volume Down + Side key** until the screen goes black, then immediately switch to **Volume Up + Side key** to boot OrangeFox directly. Do not allow Samsung Android to boot first, as it may restore stock recovery. Confirm the OrangeFox main menu appears before proceeding.
7. Flashing OrangeFox alone does not install the ROM. Use the ROM ZIP and release instructions for your model: [EU](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/releases/latest) or [India](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325F/releases/latest). The full installation flow was verified on SM-M325FV (EU); the 2026-12-14 EU recovery and the 2026-12-18 India recovery include the runtime Android security-patch reader for December 2026 and newer ROMs. On-device validation of the 2026-12-18 India recovery and the India ROM is still pending tester confirmation. The ROM release assets include a one-time Download Mode package for `dtbo` and `vbmeta`; both partitions live in a bootloader write-protected region, so flash that package once before the first ROM installation. Afterwards every update installs from this recovery alone. Do not cross-flash recovery or ROM packages between models.
