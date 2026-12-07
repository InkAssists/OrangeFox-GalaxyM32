# Install OrangeFox — Galaxy M32 4G (SM-M325FV)

1. Check the model in Samsung Settings or Download Mode: **SM-M325FV only**. The tested Samsung firmware baseline is `M325FVXXSCDYD1`. Do not downgrade just to match it; Samsung bootloader rollback restrictions apply.
2. Back up your data off-device and unlock the bootloader before flashing. Unlocking wipes the device. Keep the bootloader unlocked while any custom firmware is installed.
3. Download OrangeFox from [Releases](https://github.com/InkAssists/OrangeFox-GalaxyM32/releases/latest) and compare the file's SHA-256 with `SHA256SUMS` before flashing.
4. Power off. Hold **Volume Up + Volume Down** while connecting the phone to the computer via USB. At the warning screen, press **Volume Up briefly** to enter Download Mode. Confirm the model again.
5. Flash **only the recovery partition** using one of these options:
   - **Odin (Windows):** load `OrangeFox-GalaxyM32-SM-M325FV-AP.tar` in **AP**. Disable **Auto Reboot**. Leave the other slots empty and **Re-Partition** off. Wait for **PASS**.
   - **[Samloader](https://github.com/topjohnwu/samloader-rs) (Linux, tested path):** extract `recovery.img` from that tar, then run `samloader flash --no-reboot -f recovery.img`. The exact basename selects the recovery partition.

   Do not add a PIT or flash a separate `vbmeta` disabler or multidisabler for this procedure.
6. With USB still connected, hold **Volume Down + Side key** until the screen goes black, then immediately switch to **Volume Up + Side key** to boot OrangeFox directly. Do not allow Samsung Android to boot first, as it may restore stock recovery. Confirm the OrangeFox main menu appears before proceeding.
7. To install LineageOS, continue with the [EU ROM guide](https://github.com/InkAssists/LineageOS-UNOFFICIAL-GalaxyM32-SM-M325FV/blob/main/INSTALL.md). Flashing OrangeFox alone does not install the ROM.
