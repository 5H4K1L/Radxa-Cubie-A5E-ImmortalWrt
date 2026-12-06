# Build provenance — Radxa Cubie A5E ImmortalWrt

This record describes the local WSL checkout and build artifacts reported by the developer on December 6, 2026. It records observed values and reported tests; it does not claim a clean-room rebuild.

## Main source

- Upstream repository: `https://github.com/immortalwrt/immortalwrt.git`
- Exact source commit: `73bc086a62f951d96e5d7404f04c4d73e141cad2`
- Local checkout: `~/immortalwrt-build/immortalwrt`
- Target: `sunxi/cortexa53`
- Device profile: `radxa_cubie-a5e`
- Kernel observed: `6.18.60`
- U-Boot observed: `2026.04`
- Toolchain observed: AArch64 musl GCC `14.4.0`

## Feed configuration and captured revisions

The checkout's `feeds.conf.default` listed:

```
src-git packages https://github.com/immortalwrt/packages.git
src-git luci https://github.com/immortalwrt/luci.git
src-git routing https://github.com/openwrt/routing.git
src-git telephony https://github.com/openwrt/telephony.git
src-git video https://github.com/openwrt/video.git
```

The generated `feeds.buildinfo` recorded:
- packages: `7a34fbb3596b47fd6d6438263f2d3d578c8f5c7c`
- luci: `6839c87b4da0e8274ab6c0948e688c26447c1547`
- routing, telephony and video: configured in the feed list, but no resolved revisions recorded.

Only `feeds/packages` and `feeds/luci` were present as checked-out directories in the captured local listing. Do not assume the other feed repositories were checked out or used.

## Configuration and custom APK repository

- Complete saved configuration: `configs/cubie-a5e-build.config`
- Generated configuration metadata: `build/2026-12-06/config.buildinfo`
- Feed metadata: `build/2026-12-06/feeds.buildinfo`
- Custom APK repository list: `configs/customfeeds.list`

The local modified file `package/system/apk/files/customfeeds.list` contained:

```
https://downloads.immortalwrt.org/snapshots/packages/aarch64_cortex-a53/packages/packages.adb
```

This is a snapshot repository URL; its contents can change over time. The saved file records the URL used, not an immutable snapshot of the repository contents.

## Board-specific source files archived

| Local source-tree path | Repository path |
|---|---|
| `package/boot/uboot-sunxi/patches/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch` | `patches/uboot/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch` |
| U-Boot GMAC1 patch | `patches/uboot/010-05-configs-radxa-cubie-a5e-enable-the-gmac1-controller.patch` |
| U-Boot second Ethernet DTS patch | `patches/uboot/011-02-arm64-dts-allwinner-a527-cubie-a5e-enable-second-ethernet.patch` |
| `target/linux/sunxi/patches-6.18/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch` | `patches/linux/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch` |
| `files/etc/uci-defaults/99-wireless-ap` | `files/etc/uci-defaults/99-wireless-ap` |
| `package/base-files/files/etc/init.d/rootfs-expand` | `files/etc/init.d/rootfs-expand` |
| `package/base-files/files/etc/rc.d/S99rootfs-expand` | `files/etc/rc.d/S99rootfs-expand` |

The startup symlink is stored in Git with mode `120000` and target `../init.d/rootfs-expand`.

## Build artifacts recorded

Directory in the local build output: `bin/targets/sunxi/cortexa53/`.

The repository archives these metadata files under `build/2026-12-06/`:
- `version.buildinfo`
- `sha256sums`
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e.manifest`
- `config.buildinfo`
- `feeds.buildinfo`

The generated image files were:
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz`
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-initramfs-kernel.bin`

The developer reported that `sha256sum -c sha256sums` passed locally for all generated entries. The binary images themselves are not archived here, so their hashes cannot be independently verified from this repository.

## Reported hardware validation

- The final image booted on the Cubie A5E 1 GB.
- Ethernet operation was confirmed.
- Wi-Fi operation was confirmed.
- Automatic root filesystem expansion was not tested on-device.

## Reproducibility limitations

- This repository is not a full mirror of ImmortalWrt.
- The main source revision and two feed revisions are known; other configured feed revisions were not captured.
- The host Ubuntu release and complete dependency list are unknown.
- A clean-room build from the repository has not been demonstrated.
- Firmware binaries and full build logs are not archived.
- Storage expansion still requires on-device validation.

Treat unknowns as unknown. Do not reconstruct missing source or provenance by guessing.
