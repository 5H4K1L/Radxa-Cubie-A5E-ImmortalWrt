# Development history

This is a chronological summary reconstructed from the project work notes. It records observed actions and outcomes, not every command ever entered.

## Board and bootloader work

- Target board: Radxa Cubie A5E, 1 GB RAM.
- Build target: `sunxi/cortexa53`.
- U-Boot source version observed: `2026.04`.
- A board-specific U-Boot patch was maintained at:
  `package/boot/uboot-sunxi/patches/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch`.
- The developer supplied four DRAM timing values that had booted the board the previous day:
  - TPR6 = `0x3a000000`
  - TPR10 = `0x882f3333`
  - TPR11 = `0xe6e6e2e3`
  - TPR12 = `0x38383031`
- The developer requested all A5E DRAM timing values in the patch be replaced with the boot-tested values, rather than leaving old A5E values in place.
- TPR2 was removed from the edited patch.
- The developer reported the generated U-Boot `.config` contained the four values and the U-Boot package build completed.

## Toolchain and package build

- AArch64 musl GCC 14.4.0 toolchain was built.
- Toolchain runtime files were verified under:
  `staging_dir/toolchain-aarch64_cortex-a53_gcc-14.4.0_musl/`.
- U-Boot package compile command:
  `make package/boot/uboot-sunxi/compile V=s -j2`.
- The build host was constrained to approximately 2 GB RAM; the user selected `make -j4` for the full build.

## Wi-Fi work

- AIC8800 SDIO driver and firmware packages were selected.
- A board-specific patch was referenced:
  `target/linux/sunxi/patches-6.18/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch`.
- AP setup script:
  `files/etc/uci-defaults/99-wireless-ap`.
- Final manifest included `kmod-aic8800-sdio`, `aic8800-sdio-firmware`, and `wpad-openssl`.
- Developer ultimately confirmed the final rebuilt firmware booted and Wi-Fi worked.

## Root filesystem expansion

- Requirement: 1024 MB initial EXT4 root partition with automatic expansion.
- Required tools were added and found in the final manifest: `parted`, `libparted`, `e2fsprogs`, `resize2fs`, `block-mount`.
- The expansion service was initially placed in top-level `files/`; a build search did not find it where expected.
- It was then copied into `package/base-files/files/etc/init.d/rootfs-expand` with startup symlink under `package/base-files/files/etc/rc.d/S99rootfs-expand`.
- Shell syntax passed.
- After rebuild, the service was found in the built root filesystem.

## Final firmware build — December 6, 2026

The final image was generated at approximately 17:17 local build time:

```
bin/targets/sunxi/cortexa53/immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz
```

Related outputs:
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-initramfs-kernel.bin`
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e.manifest`
- `sha256sums`

The checksum verification command `sha256sum -c sha256sums` reported OK for all listed artifacts.

The developer flashed the image and confirmed successful boot, Ethernet operation and Wi-Fi operation.

## Known gaps in this historical record

- Exact upstream source URL and commit SHA.
- Full `.config` and feeds revisions.
- Exact contents of custom U-Boot and device-tree patches.
- Exact contents of AP and root-expansion scripts.
- Full package selection history.
- Complete serial boot logs and memory test output.
- On-device proof that automatic root expansion completed.

These gaps must be filled from the actual local source checkout and board test results.