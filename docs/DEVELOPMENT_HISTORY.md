# Development history

This is a summary reconstructed from the project work notes and the December 6, 2026 build record. It records known actions and outcomes, not every command entered.

## Board and bootloader

- Target board: Radxa Cubie A5E, 1 GB RAM.
- Build target: `sunxi/cortexa53`.
- U-Boot source version observed: `2026.04`.
- Main ImmortalWrt source commit: `73bc086a62f951d96e5d7404f04c4d73e141cad2`.
- The project archived a U-Boot DRAM patch and two Ethernet-related U-Boot patches under `patches/uboot/`.
- The developer reported these final DRAM values as boot-tested:
  - TPR6 = `0x3a000000`
  - TPR10 = `0x882f3333`
  - TPR11 = `0xe6e6e2e3`
  - TPR12 = `0x38383031`
- A U-Boot package compile completed with `make package/boot/uboot-sunxi/compile V=s -j2`.

## Toolchain and package build

- AArch64 musl GCC 14.4.0 toolchain was built.
- Toolchain files were observed under `staging_dir/toolchain-aarch64_cortex-a53_gcc-14.4.0_musl/`.
- The build host had approximately 2 GB RAM; the developer selected `make -j4` for the full build.

## Wi-Fi and Ethernet

- The AIC8800D80 SDIO Wi-Fi driver and firmware packages were selected.
- The Wi-Fi MMC1 device-tree patch and AP setup script are archived in this repository.
- The final manifest included `kmod-aic8800-sdio`, `aic8800-sdio-firmware` and `wpad-openssl`.
- The developer confirmed the final rebuilt firmware booted and Wi-Fi worked.
- Ethernet operation was also confirmed on the final rebuilt image.
- The U-Boot Ethernet patches are archived under `patches/uboot/`.

## Root filesystem expansion

- Requirement: 1024 MB initial EXT4 root partition with automatic expansion.
- The final manifest included `parted`, `libparted`, `e2fsprogs`, `resize2fs` and `block-mount`.
- The committed service is `files/etc/init.d/rootfs-expand`.
- The committed startup symlink is `files/etc/rc.d/S99rootfs-expand`, targeting `../init.d/rootfs-expand`.
- Shell syntax passed and the service was found in the built root filesystem.
- Actual on-device partition and filesystem expansion has **not** been verified.

## Final firmware build — December 6, 2026

The final image was generated in:

```
bin/targets/sunxi/cortexa53/immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz
```

Related outputs included the initramfs image, manifest, checksum list, configuration, feed metadata and version metadata. The developer reported that `sha256sum -c sha256sums` passed for all listed artifacts.

Version string: `r0-73bc086`.

The image was flashed and booted; Ethernet and Wi-Fi were confirmed working.

## Remaining evidence gaps

- Resolved revisions for routing, telephony and video feeds were not captured.
- Exact host Ubuntu release and complete dependency list were not recorded.
- No clean-room build from this project repository has been demonstrated.
- Firmware image binaries are not stored in this repository; metadata and checksums are.
- No on-device storage expansion test result is available.
- Full serial boot logs and memory stress-test results are not archived.
