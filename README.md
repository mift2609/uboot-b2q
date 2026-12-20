# uboot-b2q

U-Boot build for Samsung Galaxy Z Flip3 5G (SM-F711B / b2q, Qualcomm SM8350).
Built on GitHub Actions from u-boot master + SM8350 support series (Dec 2026)
+ b2q DT + qcom-phone config fragment.

Artifacts: `u-boot.bin`, `u-boot.dtb`, `u-boot.map`, `.config`, `build.log`.

Intended use: package `u-boot.bin` into Samsung boot image v3, flash to BOOT
(`sda19`) with DTBO wiped (see pmOS/Nura b2q wiki), so U-Boot loads the
OpenWrt mainline kernel + DT instead of Samsung ABL corrupting it.
